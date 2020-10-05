All images in the Documentation folder https://github.com/JakeACross/WebMobile-2020Fall/tree/master/2020Fall-Web/Web_Lesson6/Documentation

# Name: Jake Cross

# Student Id: 8

# Team Id: 5

# Web_ICP6 : Find Recipes and Restaurants App

### Create Account

1. Go to [FourSquare](https://foursquare.com) and [EDAMAM](https://developer.edamam.com) and create account

2. Get ID and KEY 

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/fourid.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/EDAid.png">

### Coding

1. Download the source code and install the library by 'npm install'

2. Check url and see their json data to make sure how I can access each value

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/json.png">

3. Open search-recipe.component.ts file and follow the instruction

4. Create two HTTP request by using observables under getVenues function

* A URL for EDAMAM just contains recipe.value

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/http.png">

* A URL for foursquare contains position.value and recipe.value

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/http2.png">

5. Push each recipe data to recipeList and venue data to venueList which are connected to values in html by string interpolation

6. Change UI (home.component.css, search-recipe.component.css, and search-recipe.component.html files)

7. Add comments

**home.component.html**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/homehtml.png">

**home.component.css**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/homecss.png">


**search-recipe.component.html**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/rhtml.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/rhtml2.png">

**search-recipe.component.css**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/rcss.png">

**search-recipe.component.ts**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/rts.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/rts2.png">

**This is output**

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/out1.png">

<img src= "https://github.com/JakeACross/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/out2.png">


### Reference 

https://www.cookinshanghai.com/wp-content/uploads/2014/11/green-foods.jpg

https://getbootstrap.com/docs/4.0/components/forms/#form-controls

