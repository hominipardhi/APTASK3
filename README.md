# APTASK3
Here is a **simple working code example** that demonstrates **advanced CSS + JavaScript** for an **interactive, responsive site** ✅

---

## ✅ Example: Interactive Responsive Card (HTML + CSS + JS)

### 📄 **index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Site</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="card">
        <h2>Web Development</h2>
        <p id="text">Click the button to interact</p>
        <button onclick="changeText()">Click Me</button>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

---

### 🎨 **style.css**

```css
* {
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background: linear-gradient(135deg, #667eea, #764ba2);
}

.card {
    background: #fff;
    padding: 20px;
    width: 300px;
    text-align: center;
    border-radius: 10px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    transition: transform 0.3s;
}

.card:hover {
    transform: scale(1.05);
}

button {
    margin-top: 15px;
    padding: 10px 15px;
    border: none;
    background: #667eea;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #764ba2;
}

/* Responsive */
@media (max-width: 500px) {
    .card {
        width: 90%;
    }
}
```

---

### ⚙️ **script.js**

```javascript
function changeText() {
    document.getElementById("text").innerText =
        "Advanced CSS & JavaScript skills gained!";
}
```

---

### ✅ What This Demonstrates

✔ Responsive design (media queries)
✔ CSS transitions & hover effects
✔ JavaScript DOM manipulation
✔ Interactive UI behavior

---

If you want:

* 🔹 **More advanced JS (DOM, events, API)**
* 🔹 **Project-based example**
* 🔹 **Internship-level mini project**

Just tell me 👍
