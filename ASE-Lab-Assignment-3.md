# ADVANCED SOFTWARE ENGINEERING

**Name : Shreyaa Sridhar**

**Class ID : 37**

## **Question 1 : OAuth Login & Registration**

Create Login to your application using Social login by using any of the OAuth 2.0 Service from Social Networking Service Providers like (Facebook, Google, LinkedIn,Yahoo, Twitter, Instagram, etc.)

**Answer :**

In this Assignment , I have created a **Login page** which performs the usual login and register operations and as well as the Facebook Login. I created a Facebook API key and using Oauth 2 authorization I created a Facebook Login. 

**LOGIN PAGE**

I created a Login Page which can be accessed through the 'index.html'. In this page , I created a login form where there are 3 buttons : 

* Login - if successful takes you to the Mashup page , otherwise throws error prompts
* Reset - this resets the email and password values in login form
* Sign in with Facebook - takes you to the Facebook Login page

**WIREFRAME FOR LOGIN PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/wf_login.png" >

**WEB APPLICATION FOR LOGIN PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/login%20page.png">

**VALIDATIONS DONE ON LOGIN PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/login%20validation.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/password%20mismatch.png">


**REGISTER**

In this register form , I have provided the usual user registration and the values are stored .In this page there are 2 buttons : 

* Register - if successful takes you to the Login form.
* Cancel - returns back to the login form.

**WIREFRAME FOR REGISTER**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/wf_register.png">

**WEB APPLICATION FOR REGISTER**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/register%20details.png">


**FACEBOOK LOGIN**

This page connects you to the Mashup page with Facebook credentials if successful login . Otherwise throws error prompts. 

**WIREFRAME FOR FACEBOOK LOGIN**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/wf_fb_login.png">

**WEB APPLICATION FOR FACEBOOK LOGIN**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/fb%20login.png">


## **Question 2 : Client Side Mash Up**

Create a Mashup application using the following Two Web Services 

1.Youtube Data API

2.Google Translate API or the Yandex Translate API 

The application should take a search keyword as input data and display top trending video for the keyword using Youtube Data API and convert the keyword text to any of the languages(Hindi/Spanish/Arabic) using the Google Translate API/Yandex Translate API.

**Answer :**

After Login Page creation , I created a Mashup Page which provides videos and translates the Search Keyword entered. 
In this page , I created 3 buttons : 

* Search - which takes the input value and does search operation to provide Youtube videos. 
* Translate - which takes the input value and performs translation operation on it to provide output in Arabic, Hindi or Spanish. 
* Sign Out - this button appears when clicked on the image(top-right corner ) . This is used to return back to the Login page . 

I created a Youtube API key and Yandex Translate API key to enable both the Search and translate button . Apart from this , I added the **Facebook User Image** to the Mashup Page which is located on the top-right corner. 

**WIREFRAME FOR MASHUP PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/wf_mashup.png">

**WEB APPLICATION FOR MASHUP PAGE**

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/mashup%20page.png">

This is the output for search and translate options used in this assignment. 

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/search%20output.png">

**Sign Out** button in the MashUp page which is used to return back to Login page .

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_3/Documentation/Sign%20out.png">