<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ampol Cream Spread</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #fffaf3;
}

/* HERO */
header {
  background: linear-gradient(135deg, #ffb347, #ff7043);
  color: white;
  text-align: center;
  padding: 60px 20px;
}
header h1 {
  font-size: 48px;
  margin-bottom: 10px;
}
header p {
  font-size: 18px;
}
.btn {
  display: inline-block;
  margin-top: 20px;
  padding: 12px 25px;
  background: white;
  color: #ff7043;
  text-decoration: none;
  border-radius: 30px;
  font-weight: bold;
  transition: 0.3s;
}
.btn:hover {
  background: #ffe0b2;
}

/* SECTIONS */
section {
  padding: 50px 20px;
  text-align: center;
}
h2 {
  margin-bottom: 20px;
}

/* FLAVORS */
.flavors {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}
.card {
  background: white;
  width: 220px;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: transform 0.3s;
}
.card:hover {
  transform: translateY(-10px);
}
.card h3 {
  margin-bottom: 10px;
}
.card button {
  margin-top: 10px;
  padding: 8px 15px;
  border: none;
  background: #ff7043;
  color: white;
  border-radius: 20px;
  cursor: pointer;
}
.card button:hover {
  background: #ff5722;
}

/* FEATURES */
.features p {
  margin: 10px 0;
  font-size: 18px;
}

/* CONTACT */
.contact p {
  margin: 5px 0;
}

/* FOOTER */
footer {
  background: #333;
  color: white;
  padding: 20px;
}
</style>

</head>

<body>

<!-- HERO -->
<header>
  <h1>Ampol Cream Spread</h1>
  <p>Affordable • Creamy • Locally Made</p>
  <a href="#flavors" class="btn">View Flavors</a>
</header>

<!-- ABOUT -->
<section>
  <h2>About</h2>
  <p>
    Ampol Cream Spread is a locally made, affordable, and creamy food spread
    perfect for bread, snacks, and desserts.
  </p>
  <p>
    Designed for students, families, and budget-conscious consumers who want
    a delicious yet affordable treat every day.
  </p>
</section>

<!-- FLAVORS -->
<section id="flavors">
  <h2>Flavors</h2>
  <div class="flavors">

    <div class="card">
      <h3>Vanilla</h3>
      <p>Classic creamy sweetness</p>
      <button>Order Now</button>
    </div>

    <div class="card">
      <h3>Chocolate</h3>
      <p>Rich and indulgent taste</p>
      <button>Order Now</button>
    </div>

    <div class="card">
      <h3>Pandan</h3>
      <p>Unique Filipino flavor</p>
      <button>Order Now</button>
    </div>

  </div>
</section>

<!-- FEATURES -->
<section class="features">
  <h2>Why Choose Ampol?</h2>
  <p>✔ Affordable</p>
  <p>✔ Creamy Taste</p>
  <p>✔ Locally Made</p>
  <p>✔ Perfect for Bread & Snacks</p>
</section>

<!-- CONTACT -->
<section class="contact">
  <h2>Contact</h2>
  <p>Email: ampolcreamspread@gmail.com</p>
  <p>Facebook: Ampol Cream Spread Official</p>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2026 Ampol Cream Spread</p>
</footer>

</body>
</html>
