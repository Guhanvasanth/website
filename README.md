# Ex.05 Complex Problem: Restaurant Website
## Date:07-12-2026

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

home.html
```
<html>
<head>
  <title>Home - High Feast</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>

  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>High Feast</h1>
  <h2 class="tagline">The taste of Tamil Nadu!</h2>
  <p class="quote">"South Indian Heritage on Every Plate"</p>
  <p class="intro">A South Indian restaurant that brings authentic dishes and rich curries straight from traditional Tamil Nadu recipes.</p>

  <div class="photos">
    <img src="screen1.png" alt="Dining hall">
    <img src="screen2.png" alt="Courtyard">
  </div>

  <div class="footer">&copy; Guhan - 25017640</div>

</body>
</html>
```

home.css
```
body {
  margin: 0;
  font-family: Georgia, serif;
  color: white;
  background-color: brown;
}
.nav {
  float: right;
  width: 550px;
  margin: 20px;
  padding: 15px;
  text-align: center;
  background-color: white;
  border: 2px solid #7a1f2b;
}
.nav a {
  color: #7a1f2b;
  font-size: 18px;
  margin: 0 20px;
  text-decoration: none;
}
h1 {
  clear: both;
  margin: 0;
  padding: 20px 40px 0 40px;
  font-family: Verdana, sans-serif;
  font-size: 70px;
  color: #f2b84b;
  text-transform: uppercase;
}
.footer {
  width: 100%;
  position: fixed;
  bottom: 0;
  padding: 8px;
  background-color: #2a1810;
  color: #fbf1dc;
  display: flex;
  justify-content: center;
  align-items: center;
}
.tagline {
  margin: 0;
  padding: 10px 40px;
  font-family: Verdana, sans-serif;
  font-size: 36px;
  font-weight: normal;
}
.quote {
  text-align: center;
  font-family: Verdana, sans-serif;
  font-style: italic;
  font-size: 22px;
}
.intro {
  text-align: center;
  font-family: Verdana, sans-serif;
  font-size: 20px;
}
.photos {
  text-align: center;
}
.photos img {
  width: 40%;
  height: 300px;
  margin: 20px 3%;
}
```

menu.html
```
<html>
<head>
  <title>Menu - High Feast</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>Menu</h1>
  <div class="container">
    <div class="card">
      <img src="vaadai.jpeg" alt="Vaadai">
      <h3>Vaadai</h3>
      <p>Rs. 10</p>
    </div>
    <div class="card">
      <img src="Dosai.jpeg" alt="Dosai">
      <h3>Dosai</h3>
      <p>Rs. 50</p>
    </div>
    <div class="card">
      <img src="idli.jpeg" alt="Idli">
      <h3>Idli</h3>
      <p>Rs. 15</p>
    </div>
    <div class="card">
      <img src="puttu.jpeg" alt="Puttu">
      <h3>Puttu</h3>
      <p>Rs. 80</p>
    </div>
    <div class="card">
      <img src="aapaam.jpeg" alt="Aapaam">
      <h3>Aapaam</h3>
      <p>Rs. 20</p>
    </div>
    <div class="card">
      <img src="FullMeals.jpeg" alt="Full Meals">
      <h3>Full Meals</h3>
      <p>Rs. 150</p>
    </div>
    <div class="card">
      <img src="kuzhipaniyaram.jpeg" alt="Kuzhipaniyaram">
      <h3>Kuzhipaniyaram</h3>
      <p>Rs. 50</p>
    </div>
    <div class="card">
      <img src="uthapaam.jpeg" alt="Uthapaam">
      <h3>Uthapaam</h3>
      <p>Rs. 50</p>
    </div>
    <div class="card">
      <img src="poori.jpeg" alt="Poori">
      <h3>Poori</h3>
      <p>Rs. 20</p>
    </div>
    <div class="card">
      <img src="Pongal.jpeg" alt="Pongal">
      <h3>Pongal</h3>
      <p>Rs. 30</p>
    </div>
  </div>

  <div class="footer">&copy; Guhan - 25017640</div>

</body>
</html>
```

menu.css
```
body {
  margin: 0;
  font-family: Georgia, serif;
  color: white;
  background-color: brown;
}

.nav {
  float: right;
  width: 550px;
  margin: 20px;
  padding: 15px;
  text-align: center;
  background-color: #fbf1dc;
  border: 2px solid #7a1f2b;
}

.nav a {
  color: #7a1f2b;
  font-size: 18px;
  margin: 0 20px;
  text-decoration: none;
}

h1 {
  clear: both;
  margin: 0;
  padding: 20px 40px 0 40px;
  font-family: Verdana, sans-serif;
  font-size: 70px;
  color: #f2b84b;
  text-transform: uppercase;
}

.footer {
  width: 100%;
  position: fixed;
  bottom: 0;
  padding: 8px;
  background-color: #2a1810;
  color: #fbf1dc;
  display: flex;
  justify-content: center;
  align-items: center;
}

.container {
  padding: 20px 30px;
  text-align: center;
}

.card {
  display: inline-block;
  width: 180px;
  margin: 10px;
  padding: 15px;
  background-color: #fbf1dc;
  color: #2a1810;
  border-radius: 10px;
}

.card img {
  width: 180px;
  height: 150px;
  border-radius: 8px;
}

.card h3 {
  margin: 10px 0 5px 0;
}

.card p {
  margin: 0;
  color: #7a1f2b;
}
```

