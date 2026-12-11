
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Shopping Store</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
           }

        body {
            font-family: Arial, sans-serif;
            background: #f4f5f7;
            color: #333;
        }

        header {
            background: #26364a;
            color: white;
            padding: 22px;
            text-align: center;
        }

        header h1 {
            margin-bottom: 8px;
        }

        nav {
            background: #34495e;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 10px;
            font-weight: bold;
        }

        nav a:hover {
            color: #f39c12;
        }

        .hero {
            background: #dfe8f1;
            text-align: center;
            padding: 55px 15px;
        }

        .hero h2 {
            font-size: 30px;
            margin-bottom: 12px;
            color: #26364a;
        }

        .hero p {
            margin-bottom: 20px;
        }

        .section {
            padding: 35px 20px;
        }

        .section h2 {
            text-align: center;
            color: #26364a;
            margin-bottom: 25px;
        }

        .products {
            display: grid;
            grid-template-columns:
                repeat(auto-fit, minmax(210px, 1fr));
            gap: 22px;
            max-width: 1100px;
            margin: auto;
        }

        .product {
            background: white;
            padding: 18px;
            text-align: center;
            border-radius: 9px;
            box-shadow: 0 2px 8px #ddd;
        }

        .product img {
            width: 100%;
            height: 170px;
            object-fit: cover;
            border-radius: 6px;
        }

        .product h3 {
            margin: 12px 0;
        }

        .price {
            color: #e67e22;
            font-weight: bold;
            margin: 12px;
        }

        button {
            background: #26364a;
            color: white;
            border: none;
            padding: 11px 15px;
            border-radius: 5px;
            cursor: pointer;
            margin: 4px;
        }

        button:hover {
            background: #e67e22;
        }

        .cart-box, .form-box, .details-box {
            background: white;
            max-width: 650px;
            margin: auto;
            padding: 25px;
            border-radius: 9px;
            box-shadow: 0 2px 8px #ddd;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
            border-bottom: 1px solid #ddd;
            padding: 12px 0;
        }

        input, textarea {
            width: 100%;
            padding: 12px;
            margin: 9px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        .form-box {
            margin-bottom: 25px;
        }

        .form-box h3 {
            color: #26364a;
            margin-bottom: 10px;
        }

        .message {
            text-align: center;
            color: green;
            margin: 15px;
            font-weight: bold;
        }

        .hidden {
            display: none;
        }

        footer {
            background: #26364a;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 25px;
        }

        @media(max-width: 600px) {
            nav a {
                display: inline-block;
                margin: 7px;
            }

            .hero h2 {
                font-size: 23px;
            }
        }
    </style>
</head>

<body>

<header>
    <h1>My Shopping Store</h1>
    <p>Your Favourite Online Clothing Store</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#products">Products</a>
    <a href="#cart">Cart (<span id="cartCount">0</span>)</a>
    <a href="#account">Account</a>
    <a href="#checkout">Checkout</a>
</nav>

<!-- HOME PAGE -->

<section class="hero" id="home">
    <h2>Welcome to My Shopping Store</h2>
    <p>Discover the latest fashion at affordable prices.</p>
    <a href="#products">
        <button>Shop Now</button>
    </a>
</section>

<!-- PRODUCT PAGE -->

<section class="section" id="products">
    <h2>Our Products</h2>

    <div class="products">

        <div class="product">
            <img src="https://placehold.co/300x200?text=T-Shirt"
                 alt="T-Shirt">
            <h3>Men T-Shirt</h3>
            <p>Comfortable cotton T-Shirt.</p>
            <p class="price">₹499</p>
            <button onclick="viewDetails('Men T-Shirt',499,
            'Comfortable cotton T-Shirt for everyday use.')">
                View Details
            </button>
            <button onclick="addToCart('Men T-Shirt',499)">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <img src="https://placehold.co/300x200?text=Shirt"
                 alt="Shirt">
            <h3>Casual Shirt</h3>
            <p>Stylish casual wear.</p>
            <p class="price">₹799</p>
            <button onclick="viewDetails('Casual Shirt',799,
            'Stylish shirt suitable for casual occasions.')">
                View Details
            </button>
            <button onclick="addToCart('Casual Shirt',799)">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <img src="https://placehold.co/300x200?text=Jeans"
                 alt="Jeans">
            <h3>Blue Jeans</h3>
            <p>Modern denim jeans.</p>
            <p class="price">₹999</p>
            <button onclick="viewDetails('Blue Jeans',999,
            'Modern denim jeans with comfortable fitting.')">
                View Details
            </button>
            <button onclick="addToCart('Blue Jeans',999)">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <img src="https://placehold.co/300x200?text=Dress"
                 alt="Dress">
            <h3>Women's Dress</h3>
            <p>Beautiful everyday dress.</p>
            <p class="price">₹899</p>
            <button onclick="viewDetails('Womens Dress',899,
            'Beautiful dress for everyday occasions.')">
                View Details
            </button>
            <button onclick="addToCart('Womens Dress',899)">
                Add to Cart
            </button>
        </div>

    </div>
