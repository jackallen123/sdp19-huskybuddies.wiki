# Backend Overview: Web Scraping and API Design

This page provides a comprehensive overview of the backend functionality for our mobile application. It focuses on the web scraping implementation, API design, and utility scripts that support the integration between the frontend and backend. This documentation is intended to give developers a deep understanding of the decisions made, the tools used, and how each part of the backend contributes to the overall project.

## Why Web Scraping?  

One of the key features of our mobile application is to allow students to match with other students based on shared courses. As such, we needed to enable users to build their course schedules within our app. The challenge of this was accessing UConn's course data, which is not publicly available through an official API endpoint. After researching potential solutions, web scraping emerged as the most viable option. It allows for us to retrieve up-to-date course information directly from the UConn Catalog website, including course names, sections, schedules, instructors, and more.

**Key considerations for choosing web scraping:** 

1. **Real-Time Updates:** Scraping ensures we always have the latest data directly from the source, and the scripts are easily adaptable to fetch course information from different terms (e.g., Spring 2025 instead of Fall 2024), different campuses (i.e., Stamford Campus instead of Storrs campus), or any other customization we want to implement.

2. **Dynamic Data Handling:** Some parts of the catalog require handling dynamic web pages rendered on the client side, which necessitated the use of Puppeteer.

## Web Scraping Implementation (`helper.ts`)

### Key Dependencies

The web scraping functionality is the cornerstone of our backend. This implementation uses **Puppeteer**, **Cheerio**, and **Axios** to fetch and parse course data. Each of these tools was selected for specific reasons:  

1. **[Puppeteer](https://pptr.dev/):**

- A Node library developed by Google that provides a high-level API to control headless Chrome or Chromium browsers
- Enables dynamic web page interaction and JavaScript rendering
- Essential for navigating complex, JavaScript-heavy websites like the UConn course catalog  

2. **[Cheerio](https://cheerio.js.org/):** 

- A lightweight and fast library for parsing and manipulating HTML
- Provides jQuery-like syntax for server-side HTML parsing
- Ideal for extracting structured data from static HTML content

3. **[Axios](https://axios-http.com/):** 

- Promise-based HTTP client for making web requests
- Simplifies handling of HTTP requests and responses
- Provides robust error handling and request configuration

### Utility Functions

#### `retryOperation()`  

**Purpose:**  

A critical utility function designed to enhance the reliability of the web scraping scripts by implementing a robust retry mechanism. This function is critical for handling things like: transient network issues, temporary server errors, or intermittent connection problems that are common in web scraping scenarios. Prior to implementing this utility function, any call to the scraping functions would only partially succeed in scraping the information we needed. After adding this function, however, the scraping functions were able to succeed 100% of the time.   

**Key Features:**  

- Implements exponential backoff strategy  
- Configurable number of retry attempts  
- Dynamically adjusts delays between retries  
- Prevents complete failure due to temporary network issues  

**Implementation:**  

```ts
/**
 * retry function that attempts an operation multiple times
 * @param operation - async operation to retry
 * @param retries - number of remaining attempts
 * @param delay - current delay before the next retry
 * @returns promise resolving to the operation's result
 * @throws original error if all retries are exhausted
 */
async function retryOperation<T>(
  operation: () => Promise<T>,
  retries = MAX_RETRIES,
  delay = RETRY_DELAY
): Promise<T> {
  try {
    return await operation();
  } catch (error) {
    if (retries > 0) {
      // wait for specified delay before retrying
      await setTimeout(delay);
      // retry with one fewer attempt and longer delay
      return retryOperation(operation, retries - 1, delay * 1.5);
    }
    throw error;
  }
}
```

#### `getSubjectLinks()`    

**Purpose:**  

Extracts all subject links from the UConn undergraduate course catalog, serving as the initial discovery mechanism for our web scraping process.  

**Key Features:**  

- Uses `retryOperation()` for enhanced reliability  
- Applies sophisticated filtering of subject links  
- Handles potential errors gracefully  
- Returns an empty array instead of throwing an error if no links are found  

**Technical Complexity:**  

- Requires precise HTML parsing  
- Filters out irrelevant links that weren't needed for our purpose  
- Provides a list of subject pages to scrape  

**Implementation:**  

```ts
/**
 * fetches and extracts subject links from undergraduate course catalog page
 * @returns array of subject URL paths
 */
async function getSubjectLinks(): Promise<string[]> {
  try {
    const { data } = await retryOperation(() =>
      axiosInstance.get(`${baseUrl}/undergraduate/courses/#coursetext`)
    );
    const $ = cheerio.load(data);

    // extract subject links and filter out anchor links
    const subjectLinks = $("div.az_sitemap a")
      .map((_, el) => $(el).attr("href"))
      .get()
      .filter((link) => link && !link.startsWith("#"));

    return subjectLinks;
  } catch (error) {
    console.error("Error fetching subject links:", error);
    return [];
  }
}
```

#### `processBatch()`  

**Purpose:**  

Manages concurrent processing of subject URLs, optimizing the performance of our web scraping pipeline by processing multiple subject pages simultaneously.

**Design:**  

- Implements batch processing strategy  
- Enables parallel scraping of course information  
- Provides controlled concurrency to prevent overwhleming server resources

**Implementation:**  

```ts
/**
 * processes a batch of subject URLs concurrently
 * @param subjectUrls - array of all subject urls being processed
 * @param startIdx - starting index for current batch
 * @param batchSize - number of subjects to process in each batch
 * @returns array of course objects from entire batch
 */
