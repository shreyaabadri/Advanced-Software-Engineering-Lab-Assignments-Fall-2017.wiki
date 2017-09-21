# ADVANCED SOFTWARE ENGINEERING 

**Name     : SHREYAA SRIDHAR**

**Class ID : 37**

### Question 1: Login and Registration 

The application must have a sign up and login page. Successful login must take the user to the application interaction page.

### Question 2: OAuth Login

Design a login through any of the OAuth 2.0 service provide d by the Social Network Service Provider like Facebook,Gmail, Twitter etc.

### Question 3: API for Android Application

Create an Android Application that uses any API of choice from the following page.

### Answer : 

In this assignment, I have used **Facebook API** and **Clarifai API** . 

For Oauth 2.0 , I have used Facebook Sign in for the user to be able to login and access the Main page . Apart from Facebook login , I have also used normal login and register operations. 

The **Clarifai API** for image recognition to establish the content related to the image.

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/clarifai%20concept.png">

**LOGIN PAGE**

In the Login page , I have created 2 buttons : 

* Login - if successful takes you to the Main Page. 

* Facebook Login - Also takes you to Main Page if the Facebook credentials entered are valid.

Also , if you click on 'Create here to join' then it directs you to register page .I have provided few validations for the Email and password fields .

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/login.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/login%20validation.png">

 <img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/login%20validation%202.png">


**REGISTER PAGE**

In Register Page, I have taken Name , Email and Password as values. Here there is one button, 'Create Account' which creates an account and if successful redirects you to Login Page. 

Also , If you click on 'Already a member ? Login' you will be directed to the Login Page . In addition to this , I have added few validations for the input fields.

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/register.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/register%20validation.png">



**MAIN PAGE**


In the Main Page , I have given one button which helps you to upload image , this is then used to retrieve what is the image and then its details or content in Wikipedia page. 


<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/application.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/clarifai%202.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/clarifai.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_4/Documentation/content.png">



 