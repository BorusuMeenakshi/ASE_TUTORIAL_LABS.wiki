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

6. Result html


###Home Page

The Home page consists of a text field and three buttons they are:

1. Search field

2. Click button

3. Another search button

4. Classify button

The search field takes in the input that we need to enter to get the knowledge graph output analysis. So in this field, we write the text that we need to get google knowledge graph analysis for. There are three buttons, where the click button when triggered, redirects you to the knowledge graph  

###Analysis Page

In the analysis page, there is a text field and progress bar. The text field displays the obtained and analyzed output. The progress bar shows us the graphical output. The output that we show through this mashup service is that how much percentage of users expenses are towards unrequired expenses zone. So, by knowing these values user can estimate how much shares of his/her income is actually being wasted so can accordingly save his/her share.
The progress bar shows the user how much percentage share of unrequired expenses is the user spending.
This is the synopsis for analysis page.

###Savings Rest Service

In Savings Rest Service, we calculate what the user is managing to save after subtracting all the expenses spent from the income received. So this service gives the output in form of JSON data which displays income, expenditure and savings.
So we use this data in our implementation of mashup.

###Unrequired expenses percentage share Rest Service

In Unrequired expenses percentage Rest Service, we calculate the unrequired expenses share by utilizing all the income, expenditure(both required and unrequired)e. So, basing on these values we calculate the percentage of unrequired expenses and intimate about this to the user so that he/she gets awareness about their own budget statistics.

###Required expenses percentage share Rest Service

In Required expenses percentage Rest Service, we calculate the required expenses share by utilizing all the income, expenditure(both required and unrequired). So, basing on these values we calculate the percentage of required expenses and intimate about this to the user so that he/she gets awareness about their own budget statistics.

###Junit Testing

In Junit Testing, we write test cases so as to know if our code is working for real or not. So we write code for our main functions and then compare both expected and obtained output. If they are equal then test case output is a success but if not they are not equal hence resulting in a failure. As there are three rest services, I wrote three test case java files and on comparing got success for all the test cases.
 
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


