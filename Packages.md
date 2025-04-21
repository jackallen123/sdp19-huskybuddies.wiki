# What are packages?

A React package is a library or collection of code made up of components, functions, or utilities. A package allows developers to reuse its classes or functions in their React environment to implement new UI behaviors. A large amount of packages are open-source which is ideal for customizing functionality of a package and lowering costs for Husky Buddies.

# What is the difference between package.json and package-lock.json?

Package.json and package-lock.json work together to manage project dependencies. 

## A. Package.json

Package.json is the main configuration file for a Node project. It outlines the metadata of a project like name, main, and version. 

> package.json:{
>  "name": "huskybuddies",
>  "main": "expo-router/entry",
>  "version": "1.0.0",

The file also includes dependencies for the project which are specified by name and version number. Dependencies are categorized as dependencies for production (which are required for the project to run) or dependencies for development environments under the label “devDependencies.” Running npm install <package-name> will add a needed dependency to the list in the package.json file.

It is important to note that package.json is included in Git commits to allow dependency configurations across Husky Buddies feature branches. Conflicts often occur within this file which can be resolved by following steps outlined in the FAQ page. 

Example package.json dependencies:

> "dependencies": {
>    "@expo/vector-icons": "^14.0.4",
>    "@react-native-async-storage/async-storage": "1.23.1",
>    "@react-native-community/datetimepicker": "github:react-native-community/datetimepicker",
>    "@react-native-community/masked-view": "^0.1.11",
>    "@react-native-community/slider": "4.5.5",
>    "@react-native-picker/picker": "2.9.0",
>    "@react-navigation/native": "^6.1.18",
>    "@react-navigation/native-stack": "^6.11.0",
>    "@react-navigation/stack": "^6.4.1",
>    "@types/react-router-dom": "^5.3.3",
>    "axios": "^1.7.7",
>    "expo": "^52.0.6",
>    "expo-constants": "~17.0.3",
>    "expo-font": "~13.0.1",
>    "expo-image-picker": "~16.0.1",
>    "expo-linking": "~7.0.2",
>    "expo-router": "~4.0.5",
>    "expo-splash-screen": "~0.29.9",
>    "expo-status-bar": "~2.0.0",
>    "expo-system-ui": "~4.0.2",
>    "expo-web-browser": "~14.0.1",
>    "lucide-react-native": "^0.446.0",
>    "react": "18.3.1",
>    "react-calendar": "^5.0.0",
>    "react-dom": "18.3.1",
>    "react-native": "0.76.1",
>    "react-native-elements": "^3.4.3",
>    "react-native-gesture-handler": "~2.20.2",
>    "react-native-reanimated": "~3.16.1",
>    "react-native-safe-area-context": "4.12.0",
>    "react-native-screens": "~4.0.0",
>    "react-native-uuid": "^2.0.3",
>    "react-native-web": "~0.19.13",
>    "react-router": "^6.26.2",
>    "react-router-dom": "^6.26.2",
>    "react-router-native": "^6.26.2"
>  },

Example package-lock.json devDependencies:

>  "devDependencies": {
>    "@babel/core": "^7.24.0",
>    "@types/jest": "^29.5.12",
>    "@types/react": "~18.3.12",
>    "@types/react-test-renderer": "^18.0.7",
>    "jest": "^29.4.0",
>    "jest-expo": "~52.0.1",
>    "react-test-renderer": "18.2.0",
>    "typescript": "~5.3.3"
>  },

## B. Package-lock.json

Package-lock.json relates dependencies and sub dependencies to a specific version. It “locks” the versions for dependencies so they are consistent through the project environments. This way, each developer uses the same versions of dependencies and prevents unintentional version changes. Even so, feature branches can have slight variations in dependencies. Package-lock.json is automatically updated when a package manager like NPM is used to install, update, or uninstall packages.

package-lock.json:
> {
>  "name": "huskybuddies",
>  "version": "1.0.0",
>  "lockfileVersion": 3,
>  "requires": true,
>  "packages": {
>    "": {
>      "name": "huskybuddies",
>      "version": "1.0.0",
>      "dependencies": {
>        "@expo/vector-icons": "^14.0.4",
>        "@react-native-async-storage/async-storage": "1.23.1",
>        "@react-native-community/datetimepicker": "github:react-native-community/datetimepicker",
>        "@react-native-community/masked-view": "^0.1.11",
>        "@react-native-community/slider": "4.5.5",
>        "@react-native-picker/picker": "2.9.0",
>        "@react-navigation/native": "^6.1.18",
>        "@react-navigation/native-stack": "^6.11.0",
>        "@react-navigation/stack": "^6.4.1",
>        "@types/react-router-dom": "^5.3.3",

Similar to package.json, package-lock.json is included in Git commits to ensure the same dependency configurations are maintained across feature branches.

***

Packages must be regularly managed throughout the development of a React application. Continuous management includes installing, updating, and uninstalling packages. By managing package usage, features like reliability or speed can make one package more ideal for a React project than another. 

The most common React package managers are NPM (Node Package Manager) and Yarn. Either package managers can be used to prevent nested dependencies and handle package installation. The difference between the two packages. NPM is a default package manager for Node.js and contains a large array of open-source packages. Yarn, on the other hand, was developed by Facebook and is often chosen for (on average) faster installation speeds and greater reliability provided by its offline installation capabilities. Choosing between the two is dependent on a given project and workflow needs. For Husky Buddies, NPM was chosen for its access to a wider range of open-source packages.

# How to work with packages?

1. Install package. Open terminal and run the following command within Husky Buddies project directory.

In terminal,
`npm install <package-name>`

In terminal,
`npm install react-native`

2. Import package in component file. 

File.tsx:
`Import <package-name> from ‘<package-name>’;`

For example, in the file for React component SingleChat.tsx, 

SingleChat.tsx:
`Import uuid from ‘react-native-uuid’;`

Multiple components can be imported as a list shown in the following statement,

File.tsx
`import {<component1>, <component2>} from 'react-native';`

SingleChat.tsx:
`import {Dimensions, Image} from 'react-native';`

3. Use Package

To use the package, implement the functionalities as desired in the component.

For example,
SingleChat.tsx: 
> Dimensions component
> const styles = StyleSheet.create({
>    banner: {
>        width: Dimensions.get('window').width,
>        padding: 20,
>        paddingTop: 60,
>        marginBottom: 20,
>    }


SingleChat.tsx: 
> Images component
> interface UserBannerProps {
>    firstName: string;
>    lastName: string;
>    profilePicture: string;
>  }
>   const UserBanner: React.FC<UserBannerProps> = ({ firstName, lastName, profilePicture }) => {
>    return (
>      <View style={styles.userBanner}>
>        <Image source={{ uri: profilePicture }} style={styles.profilePicture} />
>        <Text style={styles.userBannerText}>{`${firstName} ${lastName}`}</Text>
>      </View>
>    );
>  };


# Important Dependencies

## a. React & React Native

React is a dependency which Husky Buddies requires to function properly. React is a core library that allows Husky Buddies to be a single-page application with a dynamic user interface. React Native is another core dependency used by Husky Buddies to support mobile application development for iOS and Android devices. React relies on dependencies that are specific to web applications while React Native’s dependencies are platform-specific. Used together, React and React Native support web and mobile development with similar user interface across both platforms.

Home page on desktop:

<img width="500" alt="web" src="https://github.com/user-attachments/assets/bf1cb7b2-00a6-4caa-998a-ff2eee179304">

Home page on mobile:

<img width="300" alt="web" src="https://github.com/user-attachments/assets/1e6cacee-0250-4202-9793-afb453155a86">

## b. Expo

Expo is a dependency which supports @react-native to streamline the mobile development process. Expo includes an SDK (Software Development Kit) with integrated components specific to mobile applications. The most advantageous use of Expo for Husky Buddies is the single codebase which can be shared for the development of applications across iOS and Android devices. As such, Expo nullifies the need for two separate codebases that support Husky Buddies on both iOS and Android devices.

In addition, Expo Go is a mobile application that is used while developing Husky Buddies. Expo Go allows developers to actively view updates to the codebase during development in real time. For example, The mobile app allows an instant preview of the application after scanning a QR code. Furthermore, the Expo Command Line Interface can be used to view errors and bugs in real time as they occur. The combination of Expo Go and the Expo CLI simplify development of Husky Buddies by enabling multiple developers to simultaneously test and tweak new features without additional configuration. In practice, this efficiency gives way to quick iterations.


To initialize the Expo CLI, run the following command,

In terminal:
`npx expo start`

Expo CLI:

<img width="400" alt="expo" src="https://github.com/user-attachments/assets/6279d6ec-51cc-4e0b-a95b-da26f61aa17a">


Overall, Expo is ideal for Husky Buddies because it allows rapid prototyping and curtails the need for development using both Xcode and Android Studio.

## c. @react-navigation
@react-navigation/native, @react-navigation/native-stack, and @react-navigation/stack are dependencies which overall handle users’ navigation between pages of Husky Buddies. reactive-navigation/native specifically provides components to manage the navigation bar at the bottom of the application window. @react-navigation/native-stack allows faster transition between screens. Lastly, @react-navigation/stack grants developers to implement more complex screen transitions.


##d. @react-native-async-storage/async-storage
@react-native-async-storage/async-storage is a dependency that provides an unencrypted, asynchronous key-value storage system. For Husky Buddies, it is used to store and retrieve messages between a logged in user and their friends on each device. on a user's device. @react-native-async-storage/async-storage uses API methods like getItem, setItem, and removeItem for managing data. Ultimately, this module allows message data to persist between app restarts.

For example, storing messages in SingleChat.tsx:

```
  try { 
    await AsyncStorage.setItem(`chat_${userId}_${otherUserId}`, JSON.stringify(updatedMessages)); //store new messages in AsyncStorage
  } catch (error) {
    console.error("Error storing messages:", error);
  }
};
```

## e. @react-native-firebase/app
@react-native-firebase/app is the central Firebase module used to initialize Firebase services within a React Native application. For Husky Buddies, this module is required to connect to Firebase’s development tools.

@react-native-firebase/app is refernced in `serverConfig.js` when to initialize and a reference to the Cloud Firestore database instance and the application.

```
/*
    * Firebase configuration file specifically for serverless functions
*/

const { initializeApp } = require("firebase/app");
const { getFirestore } = require("firebase/firestore");

// these will be fetched from vercel secrets
const firebaseConfig = {
  apiKey: process.env.FIREBASE_API_KEY,
  authDomain: process.env.FIREBASE_AUTH_DOMAIN,
  projectId: process.env.FIREBASE_PROJECT_ID,
  storageBucket: process.env.FIREBASE_STORAGE_BUCKET,
  messagingSenderId: process.env.FIREBASE_MESSAGING_SENDER_ID,
  appId: process.env.FIREBASE_APP_ID,
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app); //NOTE

module.exports = { db };
```

## f. @react-native-firebase/auth
@react-native-firebase/auth is used for user authentication in Husky Buddies. This module enables sign in/out and session management using email and password.

Most relevant is the email/password sign-in logic from `authService.js`:

```
const signIn = async (email, password) => {
    try {
        const userCredential = await signInWithEmailAndPassword(auth, email, password);
        return userCredential.user;
    } catch (error) {
        console.error("Error signing in:", error.message);
        throw error;
    }
};
```