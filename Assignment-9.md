 **Class-id:6**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-9

## Question:

Using Node.js Express Framework, complete the following tasks.

1.	Create a Private REST service that is Mashup of at least two public REST services.

2.	Use this private web service in your web/mobile/hybrid application

3.	Try to use a different web service and create some good use case

4.	Application should have good UI/UX. 



# Rest Services Mashup Application

## Description

The Rest Mashup Application consists of the following pages:

1. Home Page

2. TestRest js page

3. Server js page

4. Client js page

5. privrst js page

6. Result page

7. Finresult page


###Home Page

The Home page consists of a text field and three buttons they are:

1. Search field

2. Click button

3. Another search button

4. Classify button

The search field takes in the input that we need to enter to get the knowledge graph output analysis. So in this field, we write the text that we need to get google knowledge graph analysis for. There are three buttons, where the click button when triggered, redirects you to the knowledge graph analysis JSON data and we parse the data here so that the data is presented in an user-friendly format. When we click on another search button it boots up the page so that another search entry is accepted and when classify button is triggered it `redirects to another API service i.e. dandelion API, a semantic text analysis service where the output thrown by knowledge graph API is taken as input and this text is analyzed, finally yielding the output which is estimating what topic the text is referring to.  

###TestRest js page

In the TestRest.js page, there is code implementation for both public REST services firstly there are three functions for each button i.e. what should happen when each button is triggered. So in the testrest page first there is an implementation for google knowledge graph API and how to get the extracted analysis data in a readable output then there is an implementation for Dandelion API to do semantic text analysis to place in what department the text is more likely to be in.

###Server js page

In the Server.js page, we create Server which is similar to Apache HTTP Server and make the server run, so that we can launch our application in this server. So, the server created will have HTTP Request and Returns and Request is made by a client through browser or console and then return the response accordingly.

###Client js page

In the Client.js page, we handle the responses in contrast with the server where it handles requests. So, the requests are passed to server and response is found in form of a url, where url pattern for home page is mentioned so that the response can be viewed by the user.

### privrst js page

Thihs is privrst page,


###Result page



###Finresult page
 
## Screenshots

### Web Application

This is the home page!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot1.PNG)

This is how the field opens up so we can enter our values here!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot2.PNG)

This is after the values are entered into the fields!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot3.PNG)

When we click on get analysis button, user gets redirected to the analysis page!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot4.PNG)

When the user clicks on click me button then basing on input values, the unrequired expenses percentage share json data is read and text field is updated with the value and its shown graphically here in this page!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot5.PNG)

We enabled the cross origin resource sharing (cors) extension for the implementation of this mashup application as it
involves sharing of resources among different platforms!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot9.PNG)

### Junit Tesing

This is the Junit test case file for the savings rest service!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot6.PNG)

This is the Junit test case file for the unrequired percentage share rest service!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot7.PNG)

This is the Junit test case file for the required percentage share rest service!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot8.PNG)

### Json Data Output

This is the json data output for savings rest service!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot12.png)

This is the json data output for unrequired expenses percentage share rest service!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot10.png)

This is the json data output for required expenses percentage share rest service!!

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB8/documentation/screenshot11.png)


