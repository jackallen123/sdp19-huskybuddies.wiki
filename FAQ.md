## Husky Buddies FAQ

This page outlines Frequently Asked Questions for development of Husky Buddies. The FAQ is intended to help developers and contributors to get started with common questions while working on Husky Buddies. Husky Buddies is built with React Native and uses Expo to streamline the development process.

***

# 1. What is React?

React is an open-source Javascript framework used to build mobile applications for both iOS and Android from a single codebase. React is widely used in web development for many reasons. Chief among those reasons are its component based library which allows developers to reuse UI components, Document Object Model (DOM) structure, and Single-Page Application (SPA) development. React Native is a framework geared towards mobile development for both iOS and Android.

# 2. What is Expo?

Expo is an open-source framework built from the React Native framework. Expo streamlines the cross platform development process for Husky Buddies with Expo SDK (library of components and APIs), Expo Go (application for previewing projects in real-time), and Expo CLI (command line tool for managing projects).

# 3. How do I set up the project?

To set up the Husky Buddies project locally,

I. Clone the repository

In terminal:
`git clone <https://github.com/jackallen123/sdp19-huskybuddies.git>`

II. Navigate to Project Directory

`cd sdp19-huskybuddies`

III. Install Dependencies

`npm i`

IV. Start the Project

`npx expo start`

# 4. How do I run Husky Buddies on mobile?

I. Install Expo Go App. For iOS, the app is available on the App Store. For Android, the app is available on Google Play.

On desktop, navigate to project directory in terminal. Run `cd sdp19-huskybuddies`.

II. Start the project. Run the following command in sdp19-huskybuddies directory

`npx expo start`

Using smartphone camera, scan the QR Code. NOTE: smartphone and desktop device must be on the same network.
Select the generated link to lead to the Expo Go app. On occasion, select “Husky Buddies” in the app to load the project.

QR Code in Expo CLI:

<img width="436" alt="qr_code" src="https://github.com/user-attachments/assets/5b649fe3-0ee0-48e1-b16b-b17e6e0aafec">

QR Code Link on Smartphone:

<img width="436" alt="qr_code" src="https://github.com/user-attachments/assets/ac0097b1-e8b0-4f43-a6c6-7bd460ccff2c">


# 5. How do I manage project dependencies?

Managing dependencies ensures the app stays up-to-date.

In sdp19-huskybuddies directory:

- To install dependencies, run `npm install`

- To update all dependencies `npm update`

- To update a specific dependency `npm update <package-name>`

- To uninstall dependencies `npm uninstall <package-name>`

# 6. How do I test the app using emulators?

Expo supports emulators for iOS and Android. For iOS,

I. Ensure Xcode is fully installed. On Mac OS, Xcode can be downloaded on the app store. NOTE: Xcode is exclusive to macOS
In project directory, run `npx expo start`

II. Press `i` to start iOS emulator

For Android,
I. Ensure Android studio is fully installed
II. Initialize emulator from Android Studio
III. In project directory, run `npx expo start`
IV. Press `a` to start Android emulator

<img width="300" alt="pressa_i" src="https://github.com/user-attachments/assets/9e2a2bc1-8cce-4cf4-bbb1-f99d186141c1">


# 7. How do I test the app on desktop?

Husky Buddies is designed primarily for a mobile application. However, the app’s functionality can be viewed using a web browser.

I. Start the project by running `npx expo start`.

II. Press `w` in Expo CLI or copy the link from “Web is waiting on http://localhost:8081” 

# 8. Why won’t the app load?

If there are no clear errors stated, it can be caused by package dependencies needing to be updated or poor network connectivity.

In the first case, update project dependencies by running `npm install`. In the second case, running the app on mobile will show the metro bundler status as incomplete while trying to initialize modules to run Husky Buddies. 

Modules loading in Expo CLI:

<img width="300" alt="expo" src="https://github.com/user-attachments/assets/6e5ef0af-0a20-42d9-a29f-aed31543e00e">

Application loading on mobile: 