admin.html
```
<html>
<head>
  <title>Administration - High Feast</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>

  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>Administration Team</h1>
  <div class="container">
    <div class="card">
      <img src="w0.jpeg" alt="KASTHURIRAM ROSHAN G B">
      <h3>Roshan</h3>
      <p>CEO</p>
    </div>
    <div class="card">
      <img src="w1.jpeg" alt="">
      <h3>Clint jeff</h3>
      <p>Restaurant Manager</p>
    </div>
    <div class="card">
      <img src="w5.jpg" alt="Emily Johnson">
      <h3>Emily Johnson</h3>
      <p>Head Chef</p>
    </div>
    <div class="card">
      <img src="W3.jpeg" alt="Oliver Smith">
      <h3>Oliver Smith</h3>
      <p>Sous Chef</p>
    </div>
    <div class="card">
      <img src="w6.jpg" alt="Sophia Clark">
      <h3>Sophia Clark</h3>
      <p>Waitress</p>
    </div>
    <div class="card">
      <img src="w7.jpg" alt="Marco Rossi">
      <h3>Marco Rossi</h3>
      <p>Cashier</p>
    </div>
    <div class="card">
      <img src="w2.jpeg" alt="Harry Taylor">
      <h3>Harry Taylor</h3>
      <p>Cleaner</p>
    </div>
  </div>

  <div class="footer">&copy; Guhan - 25017640</div>

</body>
</html>
```

admin.css
```
body {
  margin: 0;
  font-family: Georgia, serif;
  color: white;
  background-color: brown;
}

.nav {
  float: right;
  width: 550px;
  margin: 20px;
  padding: 15px;
  text-align: center;
  background-color: #fbf1dc;
  border: 2px solid #7a1f2b;
}
.nav a {
  color: #7a1f2b;
  font-size: 18px;
  margin: 0 20px;
  text-decoration:none;
}

h1 {
  clear: both;
  margin: 0;
  padding: 20px 40px 0 40px;
  font-family: Verdana, sans-serif;
  font-size: 70px;
  color: #f2b84b;
  text-transform: uppercase;
}

.footer {
  width: 100%;
  position: fixed;
  bottom: 0;
  padding: 8px;
  background-color: #2a1810;
  color: #fbf1dc;
  display: flex;
  justify-content: center;
  align-items: center;
}

.container {
  padding: 20px 30px;
  text-align: center;
}
.card {
  display: inline-block;
  width: 200px;
  margin: 10px;
  padding: 15px;
  background-color: #fbf1dc;
  color: #2a1810;
  border-radius: 10px;
}
.card img {
  width: 200px;
  height: 200px;
  border-radius: 50%;      
}

.card h3 {
  margin: 10px 0 5px 0;
}

.card p {
  margin: 0;
  color: #7a1f2b;
}
```

contact.html
```
<html>
<head>
  <title>Contact - High Feast</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>Contact</h1>

  <div class="contact">
    <h2>Visit us at:</h2>
    <p>High Feast<br>
    15, High Street,<br>
    London, EC1A1BB<br>
    England</p>
  
    <h2>Phone:</h2>
    <p>+44 20 7946 1234</p>

    <h2>Email ID:</h2>
    <p><a href="mailto:highfeast@gmail.com">highfeast@gmail.com</a></p>
  </div>

  <div class="footer">&copy; Guhan - 25017640</div>

</body>
</html>
```

contact.css
```
body {
  margin: 0;
  font-family: Georgia, serif;
  color: white;
  background-color: brown;
}

.nav {
  float: right;
  width: 550px;
  margin: 20px;
  padding: 15px;
  text-align: center;
  background-color: #fbf1dc;
  border: 2px solid #7a1f2b;
}

.nav a {
  color: #7a1f2b;
  font-size: 18px;
  margin: 0 20px;
  text-decoration: none;
}

h1 {
  clear: both;
  margin: 0;
  padding: 20px 40px 0 40px;
  font-family: Verdana, sans-serif;
  font-size: 70px;
  color: #f2b84b;
  text-transform: uppercase;
}

.footer {
  width: 100%;
  position: fixed;
  bottom: 0;
  padding: 8px;
  background-color: #2a1810;
  color: #fbf1dc;
  display: flex;
  justify-content: center;
  align-items: center;
}

.contact {
  padding: 10px 60px;
  line-height: 1.5;
}

.contact h2 {
  margin-top: 30px;
  color: #f2b84b;
}

.contact a {
  color: white;
}
```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
