All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Mobile/Mobile_Lesson3/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Mobile_ICP2 : Earthquake App

1. Download source codes

2. Add a permission on **AndroidManifest.xml**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson3/Documentation/pm.png" width="700" heigh="700">

3. Create new Intent to jump to the url on **EarthquakeActivity.java**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson3/Documentation/intent.png" width="700" heigh="700">

4. Create a URL and make a GET request to it. Read from the Url Connection and store it as a String **jsonResponse**

5. Parse the jsonResponse and create am JSONArray to access "mag"(double), "place"(String), "time"(long), "url"(String) for every earth quake and create corresponding Earthquake objects with them. Add each earthquake object to the list(earthquakes) and return it.

6. Add comments

7. Run the codes on Vysor and improve

**QueryUtil.java**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson3/Documentation/code1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson3/Documentation/code2.png">

**Output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson3/Documentation/output1.png" width="300" heigh="300">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson3/Documentation/output2.png" width="300" heigh="300">



### Reference

https://www.geeksforgeeks.org/stringbuilder-class-in-java-with-examples/

https://www.tutorialspoint.com/android/android_json_parser.htm