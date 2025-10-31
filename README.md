# Connecting React Frontend to Express API Using Axios

This project demonstrates how to connect a **React frontend** to a **Node.js + Express backend** using **Axios** for HTTP requests.  
It fetches product data from an API and displays it in a styled, user-friendly product list with loading and error handling.

---

## 🚀 Features
- Full-stack setup: **Express API + React frontend**
- REST API endpoint to fetch product list
- Frontend data fetching via **Axios**
- Loading spinner and error retry mechanism
- Organized modular folder structure
- CORS-enabled for frontend-backend communication

---

## 🧠 Learning Objectives
- Understand how to integrate React with Express APIs
- Learn to perform API calls using Axios
- Handle **loading**, **error**, and **success** states in React
- Build a seamless frontend-backend workflow

---

## 🛠️ Tech Stack
- **Frontend:** React, Axios, CSS  
- **Backend:** Node.js, Express.js  
- **Additional Tools:** CORS, dotenv, mongoose (optional)

---

## 📂 Folder Structure
project/
├── server/
│ ├── index.js # Main server file
│ ├── routes/
│ │ └── api.js # Product API routes
│ └── server.js # Alternate backend setup (optional)
└── client/
├── src/
│ ├── components/
│ │ └── ProductList.jsx
│ └── App.jsx
└── public/

---

## ⚙️ Backend Setup

### 1️⃣ Install dependencies
```bash
npm install express cors dotenv mongoose

2️⃣ Run the Express server
node index.js
Server runs on http://localhost:5000

🌐 Frontend Setup
1️⃣ Move into your React project
cd client

2️⃣ Install Axios
npm install axios

3️⃣ Run the React app
npm start
Frontend runs on http://localhost:3000

📡 API Endpoints
Method	Endpoint	Description
GET	/api/products	Get all products
GET	/api/products/:id	Get product by ID

Sample JSON Response:

{
  "success": true,
  "data": [
    { "id": 1, "name": "Laptop", "price": 1200 },
    { "id": 2, "name": "Mouse", "price": 25 }
  ]
}
💻 React Component Example
The React component (ProductList.jsx) fetches data using Axios:

useEffect(() => {
  axios.get("http://localhost:5000/api/products")
    .then(response => setProducts(response.data.data))
    .catch(err => setError(err.message));
}, []);
🧪 Testing the App
Start the Express backend (node index.js)

Start the React frontend (npm start in client/)

Visit http://localhost:3000

You’ll see the product list with live data from your backend.

🧑‍💻 Author
Chirayu Arora
Learning Full Stack Development — React × Express × Node.js