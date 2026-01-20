<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ON YOUR DREAMS</title>
  <style>
    :root {
      --primary: #1E88E5;
      --accent: #FF9800;
      --bg: #ffffff;
      --text: #212121;
      --card: #f9f9f9;
    }* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: var(--bg);
  color: var(--text);
}

/* Header */
header {
  background: var(--primary);
  color: #fff;
  padding: 14px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

header h1 {
  font-size: 18px;
  margin: 0;
}

.cart-btn {
  background: #fff;
  color: var(--primary);
  border: none;
  padding: 8px 12px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: bold;
}

/* Banner */
.banner {
  background: linear-gradient(135deg, var(--primary), #42a5f5);
  color: #fff;
  padding: 20px;
  text-align: center;
}

.banner h2 {
  margin: 0 0 6px;
}

/* Categories */
.categories {
  display: flex;
  gap: 10px;
  padding: 14px;
}

.category {
  flex: 1;
  background: var(--card);
  padding: 12px;
  text-align: center;
  border-radius: 10px;
  font-weight: bold;
}

/* Products */
.container {
  padding: 14px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 14px;
}

.card {
  background: #fff;
  border-radius: 14px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.08);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  background: #eee;
}

.card .info {
  padding: 10px;
  flex: 1;
}

.card h3 {
  font-size: 14px;
  margin: 0 0 6px;
}

.price {
  color: var(--primary);
  font-weight: bold;
  margin-bottom: 8px;
}

.add-btn {
  background: var(--accent);
  color: #fff;
  border: none;
  padding: 8px;
  width: 100%;
  border-radius: 0 0 14px 14px;
  cursor: pointer;
  font-weight: bold;
}

/* Footer */
footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #fff;
  border-top: 1px solid #ddd;
  display: flex;
  justify-content: space-around;
  padding: 10px 0;
  font-size: 14px;
}

footer span {
  cursor: pointer;
  color: var(--primary);
  font-weight: bold;
}

  </style>
</head>
<body>  <header>
    <h1>ON YOUR DREAMS</h1>
    <button class="cart-btn" onclick="viewCart()">Cart (<span id="cartCount">0</span>)</button>
  </header>  <section class="banner">
    <h2>Best Deals on Accessories</h2>
    <p>Earbuds & Mobile Accessories</p>
  </section>  <section class="categories">
    <div class="category">🎧 Earbuds</div>
    <div class="category">🔌 Accessories</div>
  </section>  <main class="container">
    <div class="grid" id="productGrid"></div>
  </main>  <footer>
    <span>Home</span>
    <span>Categories</span>
    <span>Orders</span>
    <span>Profile</span>
  </footer>  <script>
    const products = [
      {
        name: 'Wireless Earbuds',
        price: 999,
        image: 'https://via.placeholder.com/300x200?text=Earbuds'
      },
      {
        name: 'Fast Charger',
        price: 399,
        image: 'https://via.placeholder.com/300x200?text=Charger'
      },
      {
        name: 'USB Cable',
        price: 199,
        image: 'https://via.placeholder.com/300x200?text=Cable'
      },
      {
        name: 'Bluetooth Neckband',
        price: 799,
        image: 'https://via.placeholder.com/300x200?text=Neckband'
      }
    ];

    let cart = [];

    function renderProducts() {
      const grid = document.getElementById('productGrid');
      grid.innerHTML = '';

      products.forEach((p, index) => {
        const card = document.createElement('div');
        card.className = 'card';

        card.innerHTML = `
          <img src="${p.image}" alt="${p.name}">
          <div class="info">
            <h3>${p.name}</h3>
            <div class="price">₹${p.price}</div>
          </div>
          <button class="add-btn" onclick="addToCart(${index})">Add to Cart</button>
        `;

        grid.appendChild(card);
      });
    }

    function addToCart(index) {
      cart.push(products[index]);
      document.getElementById('cartCount').innerText = cart.length;
      alert('Added to cart');
    }

    function viewCart() {
      if (cart.length === 0) {
        alert('Cart is empty');
        return;
      }
      let message = 'Your Cart:\n\n';
      cart.forEach((item, i) => {
        message += `${i + 1}. ${item.name} - ₹${item.price}\n`;
      });
      alert(message);
    }

    renderProducts();
  </script></body>
</html>
