## How our files work 

This page is to explain how our files and folders are setup and to walkthrough each of them together in order to understand their purposes. By understanding the folders and files you can reconfigure them to your liking if you would like to replicate this project for yourself. 

## Getting Started

When you first download the HuskyBuddies GitHub project, sdp19-huskybuddies, you should see a folder called "HuskyBuddies" which contains the app itself and all of its folders and files. You will also see a ".expo" folder, "README.md" file, and "package-lock.json" file. The folder is there because this is an expo project. The first file is just to explain how to add, set-up, and a blurb on what the app is about. The second file is to lock in the versions of packages and dependencies of the app.

## HuskyBuddies Folder

After opening the HuskyBuddies folder you should see the following folders: ".expo", "app", "assets", "backend", "components", "constants", "node_modules" and "utils" . We will walkthrough each of these folders together except the expo as this is the same deal as previously stated and the "node_modules" folderas it just holds the dependencies for the app. As for the files you should see ".gitignore", "app.json", "babel.config.js", "expo-env.d.ts", "package-lock.json", "package.json", "README.md", and "tsconfig.json". The ".gitignore" file is a file made in git repositories to ignore files that are not currently being used in the project. The "app.json" file is used to store and communicate data objects within the app. The "babel.config.js" file is used to allow the app to work on mobile devices. The "expo-env.d.ts" file is to store variables but we have not used it in our project. The "package-lock.json" file is the same deal as previously stated. The "package.json" fie is part of the react project files, similar to the "package-lock.json" file. The "README.md" file is the same deal as previously stated but for expo. The "tsconfig.json" file is a configuration file for typescript projects which is what the project is mainly coded in.

## App Folder

As you could guess, here is where most of our app lives and accesses other parts of the app. Within the app folder is the screens folder, if you open it you can see how each one of our main app pages,"Home", "Message", "Matching","Events" & "Settings" are created. Four of our five members took on one of these screens to make. While the other took the one on the one outside of the screens folder is where the log-in page and other pages are located. 

## Assets Folder

This folder contains two folders: "fonts" and "images". These folders store the fonts and images used throughout the app and are pulled from here. An example of an image stored here would be the back button. By pulling the same images and fonts we can keep the app consistent. We needed to do this because as mentioned before there were multiple people working on this project at the same time and we needed a way to keep the app consistent.

## Backend Folder

This folder contains all of the necessities to run the backend for the app. This would contain things like pulling the classes for the "Manage Courses" feature on the settings page or web scraping. We also store the data for each user in this folder. That way all users will be able to access their saved information such as buddies or profile even after they log out.

## Components Folder

This folder stores additional screens for our screens folder. If a page from the screens section of the app folder leads to an additional screen here is where they are stored and pulled from. For example the events page has the "My Calendar" button on it which leader to the calendar page, that calendar page is stored here. This additional screen folder was created as storing all of the screens in the same folder caused navigational bar issues.

## Constants Folder

This is another folder to make it easier to keep the app consistent. Inside this folder is where we store our colors for the app to use throughout the different screens. We pulled the hex codes of these colors to match the official UConn logo. 

## Utils Folder

Here we store more files to run the backend file such as the course display after web scrapping.



