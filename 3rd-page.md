<!-- products.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Products - Amish Suppliers</title>
  <style>
    body { font-family: Arial; margin: 0; background: #fafafa; }
    header, footer { background: #0a0a23; color: white; text-align: center; padding: 20px; }
    nav { background: #222; text-align: center; }
    nav a { color: white; margin: 0 15px; text-decoration: none; }
    .products { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 20px; padding: 40px; }
    .product-card { background: #fff; border: 1px solid #ccc; border-radius: 8px; padding: 15px; text-align: center; box-shadow: 2px 2px 8px rgba(0,0,0,0.1); }
    .product-card img { width: 100%; height: 200px; object-fit: cover; }
    .product-card h3 { margin: 10px 0 5px; }
    .product-card p { color: #555; }
  </style>
</head>
<body>
  <header><h1>Our Products</h1></header>
  <nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="products.html">Products</a>
    <a href="contact.html">Contact</a>
    <a href="testimonials.html">Testimonials</a>
  </nav>
  <div class="products">
    <div class="product-card">
      <img src="https://via.placeholder.com/250x200" alt="Smartphone">
      <h3>Smartphone X</h3>
      <p>Rs. 25,000</p>
    </div>
    <div class="product-card">
      <img src="https://via.placeholder.com/250x200" alt="Laptop">
      <h3>Laptop Pro</h3>
      <p>Rs. 75,000</p>
    </div>
    <div class="product-card">
      <img src="https://via.placeholder.com/250x200" alt="Headphones">
      <h3>Bluetooth Headphones</h3>
      <p>Rs. 3,000</p>
    </div>
    <!-- Add more products as needed -->
  </div>
  <footer>&copy; 2025 Amish Suppliers</footer>
</body>
</html>
