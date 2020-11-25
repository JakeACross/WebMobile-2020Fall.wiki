All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Mobile/Mobile_Lesson5/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Mobile_ICP5 : SQLite and Firebase


* Download sample codes

### SQLite

1. Understand how the control flows from source code to UI

2. Create a delete button to **activity_employee.xml** and **activity_employer.xml** then update button to activity_employee.xml

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/button.png" width="800" heigh="800">

3. Create delete function and update function

* delete: get name as input and if the name matches the data on the database, delete it

* update: get name as input and if the name matches the data on the database, update the other information (e.g. date)

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/func.png" width="800" heigh="800">

4. Add onClickListener for the function

5. Run the codes on Vysor and improve

**Codes**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/code1.png" width="800" heigh="800">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/code2.png" width="800" heigh="800">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/code3.png" width="800" heigh="800">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/code4.png" width="800" heigh="800">

**Output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/out1.png" width="200" heigh="200">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/out2.png" width="200" heigh="200">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/SQLite/out3.png" width="200" heigh="200">

### Firebase

1. Understand how the control flows from source code to UI

2. By following the instruction, create a project on Firebase and add email authentication and Realtime database

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/pro.png" width="800" heigh="800">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/email.png" width="800" heigh="800">

3. Download and paste the google-services.json file to the project’s app folder

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/json.png" width="800" heigh="800">

4. Edit update function on HomeActivity.java file. Make **User user** to global variable in order to increase accessibility from each function. Now the function can work for front-end by updating Textview

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/up.png" width="800" heigh="800">

5. Create a delete and logout button to **activity_home.xml**

6. Create delete function and logout function. Also add onClickListener for the function

* **delete**: it deletes user's record (name and phone number)

* **log out**: it gets back to the login page

7. Run the codes on Vysor and improve

**Codes**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/code1.png" width="800" heigh="800">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/code2.png" width="800" heigh="800">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/code3.png" width="800" heigh="800">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/code4.png" width="800" heigh="800">

**Output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/out1.png" width="200" heigh="200">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/real1.png" width="650" heigh="650">


<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/out2.png" width="200" heigh="200">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/real2.png" width="650" heigh="650">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson5/Documentation/Firebase/real3.png" width="650" heigh="650">


### Reference

Sai Krishna Chilukuri (teammate worked with): scznc@mail.umkc.edu
