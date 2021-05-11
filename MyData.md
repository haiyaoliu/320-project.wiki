## Description
MyData allows a user to view a tally of the core value recognitions they have received. It also allows any user to download their own personal data and recognitions, and a manager to download the data of all the users in the company.

## Features
The MyData component has a handful of useful features for both normal employees and managers alike:
* The ability to view the signed-in user's core value tally, which keeps track of which core values the user is proficient in
* The ability to download the user's personal data and recognitions
* The ability for managers to download the data of all users in the company

## Functionality
The functionality of the MyData component is designed to provide the user with the chance to view their core-value progress, and to download either user data or all employee data, depending on if the user is a manager or normal employee. The MyData component can be accessed by clicking the My Data option under Manage in the left-hand menu bar. The Employee Data variant can be accessed through the Employee Data option under Tools on the left-hand menu bar, though this option will only be available if the user is a manager. From either menu, the user can see the tally of each of their received recognitions by core value, each value of 100 changes the color of the tally circle and restarts the circular dial. As well, in the top left, the normal user under My Data can download their own data, while a manager under Top Employees can download either their own data, or the data of the whole company.

## API
### feed/myData
HTTP Method: POST  
Description: Receive the provided user's tally of the number of times they received each core value in recognitions.  
Details: Returns a JSON of all the core values of the company and the number of times the provided userEmail received them in recognitions.  
### write/getInfo/getCurrentUser
HTTP Method: POST  
Description: Receive the provided user's first name, last name, position title, company name, if they are a manager, and employee id.  
Details: Returns the firstName, lastName, positionTitle, companyName, isManager, and employedId fields of the provided email's User model.  
### feed/displayRecognitions
HTTP Method: GET  
Description: Display all posts in the database.  
Details: Returns all the posts with the most recently added post first.  
### feed/displayRecognitions/myRecognition
HTTP Method: POST  
Description: Display all posts for the provided user email.  
Details: Returns all the posts for the provided userEmail with the most recently added post first.  

## Frontend
The frontend for MyData is divided into two main sections, which are the main folder with MyData.js, EmployeeData.js, and MyData.css, as well as the Tally folder, which has Tally.js. 

### MyData.js/EmployeeData.js & MyData.css
MyData.js contains all the integration and visual elements of the My Data page, and likewise EmployeeData.js contains the integration and visual elements of the Employee Data page. This includes both the header, as well as the download button(s) in the top left of the page. MyData.css contains all the CSS styling used in the MyData.js and EmployeeData.js files.

### Tally.js
Tally.js contains the integration and visual elements of the tally circles seen in either the My Data or Employee Data pages. It uses react-circular-progressbar to create the tally circles.
