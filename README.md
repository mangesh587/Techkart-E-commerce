# 🛒 TechKart – E-Commerce Web Application

\<p align="center">   \<b>A Full-Stack E-Commerce Platform Built with React, Node.js, Express and MongoDB.\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black](https://img.shields.io/badge/React-19-61DAFB?logo=react\&logoColor=black)" />   \<img src="[https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white](https://img.shields.io/badge/Vite-8-646CFF?logo=vite\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Express.js-API-000000?logo=express&logoColor=white](https://img.shields.io/badge/Express.js-API-000000?logo=express\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Status-Deployed-success](https://img.shields.io/badge/Status-Deployed-success)" /> \</p>

\<p align="center">
&#x20; \<a href="[https://mangesh587.github.io/Techkart/](https://mangesh587.github.io/Techkart/)">Live Demo\</a> •
&#x20; \<a href="[https://github.com/mangesh587/Techkart](https://github.com/mangesh587/Techkart)">GitHub Repository\</a>
\</p>

---

## 📌 Project Overview

**TechKart** is a full-stack e-commerce web application developed to provide an online shopping experience with product browsing, user authentication, shopping cart management, order placement and administrative product management.

The application is built using React and Vite for the frontend, Node.js and Express.js for backend API development, and MongoDB for database management.

It provides separate experiences for customers and administrators. Customers can browse products, manage their shopping cart, place orders and track their order history. Administrators can manage products, monitor orders and access dashboard statistics.

## 🎯 Project Objectives

- Develop a complete full-stack e-commerce application.
- Implement secure user registration and login.
- Provide product browsing and product details.
- Implement shopping cart and checkout functionality.
- Enable customers to place and track orders.
- Provide an admin dashboard for managing products and orders.
- Integrate frontend and backend through REST APIs.
- Store application data using MongoDB.

---

## ✨ Key Features

### 🛍️ Customer Features

- **User Registration:** Create a new customer account.
- **User Login:** Authenticate users using email and password.
- **Product Browsing:** Explore available products.
- **Product Details:** View individual product information.
- **Shopping Cart:** Add and manage products in the cart.
- **Checkout:** Enter customer details and place orders.
- **My Orders:** View previously placed orders.
- **Order Tracking:** Check order status and updates.

### 🔐 Admin Features

- **Admin Authentication:** Protected admin dashboard access.
- **Product Management:** Add, edit and delete products.
- **Order Management:** View customer orders.
- **Order Status Management:** Update order statuses.
- **Dashboard Statistics:** View administrative statistics and charts.

### ⚙️ Backend Features

- REST API integration using Express.js.
- MongoDB database integration using Mongoose.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Role-based access control for administrators.
- API routes for products, authentication and orders.

---

## 🛠️ Technologies Used

| Technology   | Purpose                          |
| ------------ | -------------------------------- |
| React.js     | Frontend development             |
| Vite         | Frontend build tool              |
| JavaScript   | Application logic                |
| React Router | Client-side navigation           |
| React Icons  | Icons and UI elements            |
| Chart.js     | Dashboard data visualization     |
| Node.js      | Backend runtime                  |
| Express.js   | REST API development             |
| MongoDB      | Database                         |
| Mongoose     | MongoDB object modeling          |
| JWT          | User authentication              |
| bcryptjs     | Password hashing                 |
| CSS3         | Styling and responsive interface |
| Git & GitHub | Version control and hosting      |
| Render       | Backend deployment               |
| GitHub Pages | Frontend deployment              |

---

## 🏗️ System Architecture

TechKart follows a client-server architecture in which the React frontend communicates with the Express backend through REST APIs. The backend handles authentication, application logic and database operations.

### Architecture Diagram

```mermaid
flowchart TD
    A["Customer / Administrator"] --> B["React + Vite Frontend"]
    B --> C["REST API Requests"]
    C --> D["Node.js + Express Backend"]
    D --> E["JWT Authentication"]
    D --> F["Application Routes"]
    F --> G["MongoDB + Mongoose"]
    G --> F
    F --> D
    D --> B
    B --> H["User Interface"]
```

---

## 🔄 Application Workflow

1. Users open the TechKart application.
2. Customers can register or log in to their accounts.
3. Users browse available products and view product details.
4. Customers add products to their shopping cart.
5. Customers proceed to checkout and submit their order.
6. The backend validates the request and stores the order in MongoDB.
7. Customers can view their order history through My Orders.
8. Administrators access the protected dashboard to manage products and orders.
9. Administrators can update order statuses.

---

## 🔐 Authentication and Authorization

TechKart implements JWT-based authentication and role-based access control.

- User passwords are hashed using bcryptjs.
- JWT tokens are generated after successful login.
- Protected routes require valid authentication.
- Administrative operations require administrator authorization.
- Customer and administrator access is handled separately.

---

## 📂 Project Structure

```text
Techkart/
│
├── .github/
│   └── workflows/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar
│   │   │   └── AdminRoute
│   │   │
│   │   ├── pages/
│   │   │   ├── Home
│   │   │   ├── Products
│   │   │   ├── ProductDetails
│   │   │   ├── Cart
│   │   │   ├── Checkout
│   │   │   ├── Login
│   │   │   ├── Register
│   │   │   ├── MyOrders
│   │   │   └── AdminDashboard
│   │   │
│   │   ├── App.jsx
│   │   └── App.css
│   │
│   └── package.json
│
├── backend/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── productRoutes.js
│   │   └── orderRoutes.js
│   │
│   ├── server.js
│   └── package.json
│
└── Images/
```

---

## 🔌 API Endpoints

The backend provides REST API endpoints for authentication, products and order management.

### Authentication APIs

| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| POST   | `/api/auth/register` | Register a customer |
| POST   | `/api/auth/login`    | Authenticate a user |

### Product APIs

| Method | Endpoint            | Description              |
| ------ | ------------------- | ------------------------ |
| GET    | `/api/products`     | Retrieve all products    |
| GET    | `/api/products/:id` | Retrieve product details |
| POST   | `/api/products`     | Add a product (Admin)    |
| PUT    | `/api/products/:id` | Update a product (Admin) |
| DELETE | `/api/products/:id` | Delete a product (Admin) |

### Order APIs

| Method | Endpoint                 | Description                 |
| ------ | ------------------------ | --------------------------- |
| POST   | `/api/orders`            | Create an order             |
| GET    | `/api/orders/my-orders`  | Retrieve customer orders    |
| GET    | `/api/orders`            | Retrieve all orders (Admin) |
| PUT    | `/api/orders/:id/status` | Update order status (Admin) |
| DELETE | `/api/orders/:id`        | Delete an order (Admin)     |

---

## 🚀 Installation and Setup

Follow these steps to run TechKart locally.

### Prerequisites

- Node.js and npm
- MongoDB Atlas account or MongoDB connection
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/mangesh587/Techkart.git
```

### 2. Navigate to the Project

```bash
cd Techkart
```

### 3. Backend Setup

Open a terminal:

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
```

Start the backend:

```bash
npm start
```

The backend will run at:

```text
http://localhost:5000
```

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Configure the frontend API base URL to point to your running backend.

Start the frontend:

```bash
npm run dev
```

Vite will display the local development URL in your terminal, usually:

```text
http://localhost:5173
```

Open the displayed URL in your browser.

---

## 🌐 Live Deployment

| Component   | Platform     | Link                                                        |
| ----------- | ------------ | ----------------------------------------------------------- |
| Frontend    | GitHub Pages | [Open TechKart](https://mangesh587.github.io/Techkart/)     |
| Backend     | Render       | [TechKart Backend](https://techkart-backend1.onrender.com/) |
| Source Code | GitHub       | [View Repository](https://github.com/mangesh587/Techkart)   |

---

## 🔮 Future Enhancements

- Integrate an online payment gateway.
- Add product search, filtering and sorting.
- Implement product reviews and ratings.
- Add wishlist functionality.
- Improve order tracking with detailed status history.
- Add advanced analytics to the admin dashboard.
- Improve mobile responsiveness and user experience.
- Add automated testing for frontend and backend APIs.

---

## 👨‍💻 Author

**Mangesh Kanse**

Full Stack Developer

- **GitHub:** [mangesh587](https://github.com/mangesh587)
- **LinkedIn:** [Mangesh Kanse](https://linkedin.com/in/mangesh1911)
- **Portfolio:** [Personal Portfolio](https://mangesh587.github.io/Portfolio/)

---

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving it a star!
\</p>

\<p align="center">
&#x20; Developed with React, Node.js and MongoDB by Mangesh Kanse.
\</p>