<img width="300" alt="expo" src="https://github.com/user-attachments/assets/2ab85f96-528b-44dc-9b80-5f1b997319a0">


# 9. How can I add a feature to the project?

I. Familiarize yourself with the HuskyBuddies codebase to understand the project structure before contributing.

II. Create a feature branch. In terminal, `git checkout -b <feature>/<new-feature-name>`.

III. Ensure the feature branch is caught up with the most recent updates from the main branch. `git fetch origin`.

IV. Switch to feature branch, `git checkout feature-branch`.

V. Merge or rebase the main branch to bring in changes from main branch to feature branch, if necessary.

VI. Commit changes by running `git commit -m “[feature update]`.

VII. Create a pull request in GitHub repo.

# 10. What should I do if I face a dependency issue?

In event of a dependency issue, reinstall dependencies by running npm install or manually resolve conflicting versions of the package.json file by using Visual Studio Code’s merge editor. 

# 11. How do I check that a dependency was installed?

Open the `package.json` file in your feature branch. If the dependency is included under the dependencies or devDependencies sections, it is installed. 

For example, in `package.json`
>  "dependencies": {
>    "@expo/vector-icons": "^14.0.4",
>    "@react-native-async-storage/async-storage": "1.23.1",
>    "@react-native-community/datetimepicker": "github:react-native-community/datetimepicker",
>    "@react-native-community/masked-view": "^0.1.11",

If the dependency was not correctly installed, you can reinstall by running npm install <dependency>.

# 12. How can I understand what is making my application malfunction?

After launching the app, check error messages in the Expo CLI as well as the Expo Debugger. The Expo Debugger includes information about warnings and runtime errors.


# 13. What if the app is not loading recent project changes? 

Changes might not be reflected after restarting a new instance of the app for multiple reasons. Likely this is caused by pulling changes from another branch and running a build with old dependencies. To fix, clear the bundler cache using the following command:

`npx expo start --clear`.

# 14. What is Firebase?
Built by Google, Firebase is a Backend-as-a-Service platform that provides app development tools. The array of tools allows for stream-lined development. For Husky Buddies, key tools include

* Authentication 
	* Built in security and session management.
	* Used for secure user sign in and sign up (email/password).
* NoSQL database 
	* Firestore stores and syncs data in app across devices. 
	* Used to manage events, handle direct messaging, enable student matching, and store user app preferences.
* Cloud storage
	* Store user-generated files. 
	* Store photos uploaded by users to their profiles.
* Analytics
	* Track traffic and writes to application to provide insight on application usage.

# 15. How is data structured in Firebase?
<img width="840" alt="fbDB-1" src="https://github.com/user-attachments/assets/3b0315d7-d256-4514-ab95-228f4e2c10ed">

<img width="840" alt="fbDB-2" src="https://github.com/user-attachments/assets/03db6028-a122-44a7-8a8e-6f00ae62c669">

# 16. How do I debug when implementing backend?

When implementing backend, `console.log()` and `console.error()` statements are useful for checking for an expected output. 

Log statements are particularly useful for viewing the output of a fetch to the database when inspecting component logic.

For example, debugging a message fetch in `SingleChat.tsx`,

```//Fetch messages between logged-in user and other user (of the selected chat) upon press/when component mounts...
useEffect(() => {
  console.log("\n \n Chat Messages:", chatMessages)
  console.log("Checking userId and otherUserId before fetching messages...");
  console.log("userId:", userId);
  console.log("otherUserId:", otherUserId);

  if (!userId || !otherUserId) {
    console.warn("[!] userId or otherUserId missing. Skipping message fetch...");
    return; // exit effect if a uid is missing
  }

  console.log("Fetching messages between:", userId, "and", otherUserId); // called whenever messages are updated in Firestore

  const unsubscribe = getMessages(userId, otherUserId, async (messages: any[]) => {
    console.log("Messages from Firestore:", messages);
```

The console log statements confirm the expected user IDs and that the expected messages are returned from Firestore.

