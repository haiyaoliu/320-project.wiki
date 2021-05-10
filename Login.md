## Description
The Login component is the first thing user will see when they use this web app. It is a basic login interface where user can type in their email address and password to login the web app.

## Features
The features of this component are:
* The ability to verify if the email and password users type in are correct or not
* The ability to notify user if they type in the wrong username/password.
* The ability to allow user login and redirect to the Dashboard component to see the web app main interfaces.
* The ability to note the name of the current user which is helpful for other components to use.

## Functionality
This component function is apparently allow user to login to the web app, the basic step of every web app that required users login to use. It also act as the defend layer where only allow users of a specific company to login and see information of that company.

## API
### /login
HTTP Method: POST  
Description: Authentication step. Check if the email and password are correct.  
Details: Returns the session login token which allow user to login if the password is correct, and return login failed if not.  

## Frontend
The login frontend contain a form group with 2 fields, email field and password with the Login button.