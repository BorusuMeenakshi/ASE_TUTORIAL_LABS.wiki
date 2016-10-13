 **Class-id:6**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-7

## Question:
Extend your application created in Lab tutorial 5 with the following:

1. Use at least one cordova plugin related to your project

2. Use Yslow to analyse the performance of all your html pages.

3. Deploy your application to your android device



# Cordova plugin and Mashup Application

## Description

I have created an application using my previous ionic mashup Application (Mashup of Google Knowledge Graph Api and text to speech api). In this application, I used cordova geolocation API to track down the co-ordinates of your current location and display them accordingly.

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

In login page, we have mainly two fields they are Username and Password and on adding the correct credentials, the user can log into the application and get redirected to the mashup and location page to get coordinates about current location and description about current location.

Register page:

In register page, we have mainly three fields, they are Username, Email and Password and basing on your details validations are cross checked and if everything is okay then these credentials are saved and user can log in using these credentials.



