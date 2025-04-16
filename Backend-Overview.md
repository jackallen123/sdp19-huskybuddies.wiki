# Backend Overview: Web Scraping, API Design, and Serverless Architecture

This page provides a comprehensive overview of the backend functionality for our mobile application. It focuses on the web scraping implementation, API design, serverless architecture, and caching mechanisms that support the integration between the frontend and backend. This documentation is intended to give developers a deep understanding of the decisions made, the tools used, and how each part of the backend contributes to the overall project.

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

1. Batch Processing
    - Divides subject links into manageable batches
    - Processes batches concurrently to optimize performance
    - Introduces controlled delays between batches to respect server resources

2. Concurrency Management
    - Uses `Promise.all()` to process multiple subject URLs simultaneously
    - Limits batch size to prevent excessive concurrent requests
    - Implements a configurable `BATCH_SIZE` and `BATCH_DELAY`

3. Error Resilience
    - Gracefully handles scenarios where no subject links are found
    - Continues processing even if individual subject scraping fails
    - Logs errors without interrupting the entire scraping process

```ts
/**
 * main function to scrape all courses from UConn catalog
 * @returns promise resolving to an array of all courses
 */
export async function scrapeAllCourses() {
  try {
    // get all subject links
    const subjectLinks = await getSubjectLinks();
    if (!subjectLinks || subjectLinks.length === 0) {
      throw new Error("No subject links found.");
    }

    const allCourses: { code: string; name: string }[] = [];
    let processedCount = 0;
    const totalSubjects = subjectLinks.length;

    // process subjects in batches
    for (let i = 0; i < subjectLinks.length; i += BATCH_SIZE) {
      // process current batch
      const batchCourses = await processBatch(subjectLinks, i, BATCH_SIZE);
      allCourses.push(...batchCourses);

      // update and log process
      processedCount += Math.min(BATCH_SIZE, subjectLinks.length - i);

      // add delay between batches to prevent overloading
      if (i + BATCH_SIZE < subjectLinks.length) {
        await setTimeout(BATCH_DELAY);
      }
    }

    return allCourses;
  } catch (error) {
    console.error("Error in scrapeAllCourses:", error);
    throw error;
  }
}
```

#### `fetchCourseSections()`

**Purpose:**  
Dynamically retrieves detailed section information for a specific course using Puppeteer's browser automation capabilities. This function goes beyond static HTML scraping by interacting with a Javascript-rendered search interface.

**Dynamic Term Selection:**  
A key enhancement to this function is the automatic detection and selection of the most recent academic term. Instead of hardcoding a specific term value (e.g., "1248"), the function now:

1. Retrieves all available terms from the dropdown menu
2. Filters out winter terms (which typically have fewer course offerings)
3. Sorts terms in descending order
4. Selects the most recent term for the search

This improvement ensures the application always displays the most current course information without requiring manual updates when new terms become available.

**Browser Automation Flow:**  
1. Launches a headless browser instance using Puppeteer  
2. Navigates to the course search page on UConn's catalog  
3. Dynamically selects the most recent term from available options
4. Programmatically fills out search parameters  
5. Triggers search and awaits results  
6. Extract the section-level details using DOM traversal  

**Term Selection Implementation:**
```ts
// extract available terms and determine the most recent
const mostRecentTerm = await page.evaluate(() => {
  const termOptions = Array.from(
    document.querySelectorAll("#crit-srcdb option")
  );
  const termValues = termOptions
    .map((option) => ({
      value: option.getAttribute("value"),
      text: option.textContent?.trim() || "",
    }))
    // filter out winter terms
    .filter(option => !option.text.toLowerCase().includes("winter"))
    // sort in descending order and return the most recent term
    .sort((a, b) => {
      const aValue = a.value ? parseInt(a.value) : -1;
      const bValue = b.value ? parseInt(b.value) : -1;
      return bValue - aValue;
    });

  return termValues.length > 0 ? termValues[0].value : null;
});

// throw error if most recent term is not found
if (!mostRecentTerm) {
  throw new Error("Failed to determine most recent term");
}

// fills out the search form with dynamically selected term
await page.select("#crit-srcdb", mostRecentTerm);
```

**Parsing Strategy:**   
- Uses `page.evaluate()` to run client-side Javascript for data extraction  
- Handles complex, nested result structures  
- Filters out empty or irrelevant section entries  

**Extraction Logic:**  
- Identifies main course sections using CSS class `result--group-start`  
- Extracts section number, meeting times, and instructor information  
- Builds a hierarchical data structure representing a course and its sections

