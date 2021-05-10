## Users
### Description
Schema for users of the website, who are members of the company.  
### Fields
firstname: String, first name of employee.  
lastname: String, last name of employee.  
companyId: Number, id of employee's company.  
password: String, employee's account password.   
positionTitle: String, name of employee's position.  
companyName: String, name of employee's company.  
isManager: Boolean, indicates if employee is a manager and therefore an admin.  
employeeId: Number, id of employee.  
email: String, email of employee.  
startDate: Date, date the employee started working at the company.  
legoCharacterUrl: String, url of lego profile picture.  

## Write
### Description
Schema for posts made by users to recognize their fellow employees.  
### Fields
writerID: Number, id of employee writing post.  
writerName: String, full name of employee writing post.  
recognizeeID: Number, id of employee being recognized.  
recognizeeName: String, full name of employee being recognized.  
content: String, main text of the post.  
coreValue: Array, core values being recognized.  
createdAt: Date, time post was made.  
reported: Boolean, indicates if the post is currently reported.  
reportReason: Array, all the descriptions stating why the post was reported.  
like: Array, emails of all the users who have liked the post.  
likeCount: Number, number of likes the post has.  
celebrate: Array, emails of all the users who have celebrated the post.  
celebrateCount: Number, number of celebrates the post has.  
support: Array, emails of all the users who have supported the post.  
supportCount: Number, number of supports the post has.  
love: Array, emails of all the users who have loved the post.  
loveCount: Number, number of loves the post has.  
insightful: Array, emails of all the users who have insightfuled the post.  
insightfulCount: Number, number of insightfuls the post has.  
curious: Array, emails of all the users who have curioused the post.  
curiousCount: Number number of curiouses the post has.  

## CoreValues
### Description
Schema for core values of a company.  
### Fields
companyID: Number, id of company.  
companyName: String, name of company.  
coreValue: Array, all the core values of company.  