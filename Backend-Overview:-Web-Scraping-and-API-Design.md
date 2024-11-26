# Backend Overview: Web Scraping and API Design

This page provides a comprehensive overview of the backend functionality for our mobile application. It focuses on the web scraping implementation, API design, and utility scripts that support the integration between the frontend and backend. This documentation is intended to give developers a deep understanding of the decisions made, the tools used, and how each part of the backend contributes to the overall project.

## Why Web Scraping?  

When putting our mobile application together for UConn undergraduate students, one of our key features is enabling users to match with other users based on similar courses. As such, we needed to enable users to build their course schedules within the app itself. The challenge was accessing UConn course data, which is not publicly available through an official API. After researching potential solutions, web scraping emerged as the most viable option. It allows for us to retrieve up-to-date course information directly from the UConn Catalog website, including course names, sections, schedules, instructors, and more.

**Key considerations for choosing web scraping:**  
1. **Real-Time Updates:** Scraping ensures we always have the latest data directly from the source, and the scripts are easily adaptable to fetch course information from different terms (i.e., Spring 2025 instead of Fall 2024).  
2. **Dynamic Data Handling:** Some parts of the catalog require handling dynamic web pages rendered on the client side, which necessitated the use of Puppeteer.  
3. **Cost Efficiency:** Building a custom scraper is more affordable than seeking third-party services or building a partnership with UConn IT.  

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

#### `getSubjectLinks()`  

```ts
async function getSubjectLinks(): Promise<string[]> {
  try {
    const { data } = await retryOperation(() =>
      axiosInstance.get(`${baseUrl}/undergraduate/courses/#coursetext`)
    );
    const $ = cheerio.load(data);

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

This function is the entry point of the web scraping process. It retrieves links to all subject pages from the UConn course catalog. Key design decisions include:  
- Using Cheerio to parse the HTML and extract anchor links  
- Filtering out anchor links (starting with `#`)  
- Basic error handling to prevent scripting failures  

#### `processBatch()`  
