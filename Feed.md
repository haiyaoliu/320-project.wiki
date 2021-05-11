## Description
The feed is the main focus of the app. It is a live updating list of all the posts made by employees recognizing their peers. It allows the user to see the most recent posts right at the top of the page and react to these posts. Filtering and reporting are also options in this component.

## Features
The feed component has many features, which are described below, and explained further in Functionality:
* The ability to quickly sort between all recognitions and the signed-in employees specific recognitions, as well as by date
* The ability to view the post feed in real time, including the reactions, tags, and names of the recognizee and recognizer
* The ability to react to any post on your feed in real time
* The ability to report any post on your feed

## Functionality
The functionality of the feed component has been designed with a user-focus in mind. The feed can be changed to view all or user-specific posts by tapping one of the two buttons in the top left of the feed labeled "All Recognitions" and "My Recognitions" aptly. As well, your feed can be sorted by date by tapping any of the time intervals listed in the top right of the post feed. In order to react, a user simply has to tap one of the emoji-like pills towards the bottom of any post. If a reaction is tapped again, it will unreact that reaction. In order to report a post, the user can tap the exclamation mark in a circle in the top right of a post, fill out their reason, then submit the post. As well, like any page in the webapp, a user can make a post at any time by tapping the "Write a Post" button in the top right of the page. 

## API
### feed/displayRecognitions
HTTP Method: GET  
Description: Display all posts in the database.  
Details: Returns all the posts with the most recently added post first.  
### feed/displayRecognitions/dashboardFilter  
HTTP Method: POST  
Description: Display all posts for the provided user email, core value(s), or date range.  
Details: Returns all the posts for the provided userEmail, or all the posts for the provided values which are either core value(s) or a date range with the most recently added post first.  
### feed/displayRecognitions/myRecognition
HTTP Method: POST  
Description: Display all posts for the provided user email.  
Details: Returns all the posts for the provided userEmail with the most recently added post first.  
### feed/displayRecognitions/coreValues
HTTP Method: POST  
Description: Display all posts for the provided core value(s).  
Details: Returns all the posts for the provided values with the most recently added post first.  
### feed/addReaction/like/:postId
HTTP Method: PATCH  
Description: Adds like to the selected post if the user has not reacted yet, and removes their like from the post if they have already reacted.  
Details: Adds the provided reacterName, which should be the signed in user's email, to the like field in the provided post's Write model if the email is not already in the array and increments likeCount by one. If the email is already in the like array, it removes the provided reacterName from the like field and decreases likeCount by one.  
### feed/addReaction/celebrate/:postId
HTTP Method: PATCH  
Description: Adds celebrate to the selected post if the user has not reacted yet, and removes their celebrate from the post if they have already reacted.  
Details: Adds the provided reacterName, which should be the signed in user's email, to the celebrate field in the provided post's Write model if the email is not already in the array and increments celebrateCount by one. If the email is already in the celebrate array, it removes the provided reacterName from the celebrate field and decreases celebrateCount by one.  
### feed/addReaction/support/:postId
HTTP Method: PATCH  
Description: Adds support to the selected post if the user has not reacted yet, and removes their support from the post if they have already reacted.  
Details: Adds the provided reacterName, which should be the signed in user's email, to the support field in the provided post's Write model if the email is not already in the array and increments supportCount by one. If the email is already in the support array, it removes the provided reacterName from the support field and decreases supportCount by one.  
### feed/addReaction/love/:postId
HTTP Method: PATCH  
Description: Adds love to the selected post if the user has not reacted yet, and removes their love from the post if they have already reacted.  
Details: Adds the provided reacterName, which should be the signed in user's email, to the love field in the provided post's Write model if the email is not already in the array and increments loveCount by one. If the email is already in the love array, it removes the provided reacterName from the love field and decreases loveCount by one.  
### feed/addReaction/insightful/:postId
HTTP Method: PATCH  
Description: Adds insightful to the selected post if the user has not reacted yet, and removes their insightful from the post if they have already reacted.  
Details: Adds the provided reacterName, which should be the signed in user's email, to the insightful field in the provided post's Write model if the email is not already in the array and increments insightfulCount by one. If the email is already in the insightful array, it removes the provided reacterName from the insightful field and decreases insightfulCount by one.  
### feed/addReaction/curious/:postId
HTTP Method: PATCH  
Description: Adds curious to the selected post if the user has not reacted yet, and removes their curious from the post if they have already reacted.  
Details: Adds the provided reacterName, which should be the signed in user's email, to the curious field in the provided post's Write model if the email is not already in the array and increments curiousCount by one. If the email is already in the curious array, it removes the provided reacterName from the curious field and decreases curiousCount by one.  
### reports/writeReport/:postId
HTTP Method: PATCH  
Description: Report the selected post. You must provide a report reason supplying the reason for reporting the post.  
Details: Changes reported field to true and adds the provided reportReason to the Write model for the post.  

## Frontend
Feed's frontend is divided into two sections, the Post folder which contains Post.js, and the main folder which contains Feed.js and Feed.css. 

### Post.js
Post.js contains the various elements of each post, including the report button (ReportButton function) which brings up the report modal to report a post, the post itself (Post function) which contains the name of the recognizee and recognizer along with the reactions section and the core values section, and the set-up to display each post (the Posts function). It also houses the OnReactionPress function which updates the feed when a reaction or post is made. As well, this file also includes the header for the feed page (FeedHeader function) which allows for sorting between all and my reactions, as well as by date. 

### Feed.js and Feed.css
Feed.js houses the container for the posts themselves, while the Feed.css contains all the CSS styling used in the feed and in each post.