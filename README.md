# 🛍️ E-Commerce Clothing Store

A modern full-stack **E-Commerce Clothing Store** built using the **MERN Stack (MongoDB, Express.js, React.js, and Node.js)**.

The application provides a complete online shopping experience with a customer-facing storefront and an administrative dashboard for managing the platform. It also implements **JWT-based authentication** for secure user access.

## ✨ Features

### 👤 Customer Features

* User registration and login
* JWT-based authentication
* Browse clothing products
* View product details
* Add products to cart
* Manage shopping cart
* Update product quantities
* Responsive user interface
* Smooth navigation and shopping experience

### 🔐 Admin Features

* Dedicated Admin Dashboard
* Secure admin authentication
* Product management
* Manage store data
* Administrative control over the e-commerce platform

### ⚙️ Backend Features

* RESTful API architecture
* MongoDB database integration
* Express.js server
* JWT authentication
* Secure API communication
* Separation of frontend and backend services

## 🧰 Tech Stack

### Frontend

* React.js
* JavaScript
* Styled Components
* React-based UI components

### Backend

* Node.js
* Express.js
* REST APIs
* JWT Authentication

### Database

* MongoDB

## 📁 Project Structure

```text
e-commerce-clothing-shop/
│
├── admin/          # Admin dashboard
│
├── client/         # Customer-facing React application
│
├── server/         # Node.js & Express backend
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

* Node.js
* npm
* MongoDB
* Git

### 1. Clone the Repository

```bash
git clone https://github.com/zeetaengrg/e-commerce-clothing-shop.git
```

### 2. Install Dependencies

Install dependencies for the required application directories:

```bash
cd client
npm install
```

For the backend:

```bash
cd ../server
npm install
```

For the admin application:

```bash
cd ../admin
npm install
```

### 3. Configure Environment Variables

Create the required `.env` file inside the server directory and configure your MongoDB connection and JWT secret according to the application's configuration.

Example:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

> Do not commit `.env` files or private credentials to GitHub.

### 4. Run the Application

Start the backend server:

```bash
cd server
npm start
```

Start the client application:

```bash
cd client
npm start
```

Start the admin dashboard:

```bash
cd admin
npm start
```

The exact available npm scripts may vary depending on the project's current package configuration.

## 🔒 Security

The application uses **JWT-based authentication** to protect authenticated functionality.

For production deployment, additional security practices should be implemented, including:

* Secure environment variables
* HTTPS
* Strong JWT secrets
* Input validation
* Rate limiting
* Secure HTTP headers
* Proper authentication and authorization
* Database access controls

## 🎯 Project Objective

The main objective of this project is to demonstrate the development of a **full-stack e-commerce platform using the MERN stack**, combining a modern React frontend, Node.js/Express backend, MongoDB database, authentication, and administrative functionality.

## 🔮 Future Enhancements

Potential improvements include:

* Online payment gateway
* Product reviews and ratings
* Advanced product search
* Product filtering and sorting
* Order tracking
* Wishlist functionality
* Email notifications
* Image upload and cloud storage
* Advanced admin analytics
* Docker deployment
* Cloud deployment and CI/CD

## 📌 Project Status

The project is a personal MERN-stack e-commerce project and is described by the repository as being in its final stage of development.

## 👨‍💻 Author

**Mahesh Pinjarkar**

Full Stack Developer | Cyber Security Engineer

## 📄 License

Please refer to the repository's license information before redistributing or using this project commercially.
<img width="1913" height="955" alt="Screenshot 2026-08-13 013754" src="https://github.com/user-attachments/assets/dd89a51d-3181-4e1c-99a3-e263cfbd41d5" />
<img width="1912" height="953" alt="Screenshot 2026-08-13 013740" src="https://github.com/user-attachments/assets/b1de39d3-07ef-4dd8-b3b8-5434327cd2bb" />
<img width="1918" height="966" alt="Screenshot 2026-08-13 013710" src="https://github.com/user-attachments/assets/17b4e0e2-6814-4ce6-b1ca-f5664efd3a73" />
<img width="1672" height="897" alt="Screenshot 2026-08-13 013646" src="https://github.com/user-attachments/assets/78305d49-2b7e-4836-97b0-f95323efd176" />
