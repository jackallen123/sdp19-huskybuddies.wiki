# Backend Overview: Web Scraping | Firebase | Vercel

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

**Browser Automation Flow:**  
1. Launches a headless browser instance using Puppeteer  
2. Navigates to the course search page on Uconn's catalog  
3. Programmatically fills out search parameters  
4. Triggers search and awaits results  
5. Extract the section-level details using DOM traversal  

**Parsing Strategy:**   
- Uses `page.evaluate()` to run client-side Javascript for data extraction  
- Handles complex, nested result structures  
- Filters out empty or irrelevant section entries  

**Extraction Logic:**  
- Identifies main course sections using CSS class `result--group-start`  
- Extracts section number, meeting times, and instructor information  
- Builds a hierarchical data structure representing a course and its sections  

```ts
/**
 * fetches course sections for a specific course
 * @param courseCode - the course code to fetch sections for
 * @returns promise resolving to any array of course objects with section information
 */
export async function fetchCourseSections(
  courseCode: string
): Promise<Course[]> {
  const browser = await puppeteer.launch({ headless: true });
  const page = await browser.newPage();

  try {
    await page.goto("https://catalog.uconn.edu/course-search/");

    // wait for the form to load
    await page.waitForSelector("#search-form");

    // fills out the search form
    await page.select("#crit-srcdb", "1248");
    await page.select("#crit-camp", "STORR@STORRS");
    await page.select("#crit-coursetype", "coursetype_ugrad");
    await page.type("#crit-keyword", courseCode);

    // click the search button and wait for results
    await Promise.all([
      page.click("#search-button"),
      page.waitForSelector(".result"),
    ]);

    // extract section info
    const sections = await page.evaluate((courseCode) => {
      const results = Array.from(document.querySelectorAll(".result"));
      const sections: Course[] = [];

      for (let i = 0; i < results.length; i++) {
        const result = results[i];
        const isMainSection = result.classList.contains("result--group-start");

        if (isMainSection) {
          const courseCodeElement = result.querySelector(".result__code");
          const titleElement = result.querySelector(".result__title");

          if (
            courseCodeElement &&
            courseCodeElement.textContent?.trim() === courseCode
          ) {
            const course: Course = {
              courseCode: courseCodeElement.textContent.trim(),
              title: titleElement?.textContent?.trim() || "",
              sections: [],
            };

            // process main section and subsections
            for (let j = i; j < results.length; j++) {
              const sectionResult = results[j];
              const sectionNumber =
                sectionResult
                  .querySelector(".result__flex--3")
                  ?.textContent?.replace("Section Number:", "")
                  .trim() || "";
              const meets =
                sectionResult
                  .querySelector(".flex--grow")
                  ?.textContent?.replace("Meets:", "")
                  .trim() || "";
              const instructor =
                sectionResult
                  .querySelector(".result__flex--9")
                  ?.textContent?.replace("Instructor:", "")
                  .trim() || "";

              course.sections.push({
                sectionNumber,
                meets,
                instructor,
              });

              if (
                j + 1 < results.length &&
                results[j + 1].classList.contains("result--group-start")
              ) {
                break;
              }
            }

            course.sections = course.sections.filter(section => 
              section.sectionNumber !== '' || section.meets !== '' || section.instructor !== ''
            );

            sections.push(course);
          }
        }
      }

      return sections;
    }, courseCode);

    return sections;
  } catch (error) {
    console.error(`Error fetching sections for ${courseCode}:`, error);
    return [];
  } finally {
    await browser.close();
  }
}
```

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

## API Endpoints Overview (`index.ts`)  

### Architecture and Design  

Our Express.js backend provides a RESTful API that serves as the primary interface between our web scraping backend and the mobile application frontend. The API is designed with several key principles:  
1. **Separation of Concerns**  
    - Each endpoint represents a distinct data retrieval operation  
    - Clear, descriptive route paths  
    - Consistent error handling  
2. **Performance Considerations**  
    - Asynchronous request handling  
    - Efficient error propogation  
    - Minimal overhead in request processing  

### Endpoint: `/courses` (GET)  

**Purpose:**  
Retrieves a list of all undergraduate UConn courses offered at Storrs for a specific term (currently Fall 2024)  

**Implementation:**  
```ts
app.get('/courses', async (_, res) => {
    try {
        const courses = await scrapeAllCourses();
        res.json(courses)
    } catch (error) {
        console.error('Error fetching courses:', error)
        res.status(500).json({ error: 'Failed to fetch courses' });
    }
});
```  

**Response Structure:**  
```json
[
  {
    "code": "CSE 2050",
    "name": "Data Structures and Algorithms"
  },
  {
    "code": "MATH 1132",
    "name": "Calculus II"
  },
]
```  

### Endpoint: `/sections/:courseCode` (GET)  

**Purpose:**  
Retrieves detailed all section information for a specific course minus location  

**Implementation:**  
```ts
app.get('/sections/:courseCode', async (req, res) => {
    try {
        const { courseCode } = req.params;
        const sections = await fetchCourseSections(courseCode);
        res.json(sections);
    } catch (error) {
        console.error(`Error fetching sections for ${req.params.courseCode}:`, error)
        res.status(500).json({ error: 'Failed to fetch sections' });
    }
});
```  

**Response Structure:**  
```json
[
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
```  

### Endpoint: `/section-location/:courseCode/:sectionNumber` (GET)  

**Purpose:**  
Retrieves the location for a specific course section  

**Implementation:**  
```ts
app.get('/section-location/:courseCode/:sectionNumber', async (req, res) => {
    try {
        const {courseCode, sectionNumber } = req.params;
        const location = await fetchSectionLocation(courseCode, sectionNumber);
        if (location) {
            res.json({ location })
        } else {
            res.status(404).json({ error: 'Location not found' })
        }
    } catch (error) {
        console.error(`Error fetching location for ${req.params.courseCode} section ${req.params.sectionNumber}:`, error);
        res.status(500).json({ error: 'Failed to fetch location' });
    }
});
```  

**Response Structure:**  
```json
{
  "location": "MCHU 101"
}
```

## Conclusion  
Our backend architecture represents a sophisticated approach to solving the challenge of dynamically retrieving university course information. By combining web scraping technologies with a robust API design, we've created a flexible, performant system that can adapt to changing data sources and provide real-time course information to our users.