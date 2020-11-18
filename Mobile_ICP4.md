All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Mobile/Mobile_Lesson4/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Mobile_ICP4 : Android Hardware

1. Create new activity and paste source codes

2. Add a permission on **AndroidManifest.xml**
SSS

3. Create new icon and set it as a new icon
SSS

4. Create a project and get API key for a google map activity at Google API Console. The image is in Japanese
SSS

5. Create new four activities which are **LocationActivity, CameraActivity, AudioRecordingActivity, and StorageActivity**. They are doing almost same things as the sample codes, but their codes are quite different since the sample codes are really old

* LocationActivity: display google map with a user's current location. It uses LocationPermission and FusedLocationProviderClient in order to get the user current location information
SSS

* CameraActivity: call camera and display the taken image by using **CAMERA_REQ = 01** instead of TAKE_PHOTOCODE
SSS

* AudioRecordingActivity: it has four functions which are start and stop recording and playing
SSS

* StorageActivity: it accept user's input text anytime, but output entire texts that the user input
SSS

6. Change UI design and add comments

7. Run the codes on Vysor and improve

**The four activities's java file**


**Output**




### Reference

Codes:

https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient

Images:

https://4.bp.blogspot.com/-cC8ybC_4nUg/VGX8pO9cLhI/AAAAAAAApKQ/ZToS-DsItD4/s400/smartphone.png

https://2.bp.blogspot.com/-yh0OXdZqObI/WWXXVbta4eI/AAAAAAABFhc/Syw3J83crf4WPE8Rv4B8qJC56a9vbEpEACLcBGAs/s400/voice_ic_recorder.png

https://1.bp.blogspot.com/-1DEjTTe66zg/WGCffbZpkRI/AAAAAAABAos/OgHE3v13Jccwenmb_uhQGuy-K74f7qo4gCLcB/s400/camera_man_boy.png

https://4.bp.blogspot.com/-yn703BXL-3U/VuKMXoMqr0I/AAAAAAAA4zA/Qcz_Kz6o0nkp6t1JrsNkdQDFozoBWrSng/s400/computer_folder.png

https://wallpapercave.com/wp/wp2282710.jpg