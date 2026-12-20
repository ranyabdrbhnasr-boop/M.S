<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>M.S | Shop Online</title>
  <meta name="theme-color" content="#1d4ed8">
  <style>
    *{box-sizing:border-box;font-family:system-ui,-apple-system,sans-serif}
    body{margin:0;background:#f8fafc;color:#0f172a}
    header{position:sticky;top:0;z-index:10;display:flex;align-items:center;justify-content:space-between;padding:12px 16px;background:linear-gradient(135deg,#1d4ed8,#4f46e5);color:#fff}
    .brand{display:flex;align-items:center;gap:10px;font-weight:800;font-size:18px}
    .logo{width:36px;height:36px;border-radius:10px;background:rgba(255,255,255,.18);display:grid;place-items:center}
    .actions{display:flex;gap:8px}
    button{border:0;border-radius:10px;padding:9px 12px;font-weight:700;cursor:pointer}
    .btn-light{background:#fff;color:#1d4ed8}
    .btn-primary{background:#1d4ed8;color:#fff;width:100%}
    .wrap{max-width:960px;margin:0 auto;padding:16px}
    .cats{display:flex;gap:8px;overflow:auto;padding-bottom:8px}
    .cat{background:#e2e8f0;color:#0f172a;white-space:nowrap}
    .cat.active{background:#1d4ed8;color:#fff}
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:12px;margin-top:12px}
    .card{background:#fff;border-radius:14px;padding:14px;box-shadow:0 2px 10px rgba(15,23,42,.06);display:flex;flex-direction:column;gap:8px}
    .price{font-weight:800;color:#1d4ed8;font-size:16px}
    .drawer{position:fixed;inset:0;background:rgba(15,23,42,.5);display:none;align-items:flex-end;z-index:20}
    .drawer.open{display:flex}
    .panel{background:#fff;width:100%;max-height:80vh;overflow:auto;border-radius:20px 20px 0 0;padding:18px}
    .row{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid #e2e8f0}
    .order{background:#f1f5f9;padding:10px;border-radius:10px;margin-top:8px;font-size:14px}
  </style>
</head>
<body>
  <header>
    <div class="brand"><div class="logo">M.S</div><span>M.S Store</span></div>
    <div class="actions">
      <button class="btn-light" onclick="openDrawer('orders')">Orders (<span id="ordersCount">0</span>)</button>
      <button class="btn-light" onclick="openDrawer('cart')">Cart (<span id="cartCount">0</span>)</button>
    </div>
  </header>

  <main class="wrap">
    <div class="cats" id="cats"></div>
    <div class="grid" id="grid"></div>
  </main>

  <div class="drawer" id="drawer" onclick="if(event.target===this)closeDrawer()">
    <div class="panel" id="panel"></div>
  </div>

  <script>
    const PRODUCTS = [
      {id:1,name:"Classic Hoodie",cat:"Fashion",price:45,desc:"Heavy cotton fleece"},
      {id:2,name:"Wireless Buds",cat:"Tech",price:60,desc:"Clear sound & fast charge"},
      {id:3,name:"Minimal Watch",cat:"Accessories",price:85,desc:"Water resistant steel"},
      {id:4,name:"Running Shoes",cat:"Fashion",price:75,desc:"Everyday cushioned sole"}
    ];
    let activeCat = "All";
    let cart = JSON.parse(localStorage.getItem("ms_cart") || "[]");
    let orders = JSON.parse(localStorage.getItem("ms_orders") || "[]");

    function saveState(){
      localStorage.setItem("ms_cart", JSON.stringify(cart));
      localStorage.setItem("ms_orders", JSON.stringify(orders));
      document.getElementById("cartCount").textContent = cart.reduce((s,i)=>s+i.qty,0);
      document.getElementById("ordersCount").textContent = orders.length;
    }

    function renderCats(){
      const cats = ["All", ...new Set(PRODUCTS.map(p=>p.cat))];
      const el = document.getElementById("cats");
      el.innerHTML = cats.map(c => `<button class="cat ${c===activeCat?'active':''}" onclick="setCat('${c}')">${c}</button>`).join("");
    }

    function setCat(c){ activeCat = c; renderCats(); renderGrid(); }

    function renderGrid(){
      const list = activeCat==="All" ? PRODUCTS : PRODUCTS.filter(p=>p.cat===activeCat);
      document.getElementById("grid").innerHTML = list.map(p => `
        <div class="card">
          <strong>${p.name}</strong>
          <small style="color:#64748b">${p.cat} • ${p.desc}</small>
          <div class="price">$${p.price}</div>
          <button class="btn-primary" onclick="addToCart(${p.id})">Add to Cart</button>
        </div>
      `).join("");
    }

    function addToCart(id){
      const prod = PRODUCTS.find(p=>p.id===id);
      const found = cart.find(i=>i.id===id);
      if(found) found.qty++; else cart.push({...prod,qty:1});
      saveState();
    }

    function checkout(){
      if(!cart.length) return;
      const total = cart.reduce((s,i)=>s+i.price*i.qty,0);
      orders.unshift({id:"MS-"+Date.now().toString().slice(-5),total,status:"Confirmed",items:[...cart]});
      cart = [];
      saveState();
      openDrawer("orders");
    }

    function openDrawer(tab){
      const panel = document.getElementById("panel");
      if(tab==="cart"){
        const total = cart.reduce((s,i)=>s+i.price*i.qty,0);
        panel.innerHTML = `<h3>Shopping Cart</h3>` +
          (cart.length ? cart.map(i=>`<div class="row"><span>${i.name} × ${i.qty}</span><strong>$${i.price*i.qty}</strong></div>`).join("") +
          `<div class="row"><strong>Total</strong><strong>$${total}</strong></div><br><button class="btn-primary" onclick="checkout()">Place Order</button>`
          : `<p>Your cart is empty.</p>`);
      } else {
        panel.innerHTML = `<h3>Orders</h3>` +
          (orders.length ? orders.map(o=>`<div class="order"><strong>${o.id}</strong> — ${o.status} — <strong>$${o.total}</strong></div>`).join("")
          : `<p>No orders yet.</p>`);
      }
      document.getElementById("drawer").classList.add("open");
    }

    function closeDrawer(){ document.getElementById("drawer").classList.remove("open"); }

    saveState(); renderCats(); renderGrid();
  </script>
</body>
</html>
