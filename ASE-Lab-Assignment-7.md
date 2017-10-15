# ADVANCED SOFTWARE ENGINEERING

**Name     : Shreyaa Sridhar**

**Class ID : 37**

## Question :

**Extend your application created in Lab tutorial 6 with the following:**

**1. Use at least one cordova plugin related to your project** 

**2. Use Yslow to analyse the performance of all your htmls**

**3. Deploy your application to your android device**

## Answer :

[Source Code](https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/tree/master/Lab_assignment_7/Source/lab7)


This Assignment 7 is an extension for my assignment 6 , where I have used two API's - **Google Text to Speech API** and **UClassify API** to take a Search keyword and provide with speech result and Sentiment analysis which predicts the score and type whether positive or negative for the keyword.

In this Assignment , I have used Social plugins - **Facebook and Google API's** to authenticate the user during login. After this, I have tested the performance of my pages using **Yslow** .


**LAUNCH PAGE**

This is a basic page which has side menu that is connected to Login and register page . 

**Website view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/launch.png">


**Android view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/android%20launch.png" height="500" width="350">


**SIDE MENU**
 
In sidemenu ,I have provided link to Login and Register page.

**Website view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/menu.png">


**Android view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/android%20menu.png" height="500" width="350"> 


**LOGIN PAGE**

In the Login page , I have added Oauth login for Facebook and Google .

To initialize the cordova plugin ,I used the following command : 

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/cordova%20command.PNG">


**Website view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/login.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/login%202.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/login%20facebook.png">


**Android view**

In android I have shown Google Oauth implementation.

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/android%20login.png" height="500" width="350">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/android%20google%20sign%20in.png" height="500" width="350">


**REGISTER PAGE**


IN register page , I have done basic register operations and Cancel button which takes you to the Launch Page.

**Website view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/register%202.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/register.png">


**Android view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/android%20register.png" height="500" width="350">


**MASHUP PAGE**

The Mashup page does text to speech conversion and Sentiment Analysis. Apart from this there is a logout button to take you on successful logout to the Launch Page.

**Website view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/mashup.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/mashup%203.png">

**Android view**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/android%20mashup.png" height="500" width="350">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/android%20mashup%203.png" height="500" width="350">


### YSLOW PERFORMANCE TESTING

Here, I have done performance testing for all the Html pages .

**LAUNCH PAGE(Search.html)**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/search%20grade.png">

**MENU PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/menu%20grade.png">

**LOGIN PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/login%20grade.png">

**REGISTER PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/registration%20grade.png">

**MASHUP PAGE** 

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_7/Documentation/mashup%20grade.png">