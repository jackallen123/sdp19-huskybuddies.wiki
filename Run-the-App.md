# Run the App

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
git clone https://github.com/yourusername/your-repo-name.git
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
- `addCourse.tsx`
- `addSection.tsx`
- `index.ts`

To find your local IP address use the following commands:
- For macOS/Linux: `ifconfig`
- For Windows: `ipconfig`

### 4. Start Running the Backend Server
In a separate terminal than the one running `npx expo start`, run the following command:
```bash
npx ts-node index.ts
```
This should populate the following message in your terminal: `server running on ...`

# How the App Works

## Overview
Now that the app is up and running with the backend.


### Data Flow in the App
- Front-end: 
  - Sends a request to the backend for courses (section data)
  - Dynamically updates the user interface (course schedule)

- Back-end:
  - Receives request from front-end and fetches the data using web-scraping
  - Responds to front with current course information
