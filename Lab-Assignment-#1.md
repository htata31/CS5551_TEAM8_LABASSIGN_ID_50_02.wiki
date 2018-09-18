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
4. Quality Check with JSLint
5. 3 Iteration Plan in Zenhub
6. Draw the class diagram for school library system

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

## 6. Class diagram for school library system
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


### Issues closed in three increments

4) **Contribution chart for lab assignment 1**

contribution by

**Saran** : AboutUs page, Login Page, Number API implementation, Class Diagram

**Harish** : Contact Page, Outh2 implementation, Google Knowledge Graph Search API implementation, Html5 local storage

## References:
https://www.w3schools.com/
https://developers.google.com/api-client-library/javascript/features/authentication
https://developers.google.com/knowledge-graph/
http://numbersapi.com/#42