## Description
The Layout component is used to house the necessary files to render and add functionality to the left-hand menu bar and navbar found at the top of the screen on every page in the webapp. The folder itself can be found in src/components/Layout in the directory of the webapp.

## Features

## Functionality

## API

## Frontend
The Layout frontend is divided into two sections, the main folder which contains Layout.js and Layout.css which handles the integration and visual of the navbar, and the Sidebar folder, which contains Sidebar.js and Sidebar.css, the files that provided the integration and visuals of the menubar on the left of the webapp.

### Layout.js and Layout.css
Layout.js contains the Layout function, which houses much of the integration for the overall layout of the top navbar, as well as the visuals of the navbar itself, which can be found in the return of this function. The Navbar, Row & Col, Conatiner, Form, and InputGroup from react-bootstrap are used here. The Layout.css file contains the CSS styling for the Layout.js file.

### Sidebar.js and Sidebar.css
Sidebar.js contains the Sidebar function, which houses the integration and visual elements of the menubar shown on the side of the page. The visual elements can be seen in the return of this function, and primarily includes a Navbar from react-bootstrap. The Sidebar.css file contains the CSS styling for the Sidebar.js file.