## Description

## Features
The PostModal component has many features, which are described below, and explained further in Functionality:
* The ability to select any user to recognize in your company
* The ability to view the profile picture, name, title, and company of the selected user
* The ability to write and post a recognition for the selected user
* The ability to choose company core values to associate with that recognition

## Functionality
The PostModal component was designed with an emphasis on clarity and user comprehension. The post modal can be brought up by pressing the "Write a Post" button in the top right of the screen at any time. From here, a user can select any employee in the company by clicking the dropdown on the left of the modal labeled "Choose a Peer" and selecting the desired employee to recognize. As well, this dropdown allows the users to search the name of the employee they wish to recognize to speed up recognitions. Following this selection, the user will see the profile picture, as well as the name, title, and company of the employee selected. If this is the desired employee, the user can then use the large text box under "Make Your Post" to type out their recognition. Following this, company core values can be selected by clicking the box labeled "Choose core values" under the post text box, and either typing out and pressing enter, or clicking the desired core value to be attached to the post. Users can select multiple core values with this method, and can remove core values picked by tapping the small 'x' next to the core value that the user wishes to remove. If desired, zero core values can be selected. After an employee, possible core values, and a post body is written, a user can simply tap the "Recognize!" button in the top right of the modal to post their recognition.

## API

## Frontend
The frontend for the PostModal component is divided into two main sections, the PostModal.jsx, and the PostModal.css. The PostModal.jsx contains all the frontend and integration of the PostModal itself, while the PostModal.css simply contains the CSS styling used in PostModal. In PostModal.jsx we have several contants, CustomToggle and CustomMenu are used for the various dropdowns used in PostModal, while the PostModal constant contains the meat of PostModal. This constant contains the various functions used in the posting process, as well the format of the PostModal itself, including the various elements of the modal visually, which can be found in the return section of this constant.