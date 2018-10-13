**Team member 1**

**Name : Saran Akkiraju**

**Class Id : 2**

**Team member 2**

**Name : Harish Tata**

**Class Id : 50**

# Objectives 

1. **Create android application following the below guidelines strictly**:
* Login and Registration Activities.Use any of the cloud services like Firebase
* Home Activity:Use any Machine Learning API 
* Features:Use any of the smart phone hardware features like Sensors/Camera/Media/Connectivity/Maps etc.

2.** Create an ionic application having**:
* A Main page: The Page should be Mashup of at least Two Web Services.
* Testing: Write at least 3-unit test cases related to your application
* Plugin Use at least one Cordova plugin related to your project 

** Android application**
## Manifest file
![Manifest](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Manifest.PNG)

Manifest file consists of three Activities.Main Activity, Login Activity and Home Activity, a permission for the internet.So that app would talk to firebase database.We also need to add firebase Plugin to the Project bundle and
dependencies.

## Login and Registration using Firebase

## Registration
![Register](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Screenshot_2018-10-12-13-22-11-935_com.example.praneeth.firebaseauthapp.png)

![Reg1](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Register1.PNG)

![Reg2](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Register2.PNG)

![Reg3](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Register3.PNG)

The code above has registerUser() function takes inputs like First name, Last name, email and password. It first checks if
each of them is not empty, if they are empty we see a prompt asking the user to fill them.If all of them are entered abiding by firebase rules and a button press to Register, we see a function call to firebase function createUserWithEmailAndPassword on successful registration User will be navigated to home page or else a message popups saying could not register.   

## Login
![Login](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Screenshot_2018-10-12-13-22-16-052_com.example.praneeth.firebaseauthapp.png)

![Log1](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Login1.PNG)

![Log2](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Login2.PNG)

The code above has registerLogin() function takes inputs like email and password. It first checks if
each of them is not empty, if they are empty we see a prompt asking the user to fill them.If all of them are entered abiding by firebase rules and a button press to Login, we see a function call to firebase function signInWithEmailAndPassword on successful Logging User will be navigated to home page or else a message popups saying could not login.  

## Firebase Storage

![Firebase](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/FirebaseStorage.PNG)

## 2.Home Activity with Mic Feature
![Home](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Screenshot_2018-10-12-13-22-45-507_com.example.praneeth.firebaseauthapp.png)

![Home2](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Screenshot_2018-10-12-13-22-49-085_com.google.android.googlequicksearchbox.png)

![Home3](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Screenshot_2018-10-12-13-22-55-563_com.example.praneeth.firebaseauthapp.png)

![Home4](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Screenshot_2018-10-12-13-23-02-837_com.example.praneeth.firebaseauthapp.png)

![HomeCode1](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Home2.PNG)

![HomeCode2](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Home3.PNG)

![HomeCode3](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Android_Documentation/Home4.PNG)

The code above has getSpeechInput(), it creates a new Intent to Recognize speech, add some extra data to Intent like default language, its form.Performs a check on PackageManager if its not null activity to recognize text starts, if response is OK, text is stored into a textview.

It also has function to analyzeText(), which takes Output of getSpeechInput() as input and does sentimental analysis upon it as positive and negative.The input is passed to machine learning API which does sentiment analysis.The data from API is in JSON form.The output from the API is stored into two textviews.

****Ionic MashupPage****
## Login Page and Registration Page

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Login%20Page.jpg)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Register%20Page.jpg)

The User has to register in the register page then only the user can be logged in . For the registration it has some validations that are the password and confirm password should be matched or else you will get an alert cautioning you.
After a successful login you will navigated to Home Page.
Below are the code snippets of login and register page

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Login_html.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Login_Code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Registe_html.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Register_code.png)

## Home Page

This page consists of the details of the Mashup Application i.e. what are the features available in this application.

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Home%20Page.jpg)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Home_html.PNG)

## Mashup Page-Walmart Search, Dishes List and Barcode Scanner

In this Mashup Page you will be seeing a search bar .Where you have to search a food item .This will show you the price details,description,stock availability and it will show the top 7 dishes of the food item which is searched in the searchbar . It consists of a extra feature which is Barcode scanner which scans and shows the data in an alert which is present in barcode. This feature is used with the help of Barcode Scanner cordova plugin .

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Seach%20Page.jpg)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Searched%20Item.jpg)

## BARCODE INFO

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Barcode%20Info.jpg)

Here is the code snippets of following output

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Walmart_Code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Dishes_code.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/BarCode_logic.PNG)

## Unit Test Cases

The unit test cases are tested with the help of karma and jasmine.Here are the following test cases and output.

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/UnitTest.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Karma_config.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Karma_Result.PNG)

**** Work Collaboration:****

## Burn-down chart for each increment

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Lab2_Increment1.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Lab2_Increment2.PNG)

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Lab2_Increment3.PNG)

## Issues closed in three increments

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Issues.PNG)

## Contribution chart

![](https://github.com/htata31/CS5551_TEAM8_LABASSIGN_ID_50_02/blob/master/Lab2/Ionic_Documentation/Contributions.PNG)

Saran : Android Project

Harish : Ionic Mashup Page

## References:
https://developer.walmartlabs.com/io-docs


