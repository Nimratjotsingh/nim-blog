# 📝 Blog Application — Node.js + Express + EJS

A clean and minimal full-stack **Blog Application** built using **Node.js**, **Express**, **EJS templates**, and **JSON as storage**.  
This project allows users to **create**, **view**, and **delete** blog posts through a sleek dark-themed UI designed for simplicity and readability.

---

## 🌟 Features

### ✔ Create Blog  
Write a title and full blog content through a custom editor-style page.

### ✔ View Blog  
Each blog has a dedicated full-page view with title, date, and formatted content.

### ✔ Delete Blog  
Remove any blog post instantly (with JSON updated in real-time).

### ✔ Dark UI Theme  
Clean and modern interface designed to look professional and minimal.

### ✔ JSON Database  
No external database needed — data is stored inside `blogs.json`.

### ✔ Fully Responsive  
All pages adjust for laptop and mobile screens.

---

## 🛠 Tech Stack

- **Node.js**
- **Express.js**
- **EJS Templating**
- **Vanilla CSS (custom dark theme)**
- **Body-Parser**
- **Method-Override** (optional for DELETE)
- **JSON File System Storage**

---

## 📂 Project Structure
project/
│
├── public/ # CSS, images, JS
├── views/ # EJS templates
│ ├── index.ejs # Home page showing all blogs
│ ├── blog.ejs # Full blog view page
│ ├── create-blog.ejs # Create new blog page
│ └── about.ejs # About page
│
├── views/partials/
│ └── navbar.ejs # Navbar component
│
├── blogs.json # JSON storage file
├── index.js # Express server
└── README.md
---

## 🚀 Getting Started

### 1️⃣ Install dependencies
```bash
npm install


### 2️⃣ Run the server
node index.js

### 3️⃣ Open in browser
Go to:
http://localhost:3000

📌 API / Routes Overview
Method	Route	Description
GET	/	Show all blogs
GET	/create	Blog creation page
POST	/submit	Save blog to JSON
GET	/blog/:id	View single blog
POST	/delete/:id	Delete a blog
GET	/about	About page
🧠 Things I Learned

Routing and rendering pages with Express

Template rendering with EJS

Using JSON as a mini database

File handling with fs

Building and structuring full UI layouts

Delete routes using POST and method-override

Dark theme UI design

Separating partials (navbar, layout, etc.)

👨‍💻 Author

Nimratjot Singh
A developer exploring full-stack JavaScript and backend fundamentals.

🔗 LinkedIn: https://www.linkedin.com/in/nimratjot-singh/

🔗 GitHub: https://github.com/Nimratjotsingh

❤️ Acknowledgment

I designed and developed this project by myself, with a little help from AI for UI ideas and structural refinement.

📜 License
This project is open-source and free to use.