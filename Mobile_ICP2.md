All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Mobile/Mobile_Lesson2/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Mobile_ICP2 : Pizza Order App

1. Create a new project and copy and paste from source codes

2. Create new activity named **Summary**

3. Update toppings. Delete chocolate and whip cream then add pepperoni, tomatoes, mushrooms, and onion. The code related chocolate and whip cream now mentions the four new toppings

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/topping.png">

4. Download images and move to the **drawable** folder. Create icon by **image asset** and set it as an app icon by AndroidManifiest.xml

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/asset.png">

5. Create two buttons and their classes for onClick

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/class.png">

* Summary: it has onClick attribute 'seeSummary'. If it is clicked, call class seeSummary. seeSummary has new intent which has path and send string to summary_activity in order to display user order on the activity

* Order: it has onClick attribute 'submitOrder'. If it is clicked, call class submitOrder. submitOrder has new intent which has path and send string to default email app in order to fill email address, title, and text automatically

6. Update onCreate on summary_activity to receive the string (user order text) and create an order button which would do the same thing as submitOrder does

7. Edit layout and change colors

8. Run the codes on Vysor and improve

**Main_activity**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/mc.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/mc2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/mc3.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/mc4.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/mc5.png">

**Summary_activity**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc3.png">

**Output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out3.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out4.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out5.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out6.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/out7.png">

### Reference

**Code**

https://www.tutorialspoint.com/android/android_sending_email.htm

https://material.io/develop/android/components/buttons

https://htmlcolorcodes.com/

https://stackoverflow.com/questions/37754299/how-to-properly-set-line-height-for-android

**Image**

http://www.oofree.net/drawing_food/p1/piza.png

https://i.pinimg.com/originals/32/e1/db/32e1dba3ed496b4668ec02d49d1fac5e.jpg

https://crop-circle.imageonline.co/

