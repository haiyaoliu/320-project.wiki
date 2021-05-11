## Description
Filter allows the user to specify which recognition posts they would like to view in the feed. They can filter by My Recognitions, Core Values, and Date. The core values are those of the company and date can be in a range of Past Day, Past Week, Past Month, Past Year, and All Time.

## Features
The filter component has a series of useful features which allow for filtering through posts that are found in the normal feed:
* The ability to sort by all recognitions, or the recognitions received by the user signed in
* The ability to sort by a specific core value tag
* The ability to sort by either past day, week, month, year, or all time

## Functionality
The functionality of the filter component has been designed to allow for users to find posts that meet specific requirements, such as by core value, personal recognitions, and by date. Core values can be sorted by clicking the Core Values option in the left-hand menu bar, and choosing a core value in the dropdown that appears towards the top of the feed. The user can sort by personal recognitions by clicking My Recognitions at the top of the feed or in the left-hand menu under filters, and a date option can be picked by clicking any of the date options in the button towards the top of the feed, or by tapping Date in the left-hand menu bar, and choosing a date option in the top left.

## API
### feed/displayRecognitions/dashboardFilter  
HTTP Method: POST  
Description: Display all posts for the provided user email, core value(s), or date range.  
Details: Returns all the posts for the provided userEmail, or the provided values which are either core value(s) or a date range with the most recently added post first.  
### feed/displayRecognitions/myRecognition
HTTP Method: POST  
Description: Display all posts for the provided user email.  
Details: Returns all the posts for the provided userEmail with the most recently added post first.  
### feed/displayRecognitions/coreValues
HTTP Method: POST  
Description: Display all posts for the provided core value(s).  
Details: Returns all the posts for the provided values with the most recently added post first.  

## Frontend
The filter component consists of two main folders, the Filter folder which contains Filter.js, and the FilterFeed folder, which contains FilterFeed.js and FilterFeed.css, as well as the sub-foldr FilterPost which contains FilterPost.js.

### Filter.js
Filter.js is a relatively simple file that contains the Filter function, which supports the main Layout div of the filter page, and contains the forceUpdate capability.

### FilterFeed.js & FilterFeed.css
FilterFeed.js is a similarly simple file that holds the Container div of the feed used in the filtering menu. FilterFeed.css contains the CSS styling used in the filter component.

### FilterPost.js
FilterPost.js contains the integration, as well as the visual elements used for each individual post, similar to that of the main feed. As well, it has the visual elements at the top of the filter feed, like the date button bar and the core value dropdown.
