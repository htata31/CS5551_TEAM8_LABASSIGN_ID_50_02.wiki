## Submitted by

**Member 1: Saran Akkiraju**

**Class ID: 2**

**Member 2: Harish Tata**

**Class ID: 50**

**Team 8-1**

# Objectives:

Create the Web application usingangular JS and bootstrap framework having:

1. Login and Register Pages
     a)OAuth Login & Registration
     b)HTML5 Local storage
2. Mashup Home page with web services
3. About and Contact Pages
4. 3 Iteration Plan in Zenhub
5. Draw the class diagram for school library system

## Technologies used:
1. Html5
2. CSS3
3. JavaScript
4. AngularJS
5. BootStrap
6. Jquery

## APIs Used:
1. Google Knowledge Graph Search API
2. Number API

## Tools Used:
1. Creately
2. WebStorm
3. JSLint
4. Zenhub

## 1. Login and Register Page:
![Login Page](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/loginsnap.PNG)

![Login_Front_End](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Logincode.PNG)

The code above has all the front end logic for the LoginPage, a text field for username and password, buttons for signin
and signup and a link for forgot password.

![Login_Back_End](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/LoginBackend.PNG)

The code above has back end logic for login, where in we are taking username and password from user and fetching the same from **Local Storage** and after evaluating the credentials, upon successful login user is prompted to home page or else an alert is popped up.

![Sign_UpSnap](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/SignupSnap.PNG)

![Sign_Up_Front_End](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/SignUpCode.PNG)

The code above is responsible for front end logic of Signup Form, where in we have text fields for Username, Email Id, 
password, Re-confirmation of password, Security question for new password, Policies to be agreed by user,and a button for signup.

![Sign_up_Back_end](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/SignUpBackendCode.PNG)

The code above has back end logic for Sign up form, we are fetching the details entered by user and storing them in **Local Storage**. After some validations a user can will be signed up successfully.

 ### **OAuth 2.0**
![Oauth_key](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Oauth_key.PNG)

API Key is Stored here.

![Oauth](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Oauth_code1.PNG)
The code above has logic OAuth 2.0 service to work.It has angularJS Module LoginAPP, loginAppcontroller and a function,it takes client id, cookie policy without which google will not let you sign in.Once the login happens successfully
details like username from the Google Account is fetched and updated to Home page to show welcome page.We set approval prompt to false so we don't escape security concerns which will stop us from signing in.  

## 2. Mashup Home page with web services

![Homepage](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/HomePagewithLogout.PNG)

![Logout](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/HomePagewithLogoutCode.PNG)

The Code Above has logic for Logout div element and upon pressing Logout it is redirecting to Login page, we are also reading the Username sent from the login page, so it can be displayed here.

**Google Knowledge Graph Search API**
![GoogleAPI](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Google%20Knowledge%20Graph%20Search%20API.PNG)

![GoogleAPI Front End](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Google%20Knowledge%20Graph%20Search%20APIFront_end.PNG)

The code above has logic for displaying results of Google Knowledge Graph Search API, it displays description about the text searched, image of the item and WIKI link.We have Search bar for entering the search item.Result is fetched after we press the Show Results button.

![ApI Back end](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Google%20Knowledge%20Graph%20Search%20APIBack_end.PNG)

The code above has controller logic and function call to API with Key, which then fetches all the relevant details like
description, heading, WIKI Link, Image of the item

**NumberAPI**
![Number](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/NumberAPIsnap.PNG)

![Number Front](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/NumberAPIsnapFront.PNG)
The code above has div element of how to show the results of API, we have two text fields where user enters 
the number and the type that he is interested in.

![back end](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/NumberAPIsnapBack.PNG)
This code has a function which results the fun fact of the number and its type.

## 3. About and Contact Pages
![About Us](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/AboutUSSnap.PNG)

![Code](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/AboutUscode.PNG)

The code above has list of things that we are doing in this lab assignment like mashup page, OAuth 2.0 Authentication,
local storage

![Contact](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/ContactUS.PNG)

![Contact Page](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/ContactUScode.PNG)
The code above has details like name, email ID an Class ID.

## 4. 3 Iteration Plan in Zenhub

![Plan](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Milestones.PNG)
 
## 5. Class diagram for school library system
![Class Diagram](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/School%20Library%20System.jpg)

# **Work Collaboration** :

1) **Created source and destination folders under "CS5551_TEAM8_LABASSIGN_ID_50_02" repository**

2) **Added ICP partner as collaborator and made this as a shared repository. Contribution and commits by each person are shown in the contribution chart**

3) **Created 3 milestones and 8 issues in Zen Hub**

### **Burn-down chart for each increment**

**Increment 1**
![Increment1](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Increment1.PNG)

**Increment 2**
![Increment2](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Increment2.PNG)

**Increment 3**
![Increment3](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Increment3.PNG)

### Issues closed in three increments
![issues](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Issues.PNG)

4) **Contribution chart for lab assignment 1**
![Contribution](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab1/Documentation/Contributions.PNG)

contribution by

**Saran** : AboutUs page, Login Page, Number API implementation, Class Diagram

**Harish** : Contact Page, Outh2 implementation, Google Knowledge Graph Search API implementation, Html5 local storage

****YOUTUBE LINK****
https://youtu.be/21EQE0dnkn8

## References:
https://www.w3schools.com/
https://developers.google.com/api-client-library/javascript/features/authentication
https://developers.google.com/knowledge-graph/
http://numbersapi.com/#42