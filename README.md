# Ex02 Commercial Website
# Date: 01-12-2026
# AIM
To create a commercial website using CSS Flexbox.

# ALGORITHM
STEP 1
Create an HTML file (index.html)

STEP 2
Create a CSS file (style.css)

STEP 3
Include a navigation bar with links to different sections.

STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

STEP 5
Include social media links at the footer with copyright information.

STEP 6
Define global styles for fonts, colors, and layout.

STEP 7
Style the header, navigation bar, and sections.

STEP 8
Use Flexbox for layout design.

STEP 9
Add hover effects and transitions for interactivity.

STEP 10
Add Images and Media.

STEP 11
Use optimized images for a professional look.

STEP 12
Open the HTML file in a browser to check layout and functionality.

STEP 13
Fix styling issues and refine content placement.

STEP 14
Deploy the website.

STEP 15
Upload to GitHub Pages for free hosting.

# PROGRAM
## index.html
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ELORA | Fashion & Jewellery</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Announcement Bar -->
    <div class="announcement">
        FREE SHIPPING ON ORDERS ABOVE ₹999
    </div>

    <!-- Header -->
    <header class="header">
        <h1>ELORA</h1>
        <p>WEAR YOUR ELEGANCE</p>
    </header>

    <!-- Navigation Bar -->
    <nav class="navbar">
        <a href="#home">Home</a>
        <a href="#clothing">Clothing</a>
        <a href="#jewellery">Jewellery</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <a href="#account">Account</a>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">

        <div class="hero-content">
            <p class="small-heading">THE NEW COLLECTION</p>

            <h2>Elegance in Every Detail.</h2>

            <p>
                Discover timeless outfits and delicate jewellery
                designed to make every moment special.
            </p>

            <a href="#clothing" class="hero-button">
                EXPLORE COLLECTION
            </a>
        </div>

        <div class="hero-image">
            <img
            src="https://images.unsplash.com/photo-1483985988355-763728e1935b?w=1000"
            alt="Fashion Collection">
        </div>

    </section>

    <!-- Categories -->
    <section class="categories">

        <h2>EXPLORE OUR COLLECTIONS</h2>

        <div class="category-container">

            <div class="category-card">
                <img
                src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?w=600"
                alt="Women's Clothing">

                <h3>Clothing</h3>
                <a href="#clothing">SHOP NOW →</a>
            </div>

            <div class="category-card">
                <img
                src="https://images.unsplash.com/photo-1611652022419-a9419f74343d?w=600"
                alt="Minimalist Jewellery">

                <h3>Minimalist Jewellery</h3>
                <a href="#jewellery">SHOP NOW →</a>
            </div>

        </div>

    </section>

    <!-- Clothing Collection -->
    <section id="clothing">

        <div class="section-heading">
            <p>CURATED FOR YOU</p>
            <h2>The Clothing Collection</h2>
            <span>Everyday styles. Timeless elegance.</span>
        </div>

        <div class="products">

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1595777457583-95e059d581b8?w=600"
                alt="Floral Dress">

                <h3>Floral Summer Dress</h3>
                <p>Lightweight and elegant</p>
                <h4>₹1,499</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1551163943-3f6a855d1153?w=600"
                alt="Casual Outfit">

                <h3>Classic Casual Top</h3>
                <p>Simple everyday style</p>
                <h4>₹899</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1591047139829-d91aecb6caea?w=600"
                alt="Fashion Jacket">

                <h3>Elegant Outerwear</h3>
                <p>Classic wardrobe essential</p>
                <h4>₹1,799</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1485230895905-ec40ba36b9bc?w=600"
                alt="Fashion Outfit">

                <h3>Everyday Fashion</h3>
                <p>Effortless and versatile</p>
                <h4>₹1,299</h4>
                <button>Add to Cart</button>
            </div>

        </div>

    </section>

    <!-- Jewellery Collection -->
    <section id="jewellery">

        <div class="section-heading">
            <p>THE LITTLE DETAILS</p>
            <h2>Minimalist Jewellery</h2>
            <span>Delicate pieces. Beautiful memories.</span>
        </div>

        <div class="products">

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?w=600"
                alt="Gold Necklace">

                <h3>Golden Necklace</h3>
                <p>Minimal everyday jewellery</p>
                <h4>₹699</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?w=600"
                alt="Elegant Earrings">

                <h3>Classic Earrings</h3>
                <p>Subtle and sophisticated</p>
                <h4>₹499</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1611591437281-460bfbe1220a?w=600"
                alt="Bracelet">

                <h3>Minimal Bracelet</h3>
                <p>Simple everyday elegance</p>
                <h4>₹599</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img
                src="https://images.unsplash.com/photo-1605100804763-247f67b3557e?w=600"
                alt="Elegant Ring">

                <h3>Delicate Ring</h3>
                <p>Beauty in simplicity</p>
                <h4>₹399</h4>
                <button>Add to Cart</button>
            </div>

        </div>

    </section>

    <!-- Special Offer -->
    <section class="offer">

        <p>A LITTLE SOMETHING SPECIAL</p>

        <h2>Style Meets Simplicity</h2>

        <p>
            Find your favourite pieces and create a style
            that feels uniquely yours.
        </p>

        <a href="#jewellery">DISCOVER MORE</a>

    </section>

    <!-- About Us -->
    <section id="about">

        <div class="section-heading">
            <p>OUR STORY</p>
            <h2>About ELORA</h2>
        </div>

        <div class="about-content">

            <p>
                ELORA is a contemporary fashion and jewellery
                boutique created for those who appreciate
                simplicity, elegance and timeless style.
            </p>

            <p>
                From beautiful clothing to delicate minimalist
                jewellery, we bring together carefully selected
                collections to make everyday styling special.
            </p>

        </div>

    </section>

    <!-- Contact -->
    <section id="contact">

        <div class="section-heading">
            <p>WE WOULD LOVE TO HEAR FROM YOU</p>
            <h2>Get In Touch</h2>
        </div>

        <div class="form-container">

            <form>

                <input type="text"
                placeholder="Your Name" required>

                <input type="email"
                placeholder="Your Email" required>

                <textarea rows="5"
                placeholder="Your Message"></textarea>

                <button type="submit">SEND MESSAGE</button>

            </form>

        </div>

    </section>

    <!-- Account -->
    <section id="account">

        <div class="section-heading">
            <p>WELCOME BACK</p>
            <h2>Your Account</h2>
        </div>

        <div class="form-container">

            <form>

                <input type="text"
                placeholder="Username" required>

                <input type="password"
                placeholder="Password" required>

                <button type="submit">LOGIN</button>

            </form>

            <p class="register">
                New to ELORA? <a href="#account">Register Here</a>
            </p>

        </div>

    </section>

    <!-- Footer -->
    <footer class="footer">

        <h2>ELORA</h2>

        <p>WEAR YOUR ELEGANCE</p>

        <div class="social-links">

            <a href="https://www.instagram.com">Instagram</a>

            <a href="https://www.facebook.com">Facebook</a>

            <a href="https://www.pinterest.com">Pinterest</a>

        </div>

        <div class="footer-links">
            <a href="#about">About Us</a>
            <a href="#contact">Contact</a>
            <a href="#home">Back to Top</a>
        </div>

        <p class="copyright">
            © 2026 ELORA. All Rights Reserved.
        </p>

    </footer>

