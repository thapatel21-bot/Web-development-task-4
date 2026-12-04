<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio Website</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f4f6f9;
    color: #222;
    line-height: 1.6;
}

header {
    background: #172554;
    color: white;
    padding: 20px;
    text-align: center;
}

nav {
    background: #1e40af;
    padding: 12px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    font-weight: bold;
}

section {
    padding: 40px 20px;
    max-width: 1000px;
    margin: auto;
}

h2 {
    color: #1e40af;
    margin-bottom: 20px;
}

.card {
    background: white;
    padding: 20px;
    margin: 12px 0;
    border-radius: 10px;
    box-shadow: 0 2px 8px #ddd;
}

button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 10px 15px;
    border-radius: 5px;
    cursor: pointer;
    margin: 5px;
}

button:hover {
    background: #172554;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}

footer {
    background: #172554;
    color: white;
    text-align: center;
    padding: 20px;
}

@media(max-width: 600px) {
    nav a {
        display: inline-block;
        margin: 5px;
    }

    section {
        padding: 25px 15px;
    }
}
</style>
</head>

<body>

<header>
    <h1>My Personal Portfolio</h1>
    <p>Web Developer | Student | Programmer</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#todo">To-Do List</a>
    <a href="#products">Products</a>
    <a href="#contact">Contact</a>
</nav>

<!-- ABOUT SECTION -->
<section id="about">
    <h2>About Me</h2>
    <div class="card">
        <h3>Hello, I am a Web Developer!</h3>
        <p>
            I am learning HTML, CSS and JavaScript.
            I enjoy creating responsive and interactive websites.
        </p>
    </div>
</section>

<!-- PROJECT SECTION -->
<section id="projects">
    <h2>My Projects</h2>

    <div class="card">
        <h3>Project 1: Portfolio Website</h3>
        <p>A responsive personal portfolio website.</p>
    </div>

    <div class="card">
        <h3>Project 2: To-Do List</h3>
        <p>A task management app using Local Storage.</p>
    </div>

    <div class="card">
        <h3>Project 3: Product Filter</h3>
        <p>A product page with filtering and sorting features.</p>
    </div>
</section>

<!-- TODO LIST -->
<section id="todo">
    <h2>My To-Do List</h2>

    <div class="card">
        <input type="text" id="taskInput"
        placeholder="Enter your task">

        <button onclick="addTask()">Add Task</button>

        <ul id="taskList"></ul>
    </div>
</section>

<!-- PRODUCT PAGE -->
<section id="products">
    <h2>Product Store</h2>

    <div class="card">
        <select id="categoryFilter" onchange="filterProducts()">
            <option value="all">All Categories</option>
            <option value="Electronics">Electronics</option>
            <option value="Clothing">Clothing</option>
            <option value="Books">Books</option>
        </select>

        <input type="number" id="maxPrice"
        placeholder="Maximum Price"
        oninput="filterProducts()">

        <select id="sortFilter" onchange="filterProducts()">
            <option value="default">Default Sorting</option>
            <option value="low">Price: Low to High</option>
            <option value="high">Price: High to Low</option>
            <option value="rating">Rating: High to Low</option>
        </select>
    </div>

    <div class="product-grid" id="productList"></div>
</section>

<!-- CONTACT SECTION -->
<section id="contact">
    <h2>Contact Me</h2>

    <div class="card">
        <form id="contactForm">
            <input type="text" id="name"
            placeholder="Your Name" required>

            <input type="email" id="email"
            placeholder="Your Email" required>

            <textarea id="message"
            placeholder="Your Message" required></textarea>

            <button type="submit">Send Message</button>
        </form>

        <p id="formMessage"></p>
    </div>
</section>

<footer>
    <p>© 2026 My Portfolio Website | All Rights Reserved</p>
</footer>

<script>

// TODO LIST WITH LOCAL STORAGE

let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}

function displayTasks() {
    const list = document.getElementById("taskList");
    list.innerHTML = "";

    tasks.forEach((task, index) => {
        let li = document.createElement("li");
        li.textContent = task + " ";

        let btn = document.createElement("button");
        btn.textContent = "Delete";

        btn.onclick = function() {
            tasks.splice(index, 1);
            saveTasks();
            displayTasks();
        };

        li.appendChild(btn);
        list.appendChild(li);
    });
}

function addTask() {
    let input = document.getElementById("taskInput");
    let task = input.value.trim();

    if (task === "") {
        alert("Please enter a task!");
        return;
    }

    tasks.push(task);
    saveTasks();
    displayTasks();
    input.value = "";
}

displayTasks();


// PRODUCT FILTER AND SORTING

const products = [
    {name:"Laptop", category:"Electronics", price:45000, rating:4.8},
    {name:"Headphones", category:"Electronics", price:1500, rating:4.5},
    {name:"T-Shirt", category:"Clothing", price:500, rating:4.2},
    {name:"Shoes", category:"Clothing", price:2000, rating:4.7},
    {name:"JavaScript Book", category:"Books", price:700, rating:4.9},
    {name:"HTML Book", category:"Books", price:400, rating:4.3}
];

function filterProducts() {

    let category = document.getElementById("categoryFilter").value;
    let maxPrice = document.getElementById("maxPrice").value;
    let sort = document.getElementById("sortFilter").value;

    let filtered = products.filter(product => {

        let categoryMatch =
            category === "all" || product.category === category;

        let priceMatch =
            maxPrice === "" || product.price <= Number(maxPrice);

        return categoryMatch && priceMatch;
    });

    if (sort === "low") {
        filtered.sort((a,b) => a.price - b.price);
    }

    if (sort === "high") {
        filtered.sort((a,b) => b.price - a.price);
    }

    if (sort === "rating") {
        filtered.sort((a,b) => b.rating - a.rating);
    }

    displayProducts(filtered);
}

function displayProducts(items) {

    const container = document.getElementById("productList");
    container.innerHTML = "";

    if (items.length === 0) {
        container.textContent = "No products found!";
        return;
    }

    items.forEach(product => {

        let div = document.createElement("div");
        div.className = "card";

        div.innerHTML = `
            <h3>${product.name}</h3>
            <p>Category: ${product.category}</p>
            <p>Price: ₹${product.price}</p>
            <p>Rating: ⭐ ${product.rating}</p>
        `;

        container.appendChild(div);
    });
}

filterProducts();


// CONTACT FORM VALIDATION

document.getElementById("contactForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    let name = document.getElementById("name").value.trim();
    let email = document.getElementById("email").value.trim();
    let message = document.getElementById("message").value.trim();

    if (!name || !email || !message) {
        alert("Please fill all fields!");
        return;
    }

    document.getElementById("formMessage").textContent =
        "Thank you! Your message is ready.";

    this.reset();
});

</script>

</body>
</html>
