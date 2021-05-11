## Description
Filter allows the user to specify which recognition posts they would like to view in the feed. They can filter by My Recognitions, Core Values, and Date. The core values are those of the company and date can be in a range of Past Day, Past Week, Past Month, Past Year, and All Time.

## Features


## Functionality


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

### FilterFeed.js & FilterFeed.css

### FilterPost.js