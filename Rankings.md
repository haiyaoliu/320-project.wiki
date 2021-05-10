## Description
The rankings component is used to store any and all information regarding the Top Employees page of the webapp. The folder for this component can be found in the /src/components/Rankings directory of the web app.

## Features
The component main role is to show the user the top employees as described in this document, some features are:
* The ability to view the name and avatar of top 3 employees, and how many times they are being recognized
* The ability to view the ranking in real time.

## Functionality
The function of this component is to display the avatar and the name of the employees who are recognized by other peers most frequently.

## API
### ranking/employeeName
HTTP Method: GET  
Description: Display the top employees who being recognized most frequently by other employees.  
Details: Returns the sorted list of employees' name based on the number of times they are being recognized by other peers.

### ranking/getAvatar
HTTP Method: GET  
Description: Display the avatars of top employees who being recognized most frequently by other employees.  
Details: Returns the source url for employees' avatar.

## Frontend
The frontend for the Rankings component is divided into two groups, the folder named images which contains the graphics of this component, and the main folder which contains Rankings.js and Rankings.css, each of which plays a role in the integration and visuals of the Top Employees page. The Rankings.js file primarily contains the Rankings function, which has the bulk of the integration for the component, as well as the layout of the page itself, which can be found in the return of this function. Rankings.css contains the CSS styling for the Rankings.js file, and for the overall Rankings component.