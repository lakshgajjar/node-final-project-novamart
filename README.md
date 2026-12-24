[NovaMart-README.md](https://github.com/user-attachments/files/36798160/NovaMart-README.md)
# NovaMart – Modern E-Commerce Store

NovaMart is a full-stack e-commerce web application with a refreshed storefront, customer authentication, product and category browsing, shopping cart, and an admin catalog management area.

The project uses a React + Vite frontend and a Node.js + Express + MongoDB backend. The storefront has been rebranded from ShopHub to **NovaMart** with a clean navy, orange, and white visual theme.

---

## Table of Contents

- [Project Preview](#project-preview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Run the Project](#run-the-project)
- [Admin Account Setup](#admin-account-setup)
- [API Routes](#api-routes)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Notes](#notes)

---

## Project Preview

**Project name:** NovaMart  
**Tagline:** Everyday, Elevated  
**Frontend:** `http://localhost:5173`  
**Backend:** `http://localhost:5000`

NovaMart provides a responsive shopping experience where customers can explore products, create an account, sign in, and manage their cart. Administrators can sign in to manage product categories and products.

## Features

### Customer Features
- Customer registration and login.
- Password hashing using bcrypt.
- JWT-based authentication.
- View available product categories.
- Browse products and product details.
- Add products to the shopping cart.
- Update product quantities in the cart.
- Remove individual cart items or clear the cart.
- View the customer profile through a protected API.

### Admin Features
- Separate admin login.
- Protected admin profile.
- Admin dashboard for catalog management.
- Create, update, and delete product categories.
- Create, update, and delete products.
- Manage product name, category, price, stock, description, and image URL.

### UI Improvements
- NovaMart branding and logo.
- Modern navy and orange color palette.
- Redesigned homepage hero section.
- Updated navigation bar and footer.
- Refreshed category and product presentation.
- Updated browser title and favicon.
- Responsive layout for different screen sizes.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript |
| Styling / UI | Tailwind CSS, Flowbite React |
| Routing | React Router |
| API Requests | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token (JWT) |
| Password Security | bcrypt |
| Environment Configuration | dotenv |

## Project Structure

```text
NovaMart/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── adminController.js
│   │   ├── authController.js
│   │   ├── cartController.js
│   │   ├── categoryController.js
│   │   └── productController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── Admin.js
│   │   ├── Cart.js
│   │   ├── Category.js
│   │   ├── Product.js
│   │   └── User.js
│   ├── routes/
│   │   ├── adminRoutes.js
│   │   ├── authRoutes.js
│   │   ├── cartRoutes.js
│   │   ├── categoryRoutes.js
│   │   └── productRoutes.js
│   ├── .env                 # Create this file locally
│   ├── package.json
│   ├── seedAdmin.js
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── forms/
│   │   │   ├── layout/
│   │   │   └── product/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   └── index.css
│   ├── .env                 # Create this file locally
│   └── package.json
│
├── docs/
│   └── screenshots/
└── README.md
```

## Requirements

Install the following before running the project:

- Node.js (LTS version recommended).
- npm (comes with Node.js).
- MongoDB Community Server running locally, or a MongoDB Atlas cluster.
- Visual Studio Code (recommended).
- A modern web browser.

Check Node.js and npm:

```bash
node -v
npm -v
```

## Installation and Setup

### 1. Extract the project

Extract the ZIP file and open the project folder in Visual Studio Code.

The project has two separate applications:

- `backend` – Express API and MongoDB connection.
- `frontend` – React user interface.

### 2. Install backend dependencies

Open a terminal in VS Code:

```bash
cd backend
npm install
```

### 3. Configure the backend environment

Inside the `backend` folder, create a file named `.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/novamart
JWT_SECRET=replace_this_with_a_long_random_secret
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5173

ADMIN_NAME=Store Admin
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=ChangeThisPassword123!
```

**MongoDB Atlas users:** Replace `MONGO_URI` with the connection string copied from your Atlas cluster. Replace the username and password with your database user credentials. If the password contains special characters, URL-encode them.

Do not upload your real `.env` file or share database passwords and JWT secrets publicly.

### 4. Install frontend dependencies

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` folder:

```env
VITE_API_URL=http://localhost:5000/api
```

The frontend API URL must point to the port used by the backend. The backend defaults to port `5000`.

## Run the Project

### 1. Start MongoDB

If you are using MongoDB Community Server, make sure the MongoDB service is running.

On Windows PowerShell (run as Administrator if required):

```powershell
Start-Service MongoDB
```

If you are using MongoDB Atlas, make sure your cluster is available and your current IP address is allowed in Atlas Network Access.

### 2. Start the backend

In the first terminal:

```bash
cd backend
npm start
```

Expected output when the database connection succeeds:

```text
MongoDB Connected: 127.0.0.1
Server running on port 5000
```

The database host shown in the first line may be different when using MongoDB Atlas.

You can check the backend health endpoint in your browser:

```text
http://localhost:5000/api/health
```

A successful response contains `"status": "ok"`.

### 3. Start the frontend

In the second terminal:

```bash
cd frontend
npm run dev
```

Open the local URL printed by Vite, normally:

```text
http://localhost:5173
```

Keep both terminal windows running while using the website.

## Admin Account Setup

The backend includes an admin seeding script.

1. Add `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` to `backend/.env`.
2. Make sure MongoDB is running and `MONGO_URI` is correct.
3. Open a terminal in the `backend` folder.
4. Run:

```bash
npm run seed:admin
```

The script creates the admin account if it does not already exist. If the account already exists, it reports that instead of creating a duplicate.

Open the admin login page from the website using the **Admin** link in the footer, or navigate to the admin login route configured by the frontend.

Use the email and password configured in the backend `.env` file.

> For security, change the sample admin password before using the project outside local development.

## API Routes

All API routes use this base URL:

```text
http://localhost:5000/api
```

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/health` | Check API status | Public |
| POST | `/auth/register` | Register customer | Public |
| POST | `/auth/login` | Customer login | Public |
| GET | `/auth/profile` | Get customer profile | Customer token |
| POST | `/admin/login` | Admin login | Public |
| GET | `/admin/profile` | Get admin profile | Admin token |
| GET | `/categories` | Get all categories | Public |
| GET | `/categories/:id` | Get one category | Public |
| POST | `/categories` | Create category | Admin token |
| PUT | `/categories/:id` | Update category | Admin token |
| DELETE | `/categories/:id` | Delete category | Admin token |
| GET | `/products` | Get products | Public |
| GET | `/products/:id` | Get one product | Public |
| GET | `/products/category/:categoryId` | Get products by category | Public |
| POST | `/products` | Create product | Admin token |
| PUT | `/products/:id` | Update product | Admin token |
| DELETE | `/products/:id` | Delete product | Admin token |
| GET | `/cart` | Get customer cart | Customer token |
| POST | `/cart/items` | Add item to cart | Customer token |
| PATCH | `/cart/items/:itemId` | Update cart item quantity | Customer token |
| DELETE | `/cart/items/:itemId` | Remove cart item | Customer token |
| DELETE | `/cart` | Clear cart | Customer token |

For protected routes, send the relevant JWT in the request header:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

Customer and admin tokens are handled separately by the frontend.

## Screenshots

The following screenshots show the NovaMart storefront, admin area, login screen, and shopping cart.

### 1. Homepage – Storefront

<img width="1912" height="947" alt="Screenshot 2026-12-24 132052" src="https://github.com/user-attachments/assets/c3efcb8d-aa7e-41e8-996b-fd5053dd86bb" />

### 2. Homepage – Desktop Layout

<img width="1915" height="962" alt="Screenshot 2026-12-24 132126" src="https://github.com/user-attachments/assets/6bdfcf09-f305-4ac5-8c51-fa33d5dce274" />

### 3. Admin Dashboard – Category and Product Management

<img width="1850" height="970" alt="Screenshot 2026-12-24 132142" src="https://github.com/user-attachments/assets/04772b50-5a22-4a94-bd8f-1be0103dd7b8" />

### 4. Admin Login

<img width="1745" height="945" alt="Screenshot 2026-12-24 132218" src="https://github.com/user-attachments/assets/6f308979-228d-4889-a1b4-944d5e9afadb" />

### 5. Shopping Cart – Empty State

<img width="1752" height="922" alt="Screenshot 2026-12-24 132234" src="https://github.com/user-attachments/assets/88228e6b-61d6-4714-9670-846367e5216d" />

### 6. Homepage – Full Page View

<img width="1462" height="967" alt="Screenshot 2026-12-24 132259" src="https://github.com/user-attachments/assets/12faaa90-e9b9-4d9c-992a-bd081ebe3fb3" />

## Troubleshooting

### MongoDB error: `ECONNREFUSED 127.0.0.1:27017`

MongoDB is not accepting a local connection.

- Check that MongoDB Community Server is installed.
- Start the MongoDB Windows service.
- Verify that `MONGO_URI` is correct.
- If using Atlas, use the Atlas connection string instead of the local URI.

### MongoDB error: `ENOTFOUND`

The hostname in the MongoDB connection string could not be resolved.

- Re-copy the connection string from MongoDB Atlas.
- Check that the cluster hostname is spelled correctly.
- Check your internet connection and DNS settings.
- Confirm that the Atlas cluster exists and is available.

### Frontend cannot connect to backend

- Confirm that the backend is running on port `5000`.
- Confirm that `frontend/.env` contains `VITE_API_URL=http://localhost:5000/api`.
- Restart the Vite server after changing the frontend `.env` file.
- Check the browser console and backend terminal for errors.

### Product image is not displaying

- Use a direct, publicly accessible image URL.
- Open the image URL in a new browser tab to confirm it loads.
- Do not use a Google Images search-result page URL.
- Check that the image host permits external display and that the URL uses HTTPS when available.

### Port is already in use

If port `5000` is already occupied, stop the other process or choose another backend port. If you change the backend port, update `VITE_API_URL` in `frontend/.env` to match it, then restart both applications.

## Notes

- This project contains separate frontend and backend applications; install dependencies in both folders.
- The backend API and MongoDB must be running for live catalog, account, cart, and admin data.
- Product and category image URLs must be publicly accessible.
- Keep environment files and credentials private.
- The README screenshots are stored in `docs/screenshots/`.
- The UI refresh changes branding and presentation; it is not a replacement for production security review.

---
