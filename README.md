# amazon--clone
A front-end clone of amazon built using HTML CSS and JavaScript . the project demonstrates responsive web design navigation bar and product grid layout
[index.html](https://github.com/user-attachments/files/22066582/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Amazon</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/react-is/19.0.0/cjs/react-is.production.min.js" integrity="sha512-2Z3HGuXEewYbH3aq4oBTVhQDk3uszdX9MC3601gUvmXtRuLO9tTy9kpcF8XaOGurNCBXPUJ98tlYhHwwOom+sA==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>"
  <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="navbar">
      <div class="nav-logo border">
        <div class="logo">
        </div>
        </div>
      <div class="nav-address border">
        <p class="add-first"> Deliver To</p>
        <P> NEW Delhi</P>
        <div class="add-icon">
           <p class="add-sec">India</p>
        </div>
      </div>
      <div class="nav-search">
        <select class="search-select">
          <option> All</option>
        </select>
        <input placeholder="Search Amazon" class="search-input">
        <div class="Search-icon">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="currentColor" viewBox="0 0 24 24">
            <path d="M21.71 20.29l-3.388-3.388A8.954 8.954 0 0019 11a9 9 0 10-9 9 8.954 8.954 0 005.902-1.678l3.388 3.388a1 1 0 001.414-1.414zM4 11a7 7 0 1114 0 7 7 0 01-14 0z"/>
          </svg>
          
        </div>       
      </div>
      <div class="nav-sighin border">
        <p><span>Hello,sign in</span></p>
        <p class="nav-second">Account & lists</p>
      </div>
      <div class="nav-return border">
        <p><span>Return</span></p>
        <p class="nav-second"> & Order</p>
      </div>
      <div class="nav-cart border">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor" viewBox="0 0 24 24">
          <path d="M7 18c-1.1 0-1.99.9-1.99 2S5.9 22 7 22s2-.9 2-2-.9-2-2-2zm10 
            0c-1.1 0-1.99.9-1.99 2S15.9 22 17 22s2-.9 2-2-.9-2-2-2zM7.16 
            14.26l.03.01h10.45c.75 0 1.41-.41 1.75-1.03l3.58-6.49a1 
            1 0 00-.88-1.47H5.21L4.27 2H1v2h2l3.6 7.59-1.35 
            2.44C4.52 14.37 5.48 16 7 16h12v-2H7.42c-.14 
            0-.25-.11-.25-.25l.03-.12z"/>
        </svg>
        Cart 

      </div>
    </div>
    <div class="panel">
      <div class="panel-all">
        <span style="font-size: 24px; cursor: pointer;">☰</span>
        All
      </div>
      <div class="panel-ops">
        <p>Today's Deals</p>
        <p>Customer Service</p>
        <p>Registery</p>
        <p>Gift Cards</p>
        <p>Sell</p>
      </div>
      <div class="panel-deals">
        Shop Deals electronics
      </div>
    </div>
  </header>
  <div class="hero-section">
    <div class="hero-msg">
      <p> you are now on amazon app <a> click here to Explore amazon </a></p>
    </div>
  </div>
  <div class="shop-section">
    <div class="box1 box"> 
      <div class="box-content">
      <h2> Home sofas stylis </h2>
      <div class="box-img" style="background-image: url('box1.jpg');"></div>
      <p> See More </p>
      </div>
      </div>
    <div class="box2 box"> 
      <div class="box-content">
        <h2> Decoration of homes Goods </h2>
        <div class="box-img" style="background-image: url('box2.jpg');"></div>
        <p> See More </p>
        </div>
        </div>
    <div class="box3 box">
      <div class="box-content">
        <h2> stylis Tv for homes </h2>
        <div class="box-img" style="background-image: url('box3.jpg');"></div>
        <p> See More </p>
        </div>
        </div>
    <div class="box4 box">
      <div class="box-content">
        <h2> Electronic for You </h2>
        <div class="box-img" style="background-image: url('box4.jpg');"></div>
        <p> See More </p>
        </div>
        </div>

  </div>
  <div class="shop-section1">
    <div class="box1 box"> 
      <div class="box-content">
      <h2> Home Light color Sofa </h2>
      <div class="box-img" style="background-image: url('box5.jpg');"></div>
      <p> See More </p>
      </div>
      </div>
    <div class="box2 box"> 
      <div class="box-content">
        <h2> Air cooler for the homes  </h2>
        <div class="box-img" style="background-image: url('box6.jpg');"></div>
        <p> See More </p>
        </div>
        </div>
    <div class="box3 box">
      <div class="box-content">
        <h2> Stylis paper  </h2>
        <div class="box-img" style="background-image: url('box7.jpg');"></div>
        <p> See More </p>
        </div>
        </div>
    <div class="box4 box">
      <div class="box-content">
        <h2> Children colthes for Daily</h2>
        <div class="box-img" style="background-image: url('box8.jpg');"></div>
        <p> See More </p>
        </div>
        </div>

  </div>
  <div class="shop-section1">
    <div class="box1 box"> 
      <div class="box-content">
      <h2> Toys for Children </h2>
      <div class="box-img" style="background-image: url('box9.jpg');"></div>
      <p> See More </p>
      </div>
      </div>
    <div class="box2 box"> 
      <div class="box-content">
        <h2> T-shirt for Men  </h2>
        <div class="box-img" style="background-image: url('box10.jpg');"></div>
        <p> See More </p>
        </div>
        </div>
    <div class="box3 box">
      <div class="box-content">
        <h2> SAMSUNG S24 Ultra</h2>
        <div class="box-img" style="background-image: url('box13.jpg');"></div>
        <p> See More </p>
        </div>
        </div>
    <div class="box4 box">
      <div class="box-content">
        <h2> i phone 16 Max Pro </h2>
        <div class="box-img" style="background-image: url('box15.webp');"></div>
        <p> See More </p>
        </div>
      </div>
      </div>
    
  <!-- Footer -->
  <footer class="amazon-footer">
    <div class="footer-top">
      <a href="#" class="back-to-top">Back to top</a>
    </div>

    <div class="footer-links">
      <div class="footer-column">
        <h3>Get to Know Us</h3>
        <ul>
          <li><a href="#">Careers</a></li>
          <li><a href="#">Blog</a></li>
          <li><a href="#">About Amazon</a></li>
          <li><a href="#">Investor Relations</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h3>Make Money with Us</h3>
        <ul>
          <li><a href="#">Sell products on Amazon</a></li>
          <li><a href="#">Sell apps on Amazon</a></li>
          <li><a href="#">Become an Affiliate</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h3>Amazon Payment Products</h3>
        <ul>
          <li><a href="#">Amazon Business Card</a></li>
          <li><a href="#">Shop with Points</a></li>
          <li><a href="#">Reload Your Balance</a></li>
        </ul>
      </div>
      <div class="footer-column">
        <h3>Let Us Help You</h3>
        <ul>
          <li><a href="#">Your Account</a></li>
          <li><a href="#">Shipping Rates & Policies</a></li>
          <li><a href="#">Returns & Replacements</a></li>
        </ul>
      </div>
    </div>

    <div class="footer-bottom">
      <div class="logo">amazon</div>
      <p>© 2025 Amazon Clone. All rights reserved.</p>
    </div>
  </footer>

</body>
</html>
[style.css](https://github.com/user-attachments/files/22066584/style.css)
* {
   margin: 0;
   font-family: Arial;
   border: border-box;
}
.navbar {
  height: 60px;
  background-color: #0f1111;
  color: white;
  display: flex;
  align-items: center;
  justify-content: space-evenly;
}
.nav-logo {
  height: 50px;
  width: 100px;
}

.logo {
  background-image: url("amozone.png");
  background-size: cover;
  height: 50px;
  width: 100%;
}
.border {
  border : 1.5px solid transparent ;
} 
.border:hover {
  border: 1.5px solid white;
}
/** box2 **/
.add-first {
  color: #cccccccc;
  font-size: 0.85rem;

}
.add-sec {
  font-size: 1rem;

}
/** box3**/
.nav-search {
  display: flex;
  justify-content: space-evenly;
  background-color: rgb(255, 145, 0);
  width: 620px;
  height: 40px;
  border-radius: 4px;
}
.search-select {
  background-color: #f3f3f3;
  width: 40px;
  text-align: center;
  border-top-right-radius: 4px;
  border-bottom-left-radius: 4px;
  border: none;
}
.search-input {
  width: 100%;
  font-size: 1rem;
  border: none;
}
.Search-icon {
  width: 45px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 5rem;
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
  color: #0f1111;
}
.nav-search:hover {
  border: 2px solid rgb(255, 0, 0);
}
/** box4 **/
span {
  font-size: 0.85rem;
}
.nav-second {
  font-size: 0.85rem;
  font-weight: 700;
}
/** box5 **/
.nav-class {
  font-size: 35px;

}
.nav-cart {
  font-size: 1.4rem;
  font-weight: 700;
}
/** panel **/
.panel {
  height: 40px;
  background-color: #222f3d;
  display: flex;
  color:white;
  align-items: center;
  justify-content: space-evenly;
}
.panel-ops p {
  display: inline;
  margin-left: 15px;
}
.panel-ops {
  width: 70%;
  font-size: 0.85rem;
}
.panel-deal {
  font-size: 0.9rem;
  font-weight: 700;
}
/** hero section **/
.hero-section {
  background-image: url("HEADER-pc.jpg");
  height: 500px;
  display: flex;
  background-size: cover;
  justify-content: center;
  align-items: flex-end;
}
.hero-msg {
  background-color:transparent;
  color: #0f1111;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.85rem;
  width: 80%;
  margin-bottom: 2px;
  
}
.hero-msg a {
  color: #007185;
  font-size:700;
  font-weight:bold;
}
.hero-msg p {
  font-size: 40px;
}
/** shop **/
.shop-section {
  display: flex;
  justify-content: space-evenly;
  background-color: #e2e7e6;
}
.box {
  /* border: 2px solid black; */
  height: 500px;
  width: 23%;
  background-color: white;
  padding: 20px 0px 15px;
  margin-top: -10px;
  display: block;
}
.box-img {
  height: 350px;
  background-size:cover;
  margin-top: 1rem;
  margin-bottom: 0.5rem;
}
.box-content {
  margin-left: 10px;
  margin-right: 10px;
}
.box-content p {
  color: #007185;
  text-shadow: #222f3d;
  font-weight: bold;
  display: block;
  margin-top: -10px;
  text-decoration: underline;
}
/* shop2 */
.shop-section1 {
  display: flex;
  justify-content: space-evenly;
  background-color: #e2e7e6;
}
.box {
  /* border: 2px solid black; */
  height: 400px;
  width: 23%;
  background-color: white;
  padding: 20px 0px 15px;
  margin-top: 15px;
}
.box-img {
  height: 300px;
  background-size:cover;
  margin-top: 1rem;
  margin-bottom: 1rem;
}
.box-content {
  margin-left: 10px;
  margin-right: 10px;
}
.box-content p {
  color: #007185;
  text-shadow: #222f3d;
  font-weight: bold;
}
/** footer **/
body {
  margin: 0;
  font-family: Arial, sans-serif;
}

.amazon-footer {
  background-color: #232f3e;
  color: #fff;
}

.footer-top {
  background-color: #37475a;
  text-align: center;
  padding: 20px;
}

.back-to-top {
  color: #fff;
  text-decoration: none;
  font-weight: bold;
}

.footer-links {
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  padding: 40px 20px;
  background-color: #232f3e;
}

.footer-column {
  flex: 1 1 200px;
  margin: 10px;
}

.footer-column h3 {
  font-size: 16px;
  margin-bottom: 10px;
}

.footer-column ul {
  list-style: none;
  padding: 0;
}

.footer-column ul li {
  margin: 8px 0;
}

.footer-column ul li a {
  color: #ddd;
  text-decoration: none;
  font-size: 14px;
}

.footer-column ul li a:hover {
  text-decoration: underline;
}

.footer-bottom {
  border-top: 1px solid #3a4553;
  text-align: center;
  padding: 20px;
}

.footer-bottom .logo {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 10px;
  color: #ff9900;
}
![HEADER-pc](https://github.com/user-attachments/assets/6e8564aa-e3b3-48e6-a464-8c80a29983e5)
