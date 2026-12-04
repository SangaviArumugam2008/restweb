# Ex.05 Complex Problem: Restaurant Website
## Date:04.12.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
<head>
    <title>The Foodaholics - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>

<header>
    <h1>The Foodaholics</h1>
    <nav>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administrator.html">Administrator</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section class="home">
    <h2>Welcome to The Foodaholics</h2>
    <p>Good food, great mood!</p>
    <p>
        The Foodaholics is a fast food restaurant that serves
        delicious and freshly prepared food. We believe that
        good food brings people together. Enjoy tasty burgers,
        crispy chicken and flavourful meals with us.
    </p>
    <h3>Our Location</h3>
    <p>Chennai, Tamil Nadu, India</p>
    <h3>Opening Hours</h3>
    <p>11:00 AM to 10:00 PM</p>
</section>

<footer>
    <p>&copy; 2026 The Foodaholics</p>
</footer>

</body>
</html>
home.css
body {
    background-color: #f5eddf;
    color: #392619;
    font-family: Arial;
    margin: 0;
}

header {
    background-color: #3b261b;
    color: white;
    padding: 20px;
    text-align: center;  
    letter-spacing: 3px;
    text-shadow: 2px 2px 4px black;

}

nav a {
    color: #f5eddf;
    text-decoration: none;
    margin: 15px;
}

nav a:hover {
    color: orange;
}

.home {
    text-align: center;
    padding: 60px;
}

.home h2 {
    color: #845126;
    font-size: 35px;
}

.home p {
    font-size: 18px;
    line-height: 1.8;
}

footer {
    background-color: #3b261b;
    color: white;
    text-align: center;
    padding: 15px;
}
menu.html
<html>
<head>
    <title>The Foodaholics - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>

<header>
    <h1>The Foodaholics</h1>
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administrator.html">Administrator</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<h2>Our Menu</h2>

<div class="menu">

    <div class="food">
        <img src="burg.jpg">
        <h3>Chicken Burger</h3>
        <p>Rs. 189</p>
    </div>

    <div class="food">
        <img src="pizza.jpg">
        <h3>Chicken Pizza</h3>
        <p>Rs. 299</p>
    </div>

    <div class="food">
        <img src="grill.jpg">
        <h3>Grilled Chicken</h3>
        <p>Rs. 249</p>
    </div>

    <div class="food">
        <img src="double.jpg">
        <h3>Double Burger</h3>
        <p>Rs. 229</p>
    </div>

    <div class="food">
        <img src="noodles.jpg">
        <h3>Chicken Noodles</h3>
        <p>Rs. 179</p>
    </div>

    <div class="food">
        <img src="crispy.jpg">
        <h3>Crispy Chicken</h3>
        <p>Rs. 219</p>
    </div>

</div>

<footer>
    <p>&copy; 2026 The Foodaholics</p>
</footer>

</body>
</html>
menu.css
body {
    background-color: #f5eddf;
    color: #392619;
    font-family: Arial;
    margin: 0;
}

header {
    background-color: #3b261b;
    color: white;
    padding: 20px;
    text-align: center;
}

nav a {
    color: #f5eddf;
    text-decoration: none;
    margin: 15px;
}

nav a:hover {
    color: orange;
}

h2 {
    text-align: center;
    color: #845126;
    font-size: 35px;
}

.menu {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.food {
    background-color: white;
    width: 250px;
    margin: 20px;
    padding: 15px;
    text-align: center;
    border-radius: 10px;
}

.food img {
    width: 250px;
    height: 180px;
}

.food h3 {
    color: #845126;
}

.food p {
    font-size: 20px;
    font-weight: bold;
}

footer {
    background-color: #3b261b;
    color: white;
    text-align: center;
    padding: 15px;
}
administrator.html
<html>
<head>
    <title>The Foodaholics - Administrator</title>
    <link rel="stylesheet" href="administrator.css">
</head>
<body>

<header>
    <h1>The Foodaholics</h1>
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administrator.html">Administrator</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<h2>Our Administrators</h2>

<div class="team">

    <div class="member">
        <img src="img3.jpeg">
        <h3>Sangavi Arumugam</h3>
        <h3>Founder</h3>
        <p>Founder of The Foodaholics</p>
    </div>

    <div class="member">
        <img src="img2.jpeg">
        <h3>Shreyas Iyer</h3>
        <h3>Co-Founder</h3>
        <p>Co-Founder of The Foodaholics</p>
    </div>

    <div class="member">
        <img src="img1.jpeg">
        <h3>Matheesha Pathirana</h3>
        <h3>Administrator Coordinator</h3>
        <p>Administrator of The Foodaholics</p>
    </div>

</div>

<footer>
    <p>&copy; 2026 The Foodaholics</p>
</footer>

</body>
</html>
administrator.css
body {
    background-color: #f5eddf;
    color: #392619;
    font-family: Arial;
    margin: 0;
}

header {
    background-color: #3b261b;
    color: white;
    padding: 20px;
    text-align: center;
}

nav a {
    color: #f5eddf;
    text-decoration: none;
    margin: 15px;
}

nav a:hover {
    color: orange;
}

h2 {
    text-align: center;
    color: #845126;
    font-size: 35px;
}

.team {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.member {
    background-color: white;
    width: 250px;
    margin: 20px;
    padding: 15px;
    text-align: center;
    border-radius: 10px;
}

.member img {
    width: 200px;
    height: 200px;
    border-radius: 50%;
}

.member h3 {
    color: #845126;
}

footer {
    background-color: #3b261b;
    color: white;
    text-align: center;
    padding: 15px;
}
contact.html
<html>
<head>
    <title>The Foodaholics - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

<header>
    <h1>The Foodaholics</h1>
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administrator.html">Administrator</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<h2>Contact Us</h2>

<div class="contact">

    <h3>Address</h3>
    <p>Chennai, Tamil Nadu, India</p>

    <h3>Phone Number</h3>
    <p>+91 98765 43210</p>
    <p>+91 91234 56780</p>

    <h3>Email</h3>
    <p>foodaholics@example.com</p>

    <h3>Opening Hours</h3>
    <p>11:00 AM - 10:00 PM</p>

</div>

<footer>
    <p>&copy; 2026 The Foodaholics</p>
</footer>

</body>
</html>
contact.css
body {
    background-color: #f5eddf;
    color: #392619;
    font-family: Arial;
    margin: 0;
}

header {
    background-color: #3b261b;
    color: white;
    padding: 20px;
    text-align: center;
}

nav a {
    color: #f5eddf;
    text-decoration: none;
    margin: 15px;
}

nav a:hover {
    color: orange;
}

h2 {
    text-align: center;
    color: #845126;
    font-size: 35px;
}

.contact {
    background-color: white;
    width: 60%;
    margin: 30px auto;
    padding: 30px;
    text-align: center;
    border-radius: 10px;
}

.contact h3 {
    color: #845126;
}

.contact p {
    font-size: 18px;
}

footer {
    background-color: #3b261b;
    color: white;
    text-align: center;
    padding: 15px;
}

```


## OUTPUT:
![alt text](<Screenshot (51).png>) ![alt text](<Screenshot (48).png>) ![alt text](<Screenshot (49).png>) ![alt text](<Screenshot (50).png>)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