#### `fetchSectionLocation()`  

**Purpose:**  
Retrieves the precise location for a specific course section, demonstrates one of the most complex scraping interactions in our backend. Currently, this feature is not being used in the working prototype of our app due to the fact that the wait time is too long and harms the user experience. However, we are keeping this function within the code as we may seek to optimize sometime in the future.  

**Browser Automation Flow:**  
1. Launches a headless browser instance using Puppeteer  
2. Navigates to the search page on UConn's catalog  
3. Fills out the search form with the course's details  
4. Triggers search and awaits results  
5. Locates and clicks on the specific course to expand details  
6. Extracts the room/location information (e.g., MCHU 101)  

```ts
/**
 * fetches location for a specific section
 * @param courseCode - the course code for the section we want the location for
 * @param sectionNumber - the section number we want the location for
 * @returns promise resolving to a string of the section's location
 */
export async function fetchSectionLocation(courseCode: string, sectionNumber: string): Promise<string | null> {
  const browser = await puppeteer.launch({ headless: true });
  const page = await browser.newPage();

  try {
    await page.goto("https://catalog.uconn.edu/course-search");

    // wait for form to load
    await page.waitForSelector("#search-form");

    // fill out form
    await page.select("#crit-srcdb", "1248");
    await page.select("#crit-camp", "STORRS@STORRS");
    await page.select("#crit-coursetype", "coursetype_ugrad");
    await page.type("#crit-keyword", courseCode);

    // click search button and wait for results
    await Promise.all([
      page.click("#search-button"),
      page.waitForSelector(".result")
    ]);

    // click on the course to open the more detailed panel containing meeting info
    await Promise.all([
      page.click(`.result__link[data-group="code:${courseCode}"]`),
      setTimeout(3000),
      page.waitForSelector(".course-sections"),
    ]);

    // find and click on the specific section in order to render the meeting info on the page
    await page.evaluate((sectionNumber) => {
      const sectionElements = document.querySelectorAll('.course-section');
      for (const element of sectionElements) {
        const sectionText = element.querySelector('.course-section-section')?.textContent;
        if (sectionText && sectionText.includes(sectionNumber)) {
          (element as HTMLElement).click();
          return;
        }
      }
    }, sectionNumber);

    // add delay to allow time for changes to process
    await setTimeout(1000);

    // extract the location
    const location = await page.evaluate(() => {
      const meetElement = document.querySelector('.meet');
      if (meetElement) {
        const roomSpan = meetElement.querySelector('.meet-room-1248');
        if (roomSpan) {
          return roomSpan.textContent?.trim().replace(/^in\s+/, '') || null;
        }
      }
      return null
    });

    return location
  } catch (error) {
    console.error(`Error fetching location for ${courseCode} section ${sectionNumber}: `, error)
    return null;
  } finally {
    await browser.close();
  }
}
```  

## Serverless API Architecture

Our backend has evolved to use a serverless architecture powered by Vercel Serverless Functions. This approach provides several advantages over a traditional server-based API:

1. **Automatic Scaling:** Functions scale automatically with traffic without manual configuration
2. **High Availability:** Deployed across multiple regions for reliability
3. **No Server Management:** Eliminates the need for server maintenance
4. **Cost Efficiency:** Pay only for actual compute time used

### Endpoint Implementation Overview

The API endpoints are deployed as serverless functions, which are automatically triggered when clients make HTTP requests to specific routes. Each function is designed to be stateless, focusing on a single responsibility:

- `/api/courses` - Retrieves all course offerings
- `/api/sections/:courseCode` - Retrieves all sections for a specific course

### Firebase Caching Integration

To optimize performance and reduce redundant scraping operations, our serverless functions implement a caching strategy using Firebase Firestore. Before initiating resource-intensive web scraping operations, the functions first check if valid cached data exists.

**Caching Flow:**
1. Request comes in to serverless function
2. Function queries Firebase for cached data
3. If valid cache exists, returns cached data
4. If no cache or stale cache, runs web scraping, stores result in Firebase, and returns fresh data

This approach significantly reduces response times for frequently requested data and minimizes the load on UConn's catalog servers.

### Endpoint: `/api/courses` (GET)  

**Purpose:**  
Retrieves a list of all undergraduate UConn courses offered at the most recent term.

