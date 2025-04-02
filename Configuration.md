## How our files work 

This page is to explain how our files and folders are setup and to walkthrough each of them together in order to understand their purposes. By understanding the folders and files you can reconfigure them to your liking if you would like to replicate this project for yourself. 

## Getting Started

When you first download the HuskyBuddies GitHub project, sdp19-huskybuddies, you should see a folder called "HuskyBuddies" which contains the app itself and all of its folders and files. You will also see a "README.md" file, this will explain how to add, set-up, and a blurb on what the app is about. 

## HuskyBuddies Folder

After opening the HuskyBuddies folder you should see the following folders: ".expo", "api", "app", "assets", "backend", "components", "constants", "context", "node_modules", "themes", and "utils". We will walkthrough each of these folders together after going through the files. As for the files you should see there will be: ".env", "app.config.js", "babel.config.js", "expo-env.d.ts", "package-lock.json", "package.json", and "tsconfig.json". The ".env" and "app.config.js" are files made to help streamline the setup of the backend component, firebase, between all developers of Husky Buddies. The "babel.config.js" file is used to allow the app to work on mobile devices. The "expo-env.d.ts" file is to store variables but we have not used it in our project. The "package-lock.json" file locks the current dependencies, keeping the state of the app consistent for all users. The "package.json" fie is part of the react project files, acting similar to the "package-lock.json" file. The "tsconfig.json" file is a configuration file for typescript projects which is what the project is mainly coded in.

## .Expo Folder 

This folder holds files and folders with the dependencies for the app.

## Api Folder 

This folder holds functions for pulling the classes for the "Manage Courses" feature on the settings page during backend use of the app.

## App Folder

As you could guess, here is where most of our app lives. This is where the screens for each of the pages are stored and where they access other parts of the app. Within the app folder is the "screens" folder, if you open it you can see how each one of our main app screens, "Home", "Messages", "Matching", "Scheduler" & "Settings" are created. Each of our five members took on one of these screens to work on. Another member also worked on the layout of the pages and the log-in page which are the files "_layout" and "index" respectively. 

## Assets Folder

This folder contains two folders: "fonts" and "images". These folders store the fonts and images used throughout the app and are pulled from here. An example of an image stored here would be the back button. By pulling the same images and fonts we can keep the app consistent. We needed to do this because as mentioned before there were multiple people working on this project at the same time and we needed a way to keep the app consistent.

## Backend Folder

This folder contains all of the necessities to run the backend for the app which are stored in the "firebase" folder. This includes the backend calls for each of our pages and connects it with our database. We also store the data we used as a "mock" database when initially planning the layout of our database in this folder under the "data" folder. This folder overall is important by giving important features to users such as the ability it will allow them to access their saved information buddies or profile after they log out.

## Components Folder

This folder stores additional components of the app for our screens folder. If a page from the screens section of the app folder leads to an additional component, here is where they are stored and pulled from. For example the events page has the "My Calendar" button on it which leads to the page with a calendar on it, that component is stored here. This additional folder was created as storing all of the screens in the same folder caused navigational bar issues.

## Constants Folder

This is another folder to make it easier to keep the app consistent. Inside this folder is where we store our colors for the app to use throughout the different screens and components. We pulled the hex codes of these colors to match the official UConn logo. 

## Context Folder

This folder stores the file "ThemeContext". This is used as additional backend of the settings page, making the functions on the page available for usage. 

## Node_modules Folder 

This folder holds files and folders with the dependencies for the app.

## Themes Folder 

This folder stores the file "theme". This is used as additional backend of the settings page, setting up the layout of the pages when put in light mode and dark mode. 

## Utils Folder

Here we store more folders, "services", "transform" and "types" to run the backend of functions for pulling the classes for the "Manage Courses" feature on the settings. 


