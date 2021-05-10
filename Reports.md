## Description
Reports allows a manager, who all have admin permissions, to view recognition posts that have been reported by users. The reported posts are displayed in a similar manner to the feed, but also include options for the manager to either approve or deny the report. Approving a report permanently deletes the post from the database and denying a report allows the post to continue being shown in the feed. This decision can be made by referencing the report info provided by the users while making a report.

## Features

## Functionality

## API
### reports/displayReports
HTTP Method: GET  
Description: Display all posts that have been reported.  
Details: Returns all the posts where reported is true with the most recently added post first.  
### reports/approveReport/:postId
HTTP Method: DELETE  
Description: Approves the report of the provided post and deletes it.  
Details: Deletes the provided post from the database.  
### reports/denyReport/:postId
HTTP Method: PATCH  
Description: Denies the report of the provided post by indicating it is no longer reported and removing and replacing the report reasons to just say "Report denied".  
Details: Changes the reported field to false and changes the reportReason field to "Report denied".  

## Frontend
The Reports component's frontend is divided into two main parts, the ReportPost folder which contains ReportPost.js and ReportPost.css, the files necessary for displaying the individual posts as well as the approve/deny button, and the Reports main folder, which contains Reports.js and Reports.css, the files necessary for header and integration of the page.

### ReportPost.js and ReportPost.css
ReportPost.js contains the Report and ReportsList constants, which contain the approve/deny button capabilities as well as the card for displaying the post itself, similar to that of the post feed, and the integration (which is further explained in the API section) for the report information respectively. The ReportPost.css on the other hand contains all the CSS styling used in the ReportPost.js file.

### Reports.js and Reports.css
Reports.js contains the Reports function, which contains some of the integration (which is further explained in the API section), as well as the container for the header located at the top of the page, which can be found in the return. Reports.css contains the CSS styling for the Reports.js file. 