async function processBatch(
  subjectUrls: string[],
  startIdx: number,
  batchSize: number
): Promise<{ code: string; name: string }[]> {
  // get the subset of URLs for this batch
  const batch = subjectUrls.slice(startIdx, startIdx + batchSize);

  // process all URLs concurrently
  const batchResults = await Promise.all(
    batch.map(async (subjectUrl) => {
      const fullUrl = `${baseUrl}${subjectUrl}`;
      try {
        return await getCoursesFromSubjectPage(fullUrl);
      } catch (error) {
        console.error(`Failed to process ${fullUrl}:`, error);
        return [];
      }
    })
  );

  // combines all results into a single array
  return batchResults.flat();
}
```  

**Concurrency Management:**  

- Uses `Promise.all()` for parallel processing
- Handles errors for individual subject URLs  
- Flattens results into a single array  
- Allows configurable batch sizes for flexibility  

### Key Functions  


#### `getCoursesFromSubjectPage()`  

**Purpose:**  

Extract detailed course information from a specific subject's page in the UConn course catalog. This function is a critical component of our web scraping strategy, allowing us to systematically collect course data across different academic disciplines.  

**Technical Implementation:**  

The function leverages Cheerio's powerful HTML parsing capabilities to extract structured course information with high precision. It navigates through the DOM, specifically targeting elements that contain course codes and names.  

**Key Implementation Details:**  

- Uses CSS selectors to precisely locate course information  
- Applies data cleaning techniques to remove unnecessary punctuation  
- Handles potential variations in HTML structure with robust selection methods  

**Parsing Strategy:**  

- Selects course blocks using the `.courseblock .cols.noindent` selector  
- Extracts course code from `.text.detail-code strong` element  
- Retrieves course name from `.text.detail-title strong` element  
- Applies a regex to remove trailing periods from course codes  

```ts
/**
 * scrapes course info from a specific subject page
 * @param subjectUrl - url of the subject page to scrape
 * @returns array of course objects containing code (i.e., CSE 2050) and name (i.e., Data Structures and Algorithms)
 */
async function getCoursesFromSubjectPage(subjectUrl: string) {
  try {
    const { data } = await retryOperation(() => axiosInstance.get(subjectUrl));
    const $ = cheerio.load(data);

    // find each course block and extract info
    const courses: { code: string; name: string }[] = [];
    $(".courseblock .cols.noindent").each((_, element) => {
      const courseCode = $(element)
        .find(".text.detail-code strong")
        .text()
        .trim();
      const courseName = $(element)
        .find(".text.detail-title strong")
        .text()
        .trim();
      if (courseCode && courseName) {
        const cleanedCourseCode = courseCode.replace(/\.$/, "");
        courses.push({ code: cleanedCourseCode, name: courseName });
      }
    });

    return courses;
  } catch (error) {
    console.error(`Error fetching courses from ${subjectUrl}:`, error);
    return [];
  }
}
```  

**Error Handling and Resilience:**  
- Catches and logs any errors during the scraping process  
- Returns an empty array if no courses are found and an error occurs  
- Prevents a single subject page failure from halting the entire scraping process  

#### `scrapeAllCourses()`  

**Purpose:**  
Orchestrate a comprehensive scraping process that collects course information from all subject pages in the UConn undergraduate catalog. This function serves as the primary entry point for our course data collection mechanism.

**Design:**  
- Implements a batch processing strategy to manage large-scale web scraping  
- Uses concurrent processing to improve performance  
- Includes built-in rate limiting to prevent overwhelming the target website  

**Key Components:**  

1. dfg
* wer

1. Batch Processing  
- Divides subject links into manageable batches  
- Processes batches concurrently to optimize performance  
- Introduces controlled delays between batches to respect server resources  



2. Concurrency Management  

- Uses Promise.all() to process multiple subject URLs simultaneously  
- Limits batch size to prevent excessive concurrent requests  
- Implements a configurable BATCH_SIZE and BATCH_DELAY  


3. Error Resilience  

- Gracefully handles scenarios where no subject links are found  
- Continues processing even if individual subject scraping fails  
- Logs errors without interrupting the entire scraping process  