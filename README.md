<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>FreshCart God Version</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#f5f7fa;
color:#333;
}

/* HEADER */

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 8%;
background:white;
box-shadow:0 3px 10px rgba(0,0,0,0.1);
}

.logo{
font-size:24px;
font-weight:600;
color:#2c7a4b;
}

.search{
padding:10px;
width:40%;
border-radius:6px;
border:1px solid #ddd;
}

/* HERO SLIDER */

.hero{
height:300px;
display:flex;
align-items:center;
justify-content:center;
background:linear-gradient(to right,#e6f5ec,#ffffff);
text-align:center;
}

.hero h1{
font-size:38px;
}

/* PRODUCTS */

section{
padding:40px 8%;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:25px;
}

.product{
background:white;
padding:20px;
border-radius:10px;
text-align:center;
box-shadow:0 5px 15px rgba(0,0,0,0.08);
}

.product img{
width:140px;
height:140px;
object-fit:cover;
border-radius:10px;
}

.price{
color:#2c7a4b;
font-weight:600;
margin:8px 0;
}

button{
padding:8px 16px;
border:none;
background:#2c7a4b;
color:white;
border-radius:6px;
cursor:pointer;
margin-top:5px;
}

/* CART PANEL */

.cart-panel{
position:fixed;
right:0;
top:0;
width:330px;
height:100%;
background:white;
padding:20px;
box-shadow:-5px 0 15px rgba(0,0,0,0.1);
display:none;
overflow:auto;
}

.cart-item{
display:flex;
justify-content:space-between;
margin-bottom:10px;
}

.remove{
background:red;
padding:4px 8px;
border-radius:4px;
}

/* CHECKOUT SCREEN */

.checkout{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:#ffffff;
display:none;
flex-direction:column;
align-items:center;
justify-content:center;
text-align:center;
padding:20px;
}

.checkout h2{
margin-bottom:10px;
}

.checkout button{
margin:10px;
}

/* FOOTER */

footer{
margin-top:40px;
background:#1f2933;
color:white;
text-align:center;
padding:25px;
}

</style>
</head>

<body>

<header>

<div class="logo">FreshCart</div>

<input class="search" placeholder="Search groceries">

<div>
<button onclick="toggleCart()">🛒 Cart (<span id="count">0</span>)</button>
</div>

</header>

<div class="hero">
<div>
<h1>Fresh Organic Groceries</h1>
<p>Healthy food delivered to your home</p>
</div>
</div>

<section>

<h2>Products</h2>

<div class="products">

<div class="product">
<img src="https://upload.wikimedia.org/wikipedia/commons/8/8a/Banana-Single.jpg">
<h3>Banana</h3>
<div class="price">$4</div>
<button onclick="addCart('Banana',4)">Add</button>
</div>

<div class="product">
<img src="https://upload.wikimedia.org/wikipedia/commons/2/29/PerfectStrawberry.jpg">
<h3>Strawberry</h3>
<div class="price">$5</div>
<button onclick="addCart('Strawberry',5)">Add</button>
</div>

<div class="product">
<img src="https://upload.wikimedia.org/wikipedia/commons/1/15/Red_Apple.jpg">
<h3>Apple</h3>
<div class="price">$3</div>
<button onclick="addCart('Apple',3)">Add</button>
</div>

<div class="product">
<img src="https://upload.wikimedia.org/wikipedia/commons/e/ee/Watermelon_cross_BNC.jpg">
<h3>Watermelon</h3>
<div class="price">$6</div>
<button onclick="addCart('Watermelon',6)">Add</button>
</div>

</div>

</section>

<!-- CART -->

<div class="cart-panel" id="cartPanel">

<h2>Your Cart</h2>

<div id="items"></div>

<h3>Total: $<span id="total">0</span></h3>

<button onclick="openCheckout()">Checkout</button>

</div>

<!-- CHECKOUT PAGE -->

<div class="checkout" id="checkoutPage">

<h2>Checkout</h2>

<p>Your order is ready.</p>

<button onclick="placeOrder()">Place Order</button>

<button onclick="backToCart()">⬅ Back to Cart</button>

<button onclick="continueShopping()">Continue Shopping</button>

</div>

<footer>

<p>© 2026 FreshCart God Version</p>

</footer>

<script>

let count=0
let total=0

function addCart(name,price){

count++
total+=price

document.getElementById("count").innerText=count
document.getElementById("total").innerText=total

let item=document.createElement("div")

item.className="cart-item"

item.innerHTML=name+" $"+price+" <button class='remove' onclick='removeItem(this,"+price+")'>X</button>"

document.getElementById("items").appendChild(item)

}

function removeItem(btn,price){

btn.parentElement.remove()

count--
total-=price

document.getElementById("count").innerText=count
document.getElementById("total").innerText=total

}

function toggleCart(){

let cart=document.getElementById("cartPanel")

cart.style.display=cart.style.display==="block"?"none":"block"

}

function openCheckout(){

document.getElementById("checkoutPage").style.display="flex"

}

function backToCart(){

document.getElementById("checkoutPage").style.display="none"

}

function continueShopping(){

document.getElementById("checkoutPage").style.display="none"
document.getElementById("cartPanel").style.display="none"

}

function placeOrder(){

alert("Order placed successfully!")

document.getElementById("items").innerHTML=""

count=0
total=0

document.getElementById("count").innerText=0
document.getElementById("total").innerText=0

document.getElementById("checkoutPage").style.display="none"

}

</script>

</body>

</html>
