All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Mobile/Mobile_Lesson4/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Mobile_ICP4 : Android Hardware

1. Create new activity and paste source codes

2. Add a permission on **AndroidManifest.xml**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/permit.png" width="700" heigh="700">

3. Create new icon and set it as a new icon

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/icon.png" width="500" heigh="500">

4. Create a project and get API key for a google map activity at Google API Console. The image is in Japanese

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/api.png" width="700" heigh="700">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/key.png" width="700" heigh="700">

5. Create new four activities which are **LocationActivity, CameraActivity, AudioRecordingActivity, and StorageActivity**. They are doing almost same things as the sample codes, but their codes are quite different since the sample codes are really old

* LocationActivity: display google map with a user's current location. It uses LocationPermission and FusedLocationProviderClient in order to get the user current location information

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/f1.png" width="700" heigh="700">

* CameraActivity: call camera and display the taken image by using **CAMERA_REQ = 01** instead of TAKE_PHOTO_CODE

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/f2.png" width="700" heigh="700">

* AudioRecordingActivity: it has four functions which are start and stop recording and playing

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/f3.png" width="700" heigh="700">

* StorageActivity: it accept user's input text anytime, but output entire texts that the user input

6. Change UI design and add comments

7. Run the codes on Vysor and improve

**The four activities's java file**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/loc.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/loc2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/loc3.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/cam.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/ar.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/ar2.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/st.png">

**Output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/out.png" width="300" heigh="300">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/out2.png" width="300" heigh="300">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/out3.png" width="300" heigh="300">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/out4.png" width="300" heigh="300">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson4/Documentation/out5.png" width="300" heigh="300">


### Reference

Sai Krishna Chilukuri (teammate worked with): scznc@mail.umkc.edu

Codes:

https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient

Images:

https://4.bp.blogspot.com/-cC8ybC_4nUg/VGX8pO9cLhI/AAAAAAAApKQ/ZToS-DsItD4/s400/smartphone.png

https://2.bp.blogspot.com/-yh0OXdZqObI/WWXXVbta4eI/AAAAAAABFhc/Syw3J83crf4WPE8Rv4B8qJC56a9vbEpEACLcBGAs/s400/voice_ic_recorder.png

https://1.bp.blogspot.com/-1DEjTTe66zg/WGCffbZpkRI/AAAAAAABAos/OgHE3v13Jccwenmb_uhQGuy-K74f7qo4gCLcB/s400/camera_man_boy.png

https://4.bp.blogspot.com/-yn703BXL-3U/VuKMXoMqr0I/AAAAAAAA4zA/Qcz_Kz6o0nkp6t1JrsNkdQDFozoBWrSng/s400/computer_folder.png

https://wallpapercave.com/wp/wp2282710.jpg