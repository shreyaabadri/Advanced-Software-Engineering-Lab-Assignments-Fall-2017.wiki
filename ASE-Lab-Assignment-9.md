# ADVANCED SOFTWARE ENGINEERING 

### Name : Shreyaa Sridhar

### Class ID : 37

### Question : 

**1. Create REST services for CRUD operation in MongoDB for any one of the below mentioned usecases:**

**i)Use YELP node js API to fetch the review/restaurant/business data from YELP. Yelp API for Node.js (https://github.com/olalonde/node-yelp)**

**ii)Use Four Square Api for getting the venues of particular location.**

**2.Use this REST services and create Web Application which should have following features:**

**i)Page display the details according to selected use case**

**ii)Provide options for update or delete data**

### Answer :


[Link for Source Code ](https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/tree/master/Lab_assignment_9/Source)


I have used **Google Places API** to obtain the details of clothing stores in Overland Park. After obtaining details I have displayed upon initialization. Apart from this I have provided Update and Delete options to update the database or delete a record from the database.

First I created a Database using mLab and then connected it to my code . 

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/connection.png">

After connection the data from the API was fed into database. 

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/output.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/mlab2.png">

Later on launching the web application , upon initialization it displays the database with Store Name, Rating and Address on the page . 

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/index.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/update%20and%20delete%20.png">


**UPDATE** 

Using this web application you can update a record in the database.

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/update.png">

After updating it gets updated in database and in the web application.

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/after%20update%20mlab.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/after%20update.png">



**DELETE**

Using this web application you can delete a record from the database.

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/delete.png">


After deleting it gets removed from the database and also in the web application.

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/after%20delete%20mlab.png">

<img src="https://github.com/shreyaabadri/CS5551_shreyaasridhar_labassignments/blob/master/Lab_assignment_9/Documentation/after%20delete.png">


