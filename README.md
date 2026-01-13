<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DROWN DENIM</title>
  <link rel="stylesheet" href="style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Archivo:wght@300;500;700&display=swap" rel="stylesheet">
</head>
<body>

  <!-- ANNOUNCEMENT -->
  <div class="announcement">
    FIRST DROP — 50% OFF
  </div>

  <!-- NAV -->
  <nav class="nav">
    <div class="logo">DROWN DENIM</div>
    <ul class="nav-links">
      <li><a href="#hoodies">Hoodies</a></li>
      <li><a href="#pants">Sweatpants</a></li>
      <li><a href="#tees">Tees</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="overlay">
      <h1>DROWN DENIM</h1>
    </div>
  </section>

  <!-- FEATURED -->
  <section class="products">
    <h2>Featured</h2>

    <div class="product-grid">
      <div class="product-card">
        <div class="product-img"></div>
        <p class="product-name">Hoodies</p>
        <p class="product-price">
          <span class="old">$130</span> $65
        </p>
      </div>

      <div class="product-card">
        <div class="product-img"></div>
        <p class="product-name">Sweatpants</p>
        <p class="product-price">
          <span class="old">$100</span> $50
        </p>
      </div>

      <div class="product-card">
        <div class="product-img"></div>
        <p class="product-name">Tees</p>
        <p class="product-price">
          <span class="old">$60</span> $30
        </p>
      </div>
    </div>
  </section>

  <!-- HOODIES -->
  <section id="hoodies" class="category">
    <h2>Hoodies</h2>
    <div class="product-grid">
      <div class="product-card">
        <div class="product-img"></div>
        <p>Black Hoodie</p>
        <p><span class="old">$130</span> $65</p>
      </div>
    </div>
  </section>

  <!-- SWEATPANTS -->
  <section id="pants" class="category">
    <h2>Sweatpants</h2>
    <div class="product-grid">
      <div class="product-card">
        <div class="product-img"></div>
        <p>Heavyweight Sweatpants</p>
        <p><span class="old">$100</span> $50</p>
      </div>
    </div>
  </section>

  <!-- TEES -->
  <section id="tees" class="category">
    <h2>Tees</h2>
    <div class="product-grid">
      <div class="product-card">
        <div class="product-img"></div>
        <p>Logo Tee</p>
        <p><span class="old">$60</span> $30</p>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>© 2026 DROWN DENIM</p>
  </footer>

</body>
</html>
/* NAV */
.nav {
  display: flex;
  justify-content: space-between;
  padding: 20px 40px;
  border-bottom: 1px solid #111;
}

.nav .logo {
  font-weight: 700;
  letter-spacing: 2px;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 20px;
}

.nav-links a {
  color: #f2f2f2;
  text-decoration: none;
  font-size: 0.9rem;
}

/* PRODUCTS */
.products {
  padding: 80px 40px;
}

.products h2 {
  margin-bottom: 40px;
  letter-spacing: 2px;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 30px;
}

.product-card {
  cursor: pointer;
}

.product-img {
  height: 300px;
  background-color: #151515;
  margin-bottom: 10px;
}

.product-name {
  font-size: 0.9rem;
}

.product-price {
  font-size: 0.8rem;
  color: #888;
}

/* INFO */
.info {
  padding: 60px 20px;
  text-align: center;
  border-top: 1px solid #111;
}

/* FOOTER */
.footer-links {
  margin-top: 10px;
}

.footer-links a {
  margin: 0 10px;
  font-size: 0.8rem;
  color: #666;
  text-decoration: none;
}
/* ANNOUNCEMENT */
.announcement {
  background: #0f2a3a;
  text-align: center;
  padding: 10px;
  font-size: 0.8rem;
  letter-spacing: 1px;
}

/* PRICES */
.old {
  text-decoration: line-through;
  color: #777;
  margin-right: 6px;
}

/* CATEGORY SECTIONS */
.category {
  padding: 80px 40px;
  border-top: 1px solid #111;
}

.category h2 {
  margin-bottom: 30px;
  letter-spacing: 2px;
}