</section>

<!-- PRODUCT DETAILS -->

<section class="section hidden" id="details">
    <h2>Product Details</h2>
    <div class="details-box">
        <h3 id="detailName"></h3>
        <p id="detailDescription"></p>
        <h3 id="detailPrice" class="price"></h3>
        <button onclick="addDetailProduct()">Add to Cart</button>
        <button onclick="closeDetails()">Close</button>
    </div>
</section>

<!-- SHOPPING CART -->

<section class="section" id="cart">
    <h2>My Shopping Cart</h2>

    <div class="cart-box">
        <div id="cartItems">
            Your cart is empty.
        </div>

        <h3 id="total" style="margin-top:20px;">
            Total: ₹0
        </h3>
    </div>
</section>

<!-- LOGIN AND REGISTRATION -->

<section class="section" id="account">
    <h2>Login and Registration</h2>

    <div class="form-box">
        <h3>New User Registration</h3>

        <form onsubmit="registerUser(event)">
            <input type="text" id="regName"
                   placeholder="Enter Your Name" required>

            <input type="email" id="regEmail"
                   placeholder="Enter Your Email" required>

            <input type="password" id="regPassword"
                   placeholder="Create Password" required>

            <button type="submit">Register</button>
        </form>
    </div>

    <div class="form-box">
        <h3>User Login</h3>

        <form onsubmit="loginUser(event)">
            <input type="email" id="loginEmail"
                   placeholder="Enter Your Email" required>

            <input type="password" id="loginPassword"
                   placeholder="Enter Your Password" required>

            <button type="submit">Login</button>
        </form>
    </div>

    <p id="accountMessage" class="message"></p>
</section>

<!-- CHECKOUT -->

<section class="section" id="checkout">
    <h2>Checkout</h2>

    <div class="form-box">
        <form onsubmit="placeOrder(event)">

            <input type="text" id="customerName"
                   placeholder="Customer Name" required>

            <input type="tel" id="phone"
                   placeholder="Phone Number" required>

            <textarea id="address"
                      placeholder="Delivery Address"
                      required></textarea>

            <h3>Payment Method</h3>

            <select id="payment"
                    style="width:100%;padding:12px;margin:10px 0;">
                <option value="Cash on Delivery">
                    Cash on Delivery
                </option>
                <option value="UPI Demo">
                    UPI Demo
                </option>
            </select>

            <h3 id="checkoutTotal">Order Total: ₹0</h3>

            <button type="submit">Place Order</button>
        </form>
    </div>
</section>

<!-- ORDER CONFIRMATION -->

<section class="section hidden" id="confirmation">
    <div class="form-box">
        <h2>Order Confirmed!</h2>
        <p id="orderMessage" class="message"></p>
        <p>Thank you for shopping with us.</p>
        <button onclick="newShopping()">Continue Shopping</button>
    </div>
</section>

<footer>
    <h3>My Shopping Store</h3>
    <p>© 2026 My Shopping Store. All Rights Reserved.</p>
    <p>Thank You for Visiting!</p>
</footer>

