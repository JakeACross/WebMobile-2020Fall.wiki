All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Web/Web_Lesson7/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Web_ICP7 : Book Management System

### Installation

1. Go to [MongoDB Installation page (MacOS)](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)

2. Set up Homebrew which is an essential package to install MongoDB to MacOS device

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/b.png">

* Open terminal

* Run **/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"**

* Then type **brew tap mongodb/brew**

* Type **brew install mongodb-community@4.4**. The device start installing MongoDB 4.4

3. Type **brew services _start_ mongodb-community@4.4** in order to start MongoDB (change _start_ to _stop_ when you want to stop it)

4. Create free MongoDB Atlas Cluster

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/clu.png">

5. Download MongoDB Compass from [here](https://www.mongodb.com/try/download/compass) and connect it to the cluster

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/compass.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/connect.png">

### Coding

1. Download source codes

2. Add some codes to book.js. Use findByIdAndUpdate to update and findByIdAndRemove to delete the book information

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/book.png">

3. Add codes to book-edit.component.html file. Most of the codes are almost same as book-create.component.html. Just add ngModel shows the data as placeholder which user input. The input is changed to new user input below the input node

4. Add codes to book-edit.component.ts file. Declare global value bookForm and object book. Create two functions which are ngOnInit and onFormSubmit

* ngOnInit(): Assign the value (book info) to the object members and get book information

* onFormSubmit(form: NgForm): Just update book information

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/func.png">

5. Change UI and add comments

6. For Node.js v12, type **npm install node-sass** before running **npm install command**. 

7. Run **npm run start** Go to [http://localhost:3000/](http://localhost:3000/)

**Edited codes**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/3.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/4.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/5.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/6.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/7.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/8.png">

**Output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/out1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/out2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/out3.png">

### Reference

Sai Krishna Chilukuri (teammate worked with): scznc@mail.umkc.edu

https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/

https://www.youtube.com/watch?v=rPqRyYJmx2g

https://www.geeksforgeeks.org/mongoose-findbyidandupdate-function/

https://www.geeksforgeeks.org/mongoose-findbyidandremove-function/

https://material.angular.io/components/button/overview