 **Class-id:6**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-8

## Question:

1. Implement a web server proxy (related to your own project) to integrate data from at least
two Rest services.

2. Write at least two suitable Junit Test cases for the classes created.


# Rest Mashup Application

## Description

The Rest Mashup Application consists of the following pages:

1. Home Page

2. Analysis Page

3. Savings(Rest Service 1)

4. Unrequired Expenses percentage share(Rest Service 2)

5. Required Expenses percentage share(Rest Service 3)

6. CalculateTest1(JunitTEST for Rest Service 1)

7. CalculateTest2(JunitTEST for Rest Service 2)

8. CalculateTest3(JunitTEST for Rest Service 3)

###Home Page

The Home page consists of three text fields they are:

1. Income field

2. Bills field

3. Miscellaneous expenses field

In the income field, you add in your income and correspondingly the bills and miscellaneous expenses fields too. Bills comprise of your compulsory needs that you have to pay and miscellaneous consists of your extra other expenditures.
After entering the details, you click on Get Analysis button to get the result. So after you click on the button user gets redirected to another page i.e. Analysis page.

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


