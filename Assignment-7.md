 **Class-id:6**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-7

## Question:
Extend your application created in Lab tutorial 5 with the following:

1. Use at least one Cordova plugin related to your project

2. Use Yslow to analyse the performance of all your HTML pages.

3. Deploy your application to your android device



# Cordova plugin and Mashup Application

## Description

I have created an application using my previous ionic mashup Application (Mashup of Google Knowledge Graph API and text to speech API). In this application, I used Cordova geolocation API to track down the coordinates of your current location and display them accordingly.

The flow of the application is as follows. Firstly, the pages used in the application are as follows:

1. Index page
2. Mashup page
3. Location page
4. Login page
5. Register page

Index page:

In index page, the login page shows up first and if the user is already an existing user, then the user can log into the application and get redirected to mashup and location page. If not, then the user can register and log into the application using the correct credentials and if the credentials are correct then authentication is done and gets redirected to location page.

Mashup page:

In mashup page, the mashup page is the combination of google knowledge graph API and google text to speech API. What happens is that, we enter a query into the search bar and then using google knowledge graph search API, description about the query is returned and that description is read using google text to speech API. This is how the Mashup page works.

Location page:

In Location page, we used Cordova geolocation plugin, which returns the coordinates of your current location in latitude and longitude. From location page, the user can be redirected to mashup page and if the user wishes they can log out. This is about Location page.

Login page:

In the login page, we have mainly two fields they are Username and Password and on adding the correct credentials, the user can log into the application and get redirected to the mashup and location page to get coordinates about the current location and description about the current location.

Register page:

In register page, we have mainly three fields, they are Username, Email, and Password and basing on your details validations are cross checked and if everything is okay then these credentials are saved and the user can log in using these credentials.

Flow of the Application:

The flow of the application is as follows, firstly a new user or an existing user logs into the application accordingly and then after he logs into the application, the user gets redirected to location page, where current location coordinates are obtained and hence then by using mashup page we can know what's around these coordinates as google knowledge graph gives detailed description and text to speech API reads out the description. This is the general flow of my application.


## Screenshots

### Web Application

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/login.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/login_fail.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/register.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/homepage_1.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/homepage_2.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/homepage_3.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/whatshere_1.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/whatshere_2.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/mashup.PNG?raw=true)

### Android

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/mobile_login.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/mobile_register.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/mobile_homepage.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/mobile_homepage1.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/mobile_homepage2.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/mobile_whatshere.PNG?raw=true)


### YSlow

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow1.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow2.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow3.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow4.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow5.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow6.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow7.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow8.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow9.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow10.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow11.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow12.PNG?raw=true)
![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/LAB7/documentation/yslow13.PNG?raw=true)

