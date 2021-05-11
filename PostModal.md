## Description
The post modal allows the user to create a new recognition post. This pop up modal provides a quick and easy way to choose a peer to recognize, write their recognition, and choose the core values that the person they are recognizing exemplifies.

## Features
The PostModal component has many features, which are described below, and explained further in Functionality:
* The ability to select any user to recognize in your company
* The ability to view the profile picture, name, title, and company of the selected user
* The ability to write and post a recognition for the selected user
* The ability to choose company core values to associate with that recognition

## Functionality
The PostModal component was designed with an emphasis on clarity and user comprehension. The post modal can be brought up by pressing the "Write a Post" button in the top right of the screen at any time. From here, a user can select any employee in the company by clicking the dropdown on the left of the modal labeled "Choose a Peer" and selecting the desired employee to recognize. As well, this dropdown allows the users to search the name of the employee they wish to recognize to speed up recognitions. Following this selection, the user will see the profile picture, as well as the name, title, and company of the employee selected. If this is the desired employee, the user can then use the large text box under "Make Your Post" to type out their recognition. Following this, company core values can be selected by clicking the box labeled "Choose core values" under the post text box, and either typing out and pressing enter, or clicking the desired core value to be attached to the post. Users can select multiple core values with this method, and can remove core values picked by tapping the small 'x' next to the core value that the user wishes to remove. If desired, zero core values can be selected. After an employee, possible core values, and a post body is written, a user can simply tap the "Recognize!" button in the top right of the modal to post their recognition.

## API
### write/getInfo/getCoreValue
HTTP Method: POST  
Description: Receive the provided company's core values.  
Details: Returns the core values of the provided company.  
### write/getInfo/getCurrentUser
HTTP Method: POST  
Description: Receive the provided user's first name, last name, position title, company name, if they are a manager, and employee id.  
Details: Returns the firstName, lastName, positionTitle, companyName, isManager, and employedId fields of the provided email's User model.  
### write/getInfo/getPeerList
HTTP Method: GET  
Description: Display all the employees in the company's first name, last name, position title, company name, employee id, and the lego profile picture url.  
Details: Returns the firstName, lastName, positionTitle, companyName, employeeId, and legoCharacterUrl of all the employees in the company.
### write/writeRecognition
HTTP Method: POST  
Description: Write a post recognizing another user by providing the writer id, writer name, recognizee id, recognizee name, content of the post, core values being recognized, and the time the post is created.  
Details: Adds a new post to the database using the Write model by using the provided writerId, writerName, recognizeeId, recognizeeName, content, coreValues, and createdAt fields.  

## Frontend
The frontend for the PostModal component is divided into two main sections, the PostModal.jsx, and the PostModal.css. The PostModal.jsx contains all the frontend and integration of the PostModal itself, while the PostModal.css simply contains the CSS styling used in PostModal. In PostModal.jsx we have several contants, CustomToggle and CustomMenu are used for the various dropdowns used in PostModal, while the PostModal constant contains the meat of PostModal. This constant contains the various functions used in the posting process, as well the format of the PostModal itself, including the various elements of the modal visually, which can be found in the return section of this constant.