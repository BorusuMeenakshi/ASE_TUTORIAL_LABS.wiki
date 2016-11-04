 **Class-id:6**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-10

## Question:

1. Create REST services for CRUD operation in MongoDB
2. Use this REST services and create Web Application which should have following features: 

* User can sign up or login 
* After signup/login, in next page display all the users and details of user 
* Provide options for update or delete user data 3.Deploy your application on to Amazon instance and share the URL.

# MongoDB CRUD
  This Project integrates REST service and MongoDB. The Application demonstrates how REST services can be used to Create        Read Update and Delete (CRUD operations).

# Frontend & Backend 

The Backend for the project is done using Eclipse IDE, A rest Service is created to perform Delete,Update, read and Write operation into the MongoDB. The Front end is implemented using HTML and JavaScript on WebStorm and run on the localhost browser of the webstorm

# Pages of the Assignment

There are 3 Pages on this assignment.

* Register Page
  
  This page is the main landing page of the webapp, this page contains a registration form and the details entered are validated using a javaScript function. Constraints are defined to the data entered such as the username must start with a capital letter and password must be more than 6 characters and so on. When all the validations conditions are met the CRUD rest service takes action and the details entered are pushed into the mongoDB application. 

* Login Page
  
  This page is used to login the user into the application. The login form contains two field namely username and password. Only the details entered earlier by the user to register can be used to login to the application. The login validation is done by parsing the json data and comparing the entered details with those entered into the form. If the details match then the user is logged in. 

* Home Page

  Home Page displays the details of every user registered into the application. here there are two forms that are used to implement the remaining two database operations namely update and delete. Delete operation is as simple as pasting the ID of the document to be deleted into the input text box and clicking delete. Update operation is almost the same with the exception of the need to enter the remaining details to be updated. 

# Deployment

  Deployment is done by exporting the file in eclipse IDE in .WAR format and uploading the file into AWS- Amazon Web Service platform. This link can be used to access the rest service.

## Screenshots

* This is the main landing page of the application.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture4.PNG)

* It can be seen that the details entered have been uploaded as per the console of browser.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture3.PNG)

* The details can be seen in the Mlab interface.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture5.1.PNG)

* Now the details used earlier to register can be used to login.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture.PNG)

* This is the home page for the application.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture9.PNG)

* Here we have deleted a document in the database using delete operation.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture10.PNG)

* This is the screenshot reflecting the changes in Mlab.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture11.1.PNG)

* This is the operation showing Update operation.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/capture11.png)

* The update operation is working.
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/capture12.png)

* This is an another Update operation working
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/capture13.png)

* This is the deployment page in the the AWS Amazon web Service
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB10/documentation/Capture14.PNG)

### Amazon url

http://aselab10.aedcb6btx7.us-west-2.elasticbeanstalk.com/restService/user