</body>
</html>
```
## style.css
```

/* GLOBAL STYLING */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #FAF7F2;
    color: #493D36;
    line-height: 1.6;
}

/* ANNOUNCEMENT BAR */

.announcement {
    background-color: #493D36;
    color: white;
    text-align: center;
    padding: 9px;
    font-size: 11px;
    letter-spacing: 2px;
}

/* HEADER */

.header {
    text-align: center;
    padding: 22px;
    background-color: #FAF7F2;
}

.header h1 {
    font-family: Georgia, serif;
    font-size: 43px;
    letter-spacing: 9px;
    color: #493D36;
}

.header p {
    font-size: 10px;
    letter-spacing: 4px;
    color: #A17B69;
}

/* NAVIGATION - FLEXBOX */

.navbar {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 40px;
    padding: 17px;
    border-top: 1px solid #E7DED5;
    border-bottom: 1px solid #E7DED5;
}

.navbar a {
    text-decoration: none;
    color: #493D36;
    font-size: 13px;
    letter-spacing: 1px;
    transition: 0.3s;
}

.navbar a:hover {
    color: #B27C70;
}

/* HERO SECTION */

.hero {
    display: flex;
    align-items: center;
    justify-content: space-around;
    gap: 35px;
    padding: 55px 8%;
    background-color: #F0E8DF;
}

.hero-content {
    flex: 1;
    max-width: 450px;
}

.small-heading {
    color: #A17B69;
    letter-spacing: 3px;
    font-size: 12px;
}

.hero-content h2 {
    font-family: Georgia, serif;
    font-size: 45px;
    font-weight: normal;
    line-height: 1.2;
    margin: 20px 0;
}

.hero-content p {
    margin-bottom: 25px;
}

.hero-image {
    flex: 1;
}

.hero-image img {
    width: 100%;
    height: 400px;
    object-fit: cover;
}

.hero-button {
    display: inline-block;
    background-color: #493D36;
    color: white;
    text-decoration: none;
    padding: 13px 25px;
    font-size: 11px;
    letter-spacing: 2px;
    transition: 0.3s;
}

.hero-button:hover {
    background-color: #A17B69;
}

/* CATEGORY SECTION */

.categories {
    padding: 55px 7%;
    text-align: center;
}

.categories h2 {
    font-family: Georgia, serif;
    font-weight: normal;
    font-size: 28px;
    margin-bottom: 30px;
}

.category-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 30px;
}

.category-card {
    flex: 1;
    min-width: 250px;
    max-width: 450px;
    background-color: #F0E8DF;
    padding-bottom: 20px;
}