**Implementation:**  
```ts
export default async function handler(req: VercelRequest, res: VercelResponse) {
  if (req.method !== "GET") {
    res.status(405).json({ error: "Method not allowed" });
    return;
  }

  try {
    // first try to get cached courses
    const cachedCourses = await getGlobalCourses();

    if (cachedCourses) {
      console.log("Cache hit, fetching course data from database");
      // cache hit - return cached data
      return res.status(200).json({
        source: "cache",
        data: cachedCourses,
      });
    }

    // cache miss - call script to fetch fresh data
    console.log("Cache miss, fetching fresh course data");
    const courses = await scrapeAllCourses();

    // store in cache for future requests
    await storeGlobalCourses(courses);

    res.status(200).json({
      source: "live",
      data: courses,
    });
  } catch (error) {
    console.error("Error fetching courses:", error);
    res.status(500).json({ error: "Failed to fetch courses" });
  }
}
```  

**Response Structure:**  
```json
{
  "source": "cache",
  "data": [
    {
      "code": "CSE 2050",
      "name": "Data Structures and Algorithms"
    },
    {
      "code": "MATH 1132",
      "name": "Calculus II"
    }
  ]
}
```  

**Performance Optimizations:**
- Includes a `source` field in the response to indicate whether data came from cache or live scraping
- Automatically updates the cache when fresh data is retrieved
- Uses Firebase Firestore for reliable, distributed caching

### Endpoint: `/api/sections/:courseCode` (GET)  

**Purpose:**  
Retrieves detailed section information for a specific course using the dynamically determined most recent term.

**Implementation:**  
```ts
export default async function handler(req: VercelRequest, res: VercelResponse) {
  if (req.method !== "GET") {
    res.status(405).json({ error: "Method not allowed" });
    return;
  }

  const { courseCode } = req.query;
  if (!courseCode || typeof courseCode !== "string") {
    res.status(400).json({ error: "Missing or invalid courseCode" });
    return;
  }

  try {
    // check cache first 
    const cachedSections = await getGlobalSections(courseCode);

    if (cachedSections) {
      // cache hit - return cached data
      return res.status(200).json({
        source: "cache",
        data: cachedSections,
      });
    }

    // cache miss - fetch fresh data
    console.log(
      `Cache miss or refresh requested, fetching fresh sections for ${courseCode}`
    );
    const sections = await fetchCourseSections(courseCode);

    // store in cache for future requests
    await storeGlobalSections(courseCode, sections);

    res.status(200).json({
      source: "live",
      data: sections,
    });
    
  } catch (error) {
    console.error(`Error fetching sections for ${courseCode}:`, error);
    res.status(500).json({ error: "Failed to fetch sections" });
  }
}
```  

**Response Structure:**  
```json
{
  "source": "live",
  "data": [
    {
      "courseCode": "CSE 2050",
      "title": "Data Structures and Algorithms",
      "sections": [
        {
          "sectionNumber": "001",
          "meets": "MWF 10:00-10:50",
          "instructor": "Dr. Jane Doe"
        },
        {
          "sectionNumber": "002",
          "meets": "TTh 11:00-12:15",
          "instructor": "Prof. John Smith"
        }
      ]
    }
  ]
}
``` 

**Input Validation:**
- Validates that `courseCode` is provided and is a string
- Returns appropriate error responses for invalid requests
- Handles edge cases gracefully

## Firebase Integration

The Firebase integration represents a crucial enhancement to our backend architecture, providing both caching and data persistence services. The Firebase Firestore database serves as a fast, reliable caching layer between our web scraping operations and API consumers, significantly improving application performance.

**Key Firebase Functions:**

1. `getGlobalCourses()`: Retrieves cached course data if available
2. `storeGlobalCourses()`: Stores freshly scraped course data for future requests
3. `getGlobalSections()`: Retrieves cached section data for a specific course code
4. `storeGlobalSections()`: Stores freshly scraped section data for a specific course

**Caching Strategy:**

Our implementation uses a time-based cache invalidation approach. When fresh data is fetched through web scraping, it is stored in Firebase with a timestamp. Subsequent requests first check if cached data exists and is still valid before initiating resource-intensive scraping operations.

## Conclusion  

Our backend architecture represents a sophisticated approach to solving the challenge of dynamically retrieving university course information. By combining web scraping technologies with serverless functions, Firebase caching, and a robust API design, we've created a flexible, performant system that can adapt to changing data sources and provide real-time course information to our users.

The addition of dynamic term selection ensures our application always fetches the most current course data without requiring manual updates, while the serverless architecture provides high availability and scalability without the complexity of server management. The Firebase caching layer completes this architecture by reducing response times and minimizing unnecessary scraping operations.