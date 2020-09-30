All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Web/Web_Lesson5/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Web_ICP5 : To Do List and Count Down Timer

### Install

1. Install node.js

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/node.png">

2. Open terminal and command '**sudo** npm install -g @angular/cli' to install angular cli

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/install.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/ver.png">

### To Do List

1. Download and open source codes. Install library by 'npm install'

2. Put CDN and link on index.html

3. Create three functions in app.componet.ts

* submitNewItem: Push value to the array. Otherwise, display message

* completeItem: Add class to value (the class contain specific text decoration style in css)

* deleteItem: Iterate through and delete item (=== value) from the array

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/func.png">

4. Add statement and event listener to app.componet.html such as '(click)'

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/event.png">

5. Add comments and edit app.component.css for design 

**HTML**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/html.png">

**CSS**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/css1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/css2.png">

**Typescript**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/ts.png">

**This is output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/ToDo/output.png">

### Count Down Timer

1. Copy the folder used for the previous task

2. Copy the source code in the link which is provided in the class. CSS is exactly same as the sample code

3. Set startTimer for global variable and create two functions

* clacTime: At first, terminate timer then check if the value (date) is consistent. If any, plug 1-1-2020 to the value. Finally call updateTimer function

* updateTimer: update and display innerHTML every one second until the clock time reaches the inputed date. If it does, terminate the timer and change innerHTML to 'DONE'

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/func.png">

4. Add statement and event listener to app.componet.html such as '(change)'

5. Add comments

**HTML**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/html.png">

**CSS**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/css1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/css2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/css3.png">

**Typescript**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/ts1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/ts2.png">

**This is output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/Timer/output.png">











### Reference 

**Provided in the class**

ToDo: https://www.freecodecamp.org/news/learn-how-to-create-your-first-angular-app-in-20-min-146201d9b5a7/

Timer: https://codepen.io/karlo-stekovic/pen/OajKVK

**From web search**

https://www.w3schools.com/howto/howto_js_todolist.asp

https://medium.com/@ndreznotanto/a-realtime-clock-application-with-angular-9-interval-6ab8b6c3e4d2