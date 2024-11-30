# Contents
1. [Run the Frontend](#run-the-frontend)
2. [Run the Backend](#run-the-backend)
3. [How the App Works](#how-the-app-works)
   - [Creating Your Course Schedule](#creating-your-course-schedule)
   - [Student Matching Page](#student-matching-page)
   - [Events](#events)
   - [Messaging](#messaging)
   - [Data Flow in The App](#data-flow-in-the-app)

# Run the Frontend

## Overview
This guide provides step-by-step instructions to set up, run, and understand the app. It covers prerequisites, installation instructions, environment setup, running the backend, using the Expo CLI, and understanding key functionalities of the app. The hope is that by following this guide, you will be able to run the app successfully on your mobile device.

## Prerequisites
Ensure you have the following installed before proceeding:
- **Operating System**:
  - The app is compatible with major operating systems, including Ubuntu 20.04, Windows 10, and macOS 10.15

- **Programming Language**:
  - Node.js, React Native

- **Package Manager**
  - npm or pip

- **Tools**:
  - Git, Expo CLI

## Setting Up the Environment

### 1. Download the Package Manager (npm)
Check if npm is installed on your system using:
```bash
npm -v
```
If it's not installed, download and install it from [nodejs.org](https://nodejs.org/).

### 2. Download Expo CLI
Install Expo CLI globally on your machine:
```bash
npm i -g expo-cli
```
Then download the Expo Client App on your mobile device:
- [On Android](https://play.google.com/store/apps/details?id=host.exp.exponent&pli=1)
- [On Apple](https://apps.apple.com/us/app/expo-go/id982107779)

### 3. Clone the Repository and Navigate into the Repository
Use Git to clone and navigate to the project directory:
```bash
git clone https://github.com/jackallen123/sdp19-huskybuddies.git
cd HuskyBuddies
```

### 4. Install the Project Dependencies
Install the dependencies required for the app:
```bash
npm install
```

### 5. Run the App with Expo
Use the following command to start the Expo server:
```bash
npx expo start
```

This will open the development dashboard in your terminal.

Once the server is up, scan the QR code with the **Expo Go** app on your mobile device to view the app on your phone.

# Run the Backend

## Overview
Currently the backend implementation we have in place is responsible for retrieving and supplying course data necessary to make the app functional. It uses web scraping to fetch data from the UCONN catalog, see [Backend Overview: Web Scraping and API Design](https://github.com/jackallen123/sdp19-huskybuddies/wiki/Backend-Overview:-Web-Scraping-and-API-Design) for more details.

### 1. Navigate to the Backend Folder
```bash
cd ./HuskyBuddies/backend
```

### 2. Install the Backend Dependencies
```bash
npm install
```

### 3. Configure the IP Address
To ensure the app can access the backend on mobile devices, replace marked areas with your machine's in the following files:
- `addCourse.tsx`  *[can be found in ~/components/addCourse.tsx]*
- `addSection.tsx` *[can be found in ~/components/addSection.tsx]*
- `index.ts`       *[can be found in ~/backend/index.ts]*

---

<img src="https://github.com/user-attachments/assets/42ab0c16-f9a5-4187-8ef0-1965c6595794" alt="addCourse.tsx" width="500">

---

<img src="https://github.com/user-attachments/assets/f0bca669-aa68-45d2-bb38-08ff07c22abd" alt="addSection.tsx" width="700">

---

<img src="https://github.com/user-attachments/assets/630af5cf-78f9-48ca-a57d-0b2ddd045ef2" alt="index.ts" width="700">

---

To find your local IP address use the following commands:
- For macOS/Linux: `ifconfig`
- For Windows: `ipconfig`

### 4. Start Running the Backend Server
In a separate terminal than the one running `npx expo start`, run the following command:
```bash
npx ts-node index.ts
```
This should populate the following message in your terminal: `server running on ...`

---

<img width="748" alt="image" src="https://github.com/user-attachments/assets/1cc06586-e70a-4943-8336-794cb248161b">

---

# How the App Works

## Overview
Now that the app is up and running with the backend. It is ready for use, here is a general guide for how users can go about interacting with the app:

### Creating Your Course Schedule
1. **Open the App on Expo Go**:
   - As seen above, scan the QR code that was on the Expo dashboard using your mobile device.

2. **Navigate to the Settings Page**:
   - Log into the app using correct credentials.
   - Tap on the **Settings Cog** option on the app navigation bar.
   - Click **Manage Courses** to start adding courses to your schedule.

3. **Add Courses to Your Schedule**:
   - Tap the three dots in the top-right corner and select **Add Course**.
   - The app will fetch and display all available courses from the UConn catalog via the backend server.

4. **View Course Sections**:
   - Tap on a course from the list.
   - The app will load and display detailed section information, including schedules, instructors, and locations.

5. **Explore and Build Your Schedule**:
   - Select courses and sections to add to your schedule.
   - The app dynamically updates your schedule based on the courses and sections you choose.

<div style="display: flex; gap: 100px;">
  <img src="https://github.com/user-attachments/assets/ab7cf591-f452-494e-a9e0-b52965974656" alt="Home Page" width="175">
  <img src="https://github.com/user-attachments/assets/19093991-1604-4765-8c6e-8e40939a929f" alt="Setting" width="175">
  <img src="https://github.com/user-attachments/assets/13b68297-2d7a-493b-9a6f-5525980d46d1" alt="Three Dots" width="175">
  <img src="https://github.com/user-attachments/assets/e395b67a-a830-41bb-867d-ad5ce7f83208" alt="Add Course" width="175">
  <img src="https://github.com/user-attachments/assets/035832a3-09be-4453-a380-c554b1067e93" alt="Selection" width="175">
</div>

### Student Matching Page

### Events

### Messaging

### Data Flow in the App
- Frontend: 
  - Sends a request to the backend for courses (section data)
  - Dynamically updates the user interface (course schedule)

- Backend:
  - Receives request from front-end and fetches the data using web-scraping
  - Responds to front with current course information
