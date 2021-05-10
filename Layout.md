## Description
The Layout component is used to house the necessary files to render and add functionality to the left-hand menu bar and navbar found at the top of the screen on every page in the webapp. The folder itself can be found in src/components/Layout in the directory of the webapp.

## Features
The Layout component has many features, which are described below, and explained further in Functionality:
* The ability to open the post modal through the navbar to write a recognition at anytime, anywhere in the app
* The ability to navigate to any page of the app through the menu bar
* The ability to log out the current user and return to the login page through the menu bar

## Functionality
The Layout component is an ever present element on the screen throughout the entire app. The menu bar and navbar appear on every page to enable easy navigation. The menu bar on the left-hand side of the screen has navlinks to each and every page of the app and a button to log out. The pages are organized into many different categories. The general category includes the main pages of the app the dashboard, accessed through clicking the UKG logo at the top of the menu bar or clicking home, and the top employees page. The filter category includes ways to further filter the feed with the option to sort by my recognitions, core values, and date. The tools category is only seen by managers, who all have admin permissions, by checking if the current user is a manager and only showing tools if it is true. Tools include the reports page and employee data pages. The manage category includes the my data page and the ability to log out. The navbar at the top of the screen houses the "Write a Post" button located in the top right. This allows a user to open the post modal and write a recognition at anytime as they navigate the many pages of the app. This allows the main functionality of the app to be accessed at anytime.

## API
### write/getInfo/getCurrentUser
HTTP Method: POST  
Description: Receive the provided user's first name, last name, position title, company name, if they are a manager, and employee id.  
Details: Returns the firstName, lastName, positionTitle, companyName, isManager, and employedId fields of the provided user's User model.  

## Frontend
The Layout frontend is divided into two sections, the main folder which contains Layout.js and Layout.css which handles the integration and visual of the navbar, and the Sidebar folder, which contains Sidebar.js and Sidebar.css, the files that provided the integration and visuals of the menubar on the left of the webapp.

### Layout.js and Layout.css
Layout.js contains the Layout function, which houses much of the integration for the overall layout of the top navbar, as well as the visuals of the navbar itself, which can be found in the return of this function. The Navbar, Row & Col, Conatiner, Form, and InputGroup from react-bootstrap are used here. The Layout.css file contains the CSS styling for the Layout.js file.

### Sidebar.js and Sidebar.css
Sidebar.js contains the Sidebar function, which houses the integration and visual elements of the menubar shown on the side of the page. The visual elements can be seen in the return of this function, and primarily includes a Navbar from react-bootstrap. The Sidebar.css file contains the CSS styling for the Sidebar.js file.