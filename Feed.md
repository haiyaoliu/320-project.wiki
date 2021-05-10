## Description

## API
### feed/displayRecognitions
HTTP Method: GET  
Description: Display all posts in the database.  
Details: Returns all the posts with the most recently added post first.  
### feed/displayRecognitions/myRecognition
HTTP Method: GET  
Description: Display all posts for the provided user email.  
Details: Returns all the posts for the provided userEmail with the most recently added post first.  

## Frontend
Feed's frontend is divided into two sections, the Post folder which contains Post.js, and the main folder which contains Feed.js and Feed.css. 

### Post.js
Post.js contains the various elements of each post, including the report button (ReportButton function) which brings up the report modal to report a post, the post itself (Post function) which contains the name of the recognizee and recognizer along with the reactions section and the core values section, and the set-up to display each post (the Posts function). It also houses the OnReactionPress function which updates the feed when a reaction or post is made. As well, this file also includes the header for the feed page (FeedHeader function) which allows for sorting between all and my reactions, as well as by date. 

### Feed.js and Feed.css
Feed.js houses the container for the posts themselves, while the Feed.css contains all the CSS styling used in the feed and in each post.

## Features
The feed component has many features, which are described below, and explained further in Functionality:
* The ability to quickly sort between all recognitions and the signed-in employees specific recognitions, as well as by date
* The ability to view the post feed in real time, including the reactions, tags, and names of the recognizee and recognizer
* The ability to react to any post on your feed in real time
* The ability to report any post on your feed

## Functionality
The functionality of the feed component has been designed with a user-focus in mind. The feed can be changed to view all or user-specific posts by tapping one of the two buttons in the top left of the feed labeled "All Recognitions" and "My Recognitions" aptly. As well, your feed can be sorted by date by tapping any of the time intervals listed in the top right of the post feed. In order to react, a user simply has to tap one of the emoji-like pills towards the bottom of any post. If a reaction is tapped again, it will unreact that reaction. In order to report a post, the user can tap the exclamation mark in a circle in the top right of a post, fill out their reason, then submit the post. As well, like any page in the webapp, a user can make a post at any time by tapping the "Write a Post" button in the top right of the page. 

