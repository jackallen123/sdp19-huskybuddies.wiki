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

### Key Functions

#### `retryOperation()`  

**Purpose:**  
Retries a specific operation multiple times if it fails. This is crucial for web scraping, where network issues or temporary server errors can cause intermittent failures.  
**Implementation:**  
The function wraps a given operation in a loop, attempting it up to a specified number of retries, with a delay between each attempt. It ensures that transient errors do not halt the entire scraping process.  
**How it's used:**  
This function is used in the critical scraping operations, like scraping the course pages. It enhances the robustness of the scraper by ensuring that temporary failures (e.g., timeouts) do not result in any data loss.  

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
Extracts all of the subject links from the UConn course catalog page.      
**Implementation:**  
The function uses Cheerio to parse the HTML of the specified URL and extracts the anchor links starting with `#`, ensuring that we only get the data we need and not any extraneous data.  
**How it's used:**   
This function will be used by the `scrapeAllCourses()` function in order to get the link for each of the courses in the catalog page.   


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