<script>

    let cart = [];
    let selectedProduct = {};
    let registeredUser = null;
    let loggedIn = false;
    let orderNumber = 1001;

    // PRODUCT DETAILS

    function viewDetails(name, price, description) {

        selectedProduct = {
            name: name,
            price: price
        };

        document.getElementById("detailName").innerText = name;
        document.getElementById("detailDescription").innerText = description;
        document.getElementById("detailPrice").innerText = "₹" + price;

        document.getElementById("details").classList.remove("hidden");

        document.getElementById("details").scrollIntoView();
    }

    function closeDetails() {
        document.getElementById("details").classList.add("hidden");
    }

    function addDetailProduct() {
        addToCart(selectedProduct.name, selectedProduct.price);
    }

    // ADD TO CART

    function addToCart(name, price) {

        let item = cart.find(product => product.name === name);

        if (item) {
            item.quantity++;
        } else {
            cart.push({
                name: name,
                price: price,
                quantity: 1
            });
        }

        displayCart();
        alert(name + " added to cart!");
    }

    // DISPLAY CART

    function displayCart() {

        let cartItems = document.getElementById("cartItems");
        let total = 0;
        let count = 0;

        cartItems.innerHTML = "";

        if (cart.length === 0) {
            cartItems.innerHTML = "Your cart is empty.";
        }

        cart.forEach(function(item, index) {

            total += item.price * item.quantity;
            count += item.quantity;

            cartItems.innerHTML += `
                <div class="cart-item">
                    <span>
                        ${item.name} - ₹${item.price}
                    </span>

                    <span>
                        <button onclick="changeQuantity(${index},-1)">-</button>
                        ${item.quantity}
                        <button onclick="changeQuantity(${index},1)">+</button>
                    </span>

                    <button onclick="removeItem(${index})">
                        Remove
                    </button>
                </div>
            `;
        });

        document.getElementById("total").innerText =
            "Total: ₹" + total;

        document.getElementById("cartCount").innerText = count;

        document.getElementById("checkoutTotal").innerText =
            "Order Total: ₹" + total;
    }

    // CHANGE QUANTITY

    function changeQuantity(index, amount) {

        cart[index].quantity += amount;

        if (cart[index].quantity <= 0) {
            cart.splice(index, 1);
        }

        displayCart();
    }

    // REMOVE PRODUCT

    function removeItem(index) {
        cart.splice(index, 1);
        displayCart();
    }

    // USER REGISTRATION

    function registerUser(event) {

        event.preventDefault();

        registeredUser = {
            name: document.getElementById("regName").value,
            email: document.getElementById("regEmail").value,
            password: document.getElementById("regPassword").value
        };

        document.getElementById("accountMessage").innerText =
            "Registration Successful! Please Login.";

    }

    // USER LOGIN

    function loginUser(event) {

        event.preventDefault();

        let email = document.getElementById("loginEmail").value;
        let password = document.getElementById("loginPassword").value;

        if (registeredUser &&
            email === registeredUser.email &&
            password === registeredUser.password) {

            loggedIn = true;

            document.getElementById("accountMessage").innerText =
                "Welcome " + registeredUser.name + "! Login Successful.";

        } else {

            document.getElementById("accountMessage").innerText =
                "Invalid Email or Password. Register first.";

        }
    }

    // PLACE ORDER

    function placeOrder(event) {

        event.preventDefault();

        if (cart.length === 0) {
            alert("Please add products to your cart first.");
            return;
        }

        let name = document.getElementById("customerName").value;
        let total = cart.reduce(function(sum, item) {
            return sum + item.price * item.quantity;
        }, 0);

        document.getElementById("orderMessage").innerText =
            "Order No: " + orderNumber +
            " | Customer: " + name +
            " | Total: ₹" + total;

        orderNumber++;

        document.getElementById("confirmation").classList.remove("hidden");

        document.getElementById("confirmation").scrollIntoView();

        cart = [];
        displayCart();
    }

    // CONTINUE SHOPPING

    function newShopping() {

        document.getElementById("confirmation").classList.add("hidden");

        document.getElementById("products").scrollIntoView();

    }

    displayCart();

</script>

</body>
</html>