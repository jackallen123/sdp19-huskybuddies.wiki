# Contents
1. [Run the Frontend](#run-the-frontend)
2. [Run the Backend](#run-the-backend)
   - [Firestore Data Model](#firestore-data-model)
3. [How the App Works](#how-the-app-works)
   - [Logging In & Profile Setup](#logging-in--profile-setup)
   - [Creating Your Course Schedule](#creating-your-course-schedule)
   - [Student Matching Algorithms](#student-matching-algorithms)
   - [Data Flow in The App](#data-flow-in-the-app)
4. [Adding New Pages & Navigation](#adding-new-pages--navigation)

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

> ⚠️ **Note (Backend Configuration)**  
> The backend is now deployed on Vercel. You no longer need to run a local server for course data—just configure your environment:  
> ```env
> VERCEL_BASE_URL="https://sdp19-huskybuddies-git-main-jackallen123s-projects.vercel.app/api"
> ```  
> Add this line to your `.env` file at the project root or the app won’t be able to fetch course information.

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

> ⚠️ **Deprecated Steps**  
> You no longer need to manually configure IP addresses or run `index.ts` to serve the API—use the deployed endpoint via `VERCEL_BASE_URL` instead.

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

> ⚠️ **Deprecated Steps**  
> You no longer need to manually configure IP addresses or run `index.ts` to serve the API—use the deployed endpoint via `VERCEL_BASE_URL` instead.

In a separate terminal than the one running `npx expo start`, run the following command:
```bash
npx ts-node index.ts
```
This should populate the following message in your terminal: `server running on ...`

---

<img width="748" alt="image" src="https://github.com/user-attachments/assets/1cc06586-e70a-4943-8336-794cb248161b">

---

## Firestore Data Model

Our app uses Firestore with a small number of top‑level collections, and each user document under `users` has just three subcollections:

### Root-level Collections
- **`users`**  
  Holds one document per user, keyed by their UID.  
- **`friendRequests/{requestId}`**  
  Pending friend‑request docs with fields `{ from, to, status }`.
  - _Helpers_: `sendFriendRequest(...)`, `getIncomingFriendRequests(uid)`, `getOutgoingFriendRequests(uid)`, `acceptFriendRequest(...)`, `rejectFriendRequest(...)`, `cancelFriendRequest(...)`  
- **`messages`**  
  All direct‑message docs, each with:
  ```json
  {
    "senderId": "string",
    "receiverId": "string",
    "messageContent": "string",
    "timestamp": "Timestamp"
  }
  ```
  - _Helpers_: `sendMessage(...)`, `getMessages(currentUid, otherUid, callback)`, `deleteMessage(messageId)`
- **`globalCache`**  
  Holds courses and sections that are being cached with fields `{code, name}`.  
- **`groups`**  
  Group chat metadata [work in progress].  

### `users/{uid}`  
Each user document lives at `users/{uid}` and has these **subcollections**:

- **`userProfile/profile`**  
  Stores name, commuter toggle, profilePicture URL, studyPreferences, interests, major, clubs, socialMediaLinks, etc.  
  - _Helpers_: `getUserProfile(uid)`, `updateUserProfile(uid, data)`, `updateProfilePicture(uid, url)`

- **`settings/settings`**  
  Stores UI settings like darkModeEnabled, textSize, notificationsEnabled.  
  - _Helpers_: `getUserSettings(uid)`, `updateUserSettings(uid, newSettings)`

- **`courses/{courseId}`**  
  Stores all courses the user has added, including section, days, times, and a unique color.  
  - _Helpers_: `storeCourse(uid, course)`, `getAllCourses(uid)`, `deleteCourse(uid, courseId)`

- **`friends/{friendUid}`**  
  Documents for each approved friend.  
  - _Helpers_: `getFriends(uid)`

- **`events/{eventId}`** & **`allEvents/{eventId}`**  
  User‑created events and the shared “all events” feed.  
  - _Helpers_: `AddEventToDatabase(...)`, `FetchEventsFromDatabase(uid, setEvents)`, `SyncAllEventsFromDatabase(...)`, `DeleteEventFromDatabase(...)`

- **`studySessions/{sessionId}`**  
  Study‑session invites & RSVPs.  
  - _Helpers_: `AddStudySessionToDatabase(...)`, `FetchStudySessionsFromDatabase(uid, setSessions)`, `DeleteStudySessionFromDatabase(...)`

# How the App Works

## Overview
Now that the app is up and running with the backend. It is ready for use, here is a general guide for how users can go about interacting with and understanding the app:

## Logging In & Profile Setup

1. **Open the App & Log In**  
   - Launch the Expo Go app on your device.
   - Tap the **Sign Up** button and fill out information.
   - Enter your email and password on the login screen and tap **Log In**.

2. **Navigate to Settings**  
   - After logging in, tap the ⚙️ **Settings** icon in the bottom navigation bar.

3. **Edit Your Profile**  
   - In Settings, tap **Edit Profile**.  
   - A modal will slide up with the **ProfileEditor** form.  
   - Update any of the following fields:
     - **Name**  
     - **Commuter** (toggle switch)  
     - **Profile Picture** (tap the avatar to pick an image)  
     - **Study Preferences** & **Other Study Preferences**  
     - **Interests** & **Other Interests**  
     - **Major** (dropdown)  
     - **Clubs** (add/remove tags)  
     - **Social Media Links** (add/remove tags)  

<div style="display: flex; gap: 100px;">
  <img src="https://github.com/user-attachments/assets/238b7a4a-2cbe-4363-902e-7ca7647fa759" alt="Profile" width="250">
</div>

4. **Save Changes**
   - Tap Save in the top‑right of the modal header to persist your updates to Firestore.
   - The modal will close and your updated profile will be displayed in Settings.

```tsx
// fetch profile from Firestore on mount
  useEffect(() => {
    const fetchProfile = async () => {
      const user = auth.currentUser;
      if (user) {
        try {
          const profileData = (await getUserProfile(user.uid)) as UserProfile;
          if (profileData) {
            setName(profileData.name || '');
            setIsCommuter(profileData.isCommuter || false);
            setProfilePicture(profileData.profilePicture || null);
            setStudyPreferences(profileData.studyPreferences || []);
            setAdditionalStudyPreferences(profileData.additionalStudyPreferences || []);
            setInterests(profileData.interests || []);
            setAdditionalInterests(profileData.additionalInterests || []);
            setMajor(profileData.major || null);
            setClubs(profileData.clubs || []);
            setSocialMediaLinks(profileData.socialMediaLinks || []);
          }
        } catch (error) {
          console.error('Error fetching profile:', error);
        }
      }
    };
    fetchProfile();
  }, []);
```

5. **Sign Out or Delete Account**
   - To log out, tap Sign Out.
   - To remove your account permanently, tap Delete Account and confirm the prompt.

### Using Dark Mode
1. Go to **Settings** (⚙️ icon in the bottom bar).  
3. Toggle **Dark Mode** on or off.  
4. The app’s theme will switch immediately—and stay in your preferred mode on every launch.

<div style="display: flex; gap: 100px;">
  <img src="https://github.com/user-attachments/assets/c98ad011-0699-4b2a-912a-1e29245900ab" alt="DarkMode" width="250">
</div>

## Creating Your Course Schedule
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

---
<div style="display: flex; gap: 100px;">
  <img src="https://github.com/user-attachments/assets/ab7cf591-f452-494e-a9e0-b52965974656" alt="Home Page" width="175">
  <img src="https://github.com/user-attachments/assets/19093991-1604-4765-8c6e-8e40939a929f" alt="Setting" width="175">
  <img src="https://github.com/user-attachments/assets/13b68297-2d7a-493b-9a6f-5525980d46d1" alt="Three Dots" width="175">
  <img src="https://github.com/user-attachments/assets/e395b67a-a830-41bb-867d-ad5ce7f83208" alt="Add Course" width="175">
  <img src="https://github.com/user-attachments/assets/035832a3-09be-4453-a380-c554b1067e93" alt="Selection" width="175">
</div>

---

## Student Matching Algorithms
The app currently has three matching algorithms to help users connect with others based on three shared attributes: `Interests`, `Location`, and `Classes`.

### Current User Data While in Development
```ts
// Mock data for student profiles
const studentProfiles = [
  { id: '1', name: 'Alice', image: 'https://i.pravatar.cc/150?img=1', classes: ['Math', 'Physics', 'Chemistry'], interests: ['Reading', 'Chess'], location: 'Storrs' },
  { id: '2', name: 'Bob', image: 'https://i.pravatar.cc/150?img=2', classes: ['Physics', 'Biology', 'English'], interests: ['Sports', 'Music'], location: 'Storrs' },
  { id: '3', name: 'Charlie', image: 'https://i.pravatar.cc/150?img=3', classes: ['Math', 'Computer Science', 'English'], interests: ['Gaming', 'Coding'], location: 'Storrs' },
  { id: '4', name: 'Diana', image: 'https://i.pravatar.cc/150?img=4', classes: ['Chemistry', 'Biology', 'Physics'], interests: ['Art', 'Cooking'], location: 'Hartford' },
  { id: '5', name: 'Eva', image: 'https://i.pravatar.cc/150?img=5', classes: ['Literature', 'History', 'Art'], interests: ['Reading', 'Painting'], location: 'Hartford' },
];
```

### 1. Matching by Interests
This algorithm matches users who share similar hobbies or interests.

* How It Works:
  * Each user has a profile where they have selected various interests
  * Algorithm filters users based on overlapping interests

* `findMatches` function compares user's interests and will return anyone with at least one matching interest as a potential match

```ts
const filteredMatches = studentProfiles.filter(student => 
  student.interests.some(int => studentProfiles[0].interests.includes(int))
  );
  setMatchedStudents(filteredMatches);
  };
```

### 2. Matching by Classes
This algorithm matches users who have the same classes on their schedule. 

* How It Works:
  * Each user has a profile where they have added classes to their schedule
  * Algorithm filters users based on overlapping classes

* `findMatches` function compares user's interests and will return anyone with at least one matching interest as a potential match

```ts
const filteredMatches = studentProfiles.filter(student => 
  student.classes.some(cls => studentProfiles[0].classes.includes(cls))
  );
  setMatchedStudents(filteredMatches);
  };
```

### 3. Matching by Location
This algorithm matches users based on location (i.e campus only for right now).

* How It Works:
  * Each user has a profile where they have added what campus they are currently on
  * Algorithm filters users based on overlapping locations

* `findMatches` function compares user's interests and will return anyone with at least one matching interest as a potential match

```ts
const filteredMatches = studentProfiles.filter(student => 
  student.location == studentProfiles[0].location
  );
  setMatchedStudents(filteredMatches);
  };
```

### Future Improvements
This app is currently in development and you can expect the code and this GitHub Wiki to be changing constantly. Currently some directions we want to go in with the student matching:

* Implementing a way to prioritize specific commonalities with matches (i.e. maybe a certain class is more important to you than how close someone is)


## Dynamic Buddy List

### Adding/Removing potential matches from your "Buddy List"
The `toggleBuddy` function will make sure there are no duplicate matches and allows people to match (add to list) and unmatch (remove from list).

```ts
const toggleBuddy = (studentId) => {
  const isAlreadyBuddy = buddyList.some(buddy => buddy.id === studentId);
  if (isAlreadyBuddy) {
    setBuddyList(buddyList.filter(buddy => buddy.id !== studentId));
  } else {
    const studentToAdd = studentProfiles.find(s => s.id === studentId);
    setBuddyList([...buddyList, studentToAdd]);
  }
};
```

These matches are viewed in a component that is scrollable with each "Buddy" has a toggle button to match or unmatch.

---
> ⚠️ **Deprecated Image**  
> The page no longer looks like this.

<div style="display: flex; gap: 100px;">
  <img src="https://github.com/user-attachments/assets/8cfcbe52-e58e-451a-a672-290da018c5fc" alt="" width="175">
  <img src="https://github.com/user-attachments/assets/18bbd84c-ba39-41c0-9e3e-8ade40b4cbcb" alt="" width="175">
  <img src="https://github.com/user-attachments/assets/e5f35a26-13f6-48c2-838c-c53832730349" alt="" width="175">
</div>

---

<div style="display: flex; gap: 100px;">
  <img src="https://github.com/user-attachments/assets/3b56fb77-f1a0-480f-afb4-3b96abb71a8d" alt="" width="250">
  <img src="https://github.com/user-attachments/assets/0102dae2-4224-4fb6-9945-79db0b325a67" alt="" width="250">
</div>

# Data Flow in The App

### 1. Course Catalog (Read‑Only)
- **Endpoint**: `GET ${VERCEL_BASE_URL}/courses/default/sections/data`  
- **Flow**:  
  1. Front‑end calls the Vercel API.  
  2. API scrapes UConn catalog or returns cached data.  
  3. Front‑end receives JSON array of `{ code, name }` and renders the list.

### 2. User Authentication & Profile
- **Auth**: Firebase Auth  
- **On Login**:  
  1. `auth.currentUser.uid` → `uid`.  
  2. **Profile**: `getUserProfile(uid)` reads `users/{uid}/userProfile/profile`.  
  3. **Settings**: `getUserSettings(uid)` reads `users/{uid}/settings/settings`.

### 3. Manage Courses
- **Read**: `getAllCourses(uid)` reads `users/{uid}/courses`.  
- **Add**: `storeCourse(uid, course)` writes to `users/{uid}/courses/{courseId}`.  
- **Delete**: `deleteCourse(uid, courseId)` removes the doc.

### 4. Friend Requests & Buddy List
- **Incoming**: `getIncomingFriendRequests(uid)` reads `friendRequests`.  
- **Outgoing**: `getOutgoingFriendRequests(uid)`.  
- **Accept/Reject**: `acceptFriendRequest(...)` or `rejectFriendRequest(...)`.  
- **Buddy List**: `getFriends(uid)` reads `users/{uid}/friends`.

### 5. Chat Messages
- **Listener**: `getMessages(currentUid, otherUid, setMessages)` → real‑time updates.  
- **Send**: `sendMessage(currentUid, otherUid, content)` → adds to `messages`.

### 6. Events & Study Sessions
- **Events**:  
  - Listener: `FetchEventsFromDatabase(uid, setEvents)` on `users/{uid}/events`.  
  - Sync: `SyncAllEventsFromDatabase(uid, setEvents)` → populates `allEvents`.  
  - Delete: `DeleteEventFromDatabase(uid, eventId)`.
- **Study Sessions**:  
  - Listener: `FetchStudySessionsFromDatabase(uid, setSessions)`.  
  - Add: `AddStudySessionToDatabase(...)`.  
  - Delete: `DeleteStudySessionFromDatabase(...)`.  

# Adding New Pages & Navigation

## Overview

This aspect of the guide walks you through the process of adding new pages to our React Native project and implementing navigation between them correctly. It explains how to:

1. Create a new component page.
2. Implement navigation logic for toggling between pages.

This guide will allow you to be able to expand the app with new features while maintaining a user-friendly navigation experience.

## Creating a Component Page
To add a new page to this application:

### 1. Navigate to the `components` folder and create a new file for your page (`components/YourNewPage.tsx`)

### 2. Structure your page to include a back button for navigation:

```ts
// components/YourNewPage.tsx
import React from 'react';
import { View, Text, TouchableOpacity, StyleSheet, SafeAreaView } from 'react-native';
import { Ionicons } from '@expo/vector-icons';
import { COLORS } from '@/constants/Colors';

export default function YourNewPage({ onBack }: { onBack: () => void }) {
  return (
    <View style={styles.container}>
      <SafeAreaView edges={['left', 'right']} style={styles.safeArea}>
        <View style={styles.header}>
          {/* Back Button */}
          <TouchableOpacity style={styles.backButton} onPress={onBack}>
            <Ionicons name="arrow-back" size={24} color={COLORS.UCONN_WHITE} />
          </TouchableOpacity>

          {/* Header Title */}
          <View style={styles.headerTextContainer}>
            <Text style={styles.headerText}>Your Page Title</Text>
          </View>
        </View>
      </SafeAreaView>

      {/* Add your page content here */}

    </View>
  );
}
```

## Importing and Using Your New Page in `index.ts`
Now to actually integrate this new page you created:

### 1. Modify `index.ts` to have a `useState` for moving between the main page and the new page
To navigate between the main page and your new page, we use `useState` from React. This allows us to simply manage a state that will determine which page to show.

* State Management: `useState` is initialized to `false`, meaning we see the main page. When a navigation trigger (like a button) is pressed, we update the state to true, which will render the new page.

* Back Navigation: The new page receives an `onBack` prop, which is a function that resets the state to `false`, bringing the user back to the main page.

### 2. Add the navigation logic like so:

```ts
// index.ts
import React from 'react';
import { View, SafeAreaView } from 'react-native';
import YourNewPage from '@/components/YourNewPage';

export default function MainPage() {
  // State to control which page is shown
  const [showNewPage, setShowNewPage] = React.useState(false);

  // If new page is active, show it
  if (showNewPage) {
    return <YourNewPage onBack={() => setShowNewPage(false)} />;
  }

  return (
    <SafeAreaView style={styles.container}>
      <View>
        {/*  Add navigation trigger (button, card, etc.) */}
        <TouchableOpacity
          style={styles.card}
          onPress={() => setShowNewPage(true)}
        >
          <Text style={styles.cardText}>Go to New Page</Text>
          <Ionicons name="chevron-forward" size={24} color="black" />
        </TouchableOpacity>
      </View>
    </SafeAreaView>
  );
}
```