.category-card img {
    width: 100%;
    height: 320px;
    object-fit: cover;
}

.category-card h3 {
    font-family: Georgia, serif;
    font-size: 23px;
    margin: 15px;
}

.category-card a {
    color: #A17B69;
    text-decoration: none;
    font-size: 12px;
    letter-spacing: 2px;
}

/* SECTION HEADINGS */

section {
    scroll-margin-top: 20px;
}

.section-heading {
    text-align: center;
    padding: 45px 15px 20px;
}

.section-heading p {
    font-size: 11px;
    letter-spacing: 3px;
    color: #A17B69;
}

.section-heading h2 {
    font-family: Georgia, serif;
    font-size: 34px;
    font-weight: normal;
    margin: 10px 0;
}

.section-heading span {
    font-size: 14px;
    color: #8C7C71;
}

/* PRODUCT SECTION - FLEXBOX */

.products {
    display: flex;
    justify-content: center;
    align-items: stretch;
    flex-wrap: wrap;
    gap: 28px;
    padding: 30px 6% 55px;
}

.product-card {
    width: 245px;
    background-color: white;
    padding: 13px;
    text-align: center;
    transition: transform 0.3s, box-shadow 0.3s;
}

.product-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 8px 20px rgba(73, 61, 54, 0.12);
}

.product-card img {
    width: 100%;
    height: 260px;
    object-fit: cover;
}

.product-card h3 {
    font-family: Georgia, serif;
    font-size: 18px;
    font-weight: normal;
    margin-top: 12px;
}

.product-card p {
    font-size: 12px;
    color: #8C7C71;
    margin: 5px 0;
}

.product-card h4 {
    color: #A17B69;
    margin: 10px;
}

.product-card button {
    background-color: #493D36;
    color: white;
    border: none;
    padding: 11px 20px;
    width: 100%;
    cursor: pointer;
    letter-spacing: 1px;
    transition: 0.3s;
}

.product-card button:hover {
    background-color: #A17B69;
}

/* OFFER SECTION */

.offer {
    text-align: center;
    background-color: #E9DCD2;
    padding: 65px 20px;
}

.offer p:first-child {
    font-size: 11px;
    letter-spacing: 3px;
}

.offer h2 {
    font-family: Georgia, serif;
    font-weight: normal;
    font-size: 36px;
    margin: 15px;
}

.offer a {
    display: inline-block;
    margin-top: 25px;
    background-color: #493D36;
    color: white;
    text-decoration: none;
    padding: 12px 25px;
    font-size: 11px;
    letter-spacing: 2px;
}

/* ABOUT SECTION */

.about-content {
    max-width: 800px;
    margin: 15px auto 50px;
    padding: 30px;
    background-color: white;
    text-align: center;
}

.about-content p {
    margin: 12px;
}

/* CONTACT AND ACCOUNT */

.form-container {
    max-width: 500px;
    margin: 20px auto 50px;
    padding: 30px;
    background-color: white;
    text-align: center;
}

.form-container input,
.form-container textarea {
    width: 100%;
    padding: 13px;
    margin: 10px 0;
    border: 1px solid #DDD1C8;
    background-color: #FAF7F2;
    font-family: Arial, sans-serif;
}

.form-container button {
    width: 100%;
    padding: 13px;
    margin-top: 10px;
    background-color: #493D36;
    color: white;
    border: none;
    cursor: pointer;
    letter-spacing: 2px;
}

.form-container button:hover {
    background-color: #A17B69;
}

.register {
    margin-top: 20px;
    font-size: 13px;
}

.register a {
    color: #A17B69;
}

/* FOOTER - FLEXBOX */

.footer {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 15px;
    background-color: #493D36;
    color: white;
    padding: 40px 20px;
    text-align: center;
}

.footer h2 {
    font-family: Georgia, serif;
    letter-spacing: 7px;
    font-size: 30px;
}

.footer p {
    font-size: 11px;
    letter-spacing: 2px;
}

.social-links {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 30px;
}

.social-links a,
.footer-links a {
    color: #E9DCD2;
    text-decoration: none;
    font-size: 12px;
}

.footer-links {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
    justify-content: center;
}

.social-links a:hover,
.footer-links a:hover {
    color: white;
}

.copyright {
    border-top: 1px solid #76665C;
    padding-top: 18px;
    width: 100%;
}

/* RESPONSIVE DESIGN */

@media (max-width: 700px) {

    .navbar {
        gap: 15px;
    }

    .hero {
        flex-direction: column;
        padding: 35px 20px;
        text-align: center;
    }

    .hero-content h2 {
        font-size: 35px;
    }

    .hero-image img {
        height: 300px;
    }

    .category-card {
        min-width: 100%;
    }

    .products {
        gap: 20px;
    }

    .product-card {
        width: 100%;
        max-width: 330px;
    }

    .about-content,
    .form-container {
        margin-left: 18px;
        margin-right: 18px;
    }
}
```
# OUTPUT
![alt text](1.png)

![alt text](2.png)

![alt text](3.png)

![alt text](4.png)

# RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.