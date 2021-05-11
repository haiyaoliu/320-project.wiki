## Description


## Features
The MyData component has a handful of useful features for both normal employees and managers alike:
* The ability to view the signed-in user's core value tally, which keeps track of which core values the user is proficient in
* The ability to download the user's personal data and recognitions
* The ability for managers to download the data of all users in the company

## Functionality
The functionality of the MyData component is designed to provide the user with the chance to view their core-value progress, and to download either user data or all employee data, depending on if the user is a manager or normal employee. The MyData component can be accessed by clicking the My Data option under Manage in the left-hand menu bar. The Employee Data variant can be accessed through the Employee Data option under Tools on the left-hand menu bar, though this option will only be available if the user is a manager. From either menu, the user can see the tally of each of their received recognitions by core value, each value of 100 changes the color of the tally circle and restarts the circular dial. As well, in the top left, the normal user under My Data can download their own data, while a manager under Top Employees can download either their own data, or the data of the whole company.

## API
### write/getInfo/getCurrentUser
HTTP Method: POST  
Description: Receive the provided user's first name, last name, position title, company name, if they are a manager, and employee id.  
Details: Returns the firstName, lastName, positionTitle, companyName, isManager, and employedId fields of the provided user's User model.  

## Frontend