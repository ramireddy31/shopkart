# ShopKart

A full-stack e-commerce web app: customer accounts, product catalog with search and filters, wishlist, cart, checkout with Razorpay payments, and order history.

**Live demo:** https://shopkart-olive.vercel.app

## Features

- **Authentication:** register, login, logout, change password. JWTs are stored in HttpOnly cookies and passwords are hashed with bcrypt.
- **Product catalog:** search, category filter, price sorting, and product detail pages with loading, empty and error states.
- **Wishlist:** add, remove, toggle and count. Duplicate saves return `409 Conflict`, and the user is always taken from the JWT, never from the request body.
- **Cart:** add items, update quantities, remove items.
- **Checkout and orders:** Razorpay payment order creation and verification, order confirmation page, order history.

## Tech stack

| Layer | Technology |
|:---|:---|
| Frontend | React 19, React Router, Axios, Tailwind CSS v4, Vite |
| Backend | Node.js, Express 5, Mongoose |
| Database | MongoDB |
| Auth | JWT in HttpOnly cookies, bcrypt |
| Payments | Razorpay |
| Deployment | Vercel |

## API overview

| Prefix | Endpoints |
|:---|:---|
| `/customers` | `POST /register`, `POST /login`, `GET /me`, `POST /logout`, `PATCH /change-password` |
| `/products` | `GET /`, `GET /:id`, `POST /` |
| `/wishlist` | `GET /`, `GET /count`, `POST /:productId`, `PATCH /:productId/toggle`, `DELETE /:productId` |
| `/cart` | `GET /`, `POST /:productId`, `PATCH /:productId`, `DELETE /:productId` |
| `/orders` | `GET /`, `GET /:id`, `POST /create-payment-order`, `POST /verify-payment` |

Wishlist, cart and order routes require authentication. Postman collections are included in the repo root.

## Project structure

```text
shopkart/
├── backend/
│   ├── controllers/   # customer, product, wishlist, cart, order
│   ├── middlewares/   # auth.middleware.js
│   ├── models/        # customer, product, order
│   ├── routes/
│   ├── utils/
│   ├── seed.js        # sample product data
│   ├── test.js        # integration tests
│   └── index.js
└── frontend/
    └── src/
        ├── components/  # Navbar, ProductCard, WishlistCard, SearchBar
        ├── pages/       # Home, Products, ProductDetails, Wishlist, Cart, Checkout, Orders, ...
        └── services/    # api.js
```

## Running locally

Requirements: Node.js 18+ and a running MongoDB instance.

1. Install dependencies:
   ```bash
   npm install --prefix backend
   npm install --prefix frontend
   ```
2. Create `backend/.env`:
   ```text
   MONGO_URI=mongodb://127.0.0.1:27017/shopkart
   JWT_SECRET=change-me
   RAZORPAY_KEY_ID=your_test_key_id
   RAZORPAY_KEY_SECRET=your_test_key_secret
   ```
3. Seed the product catalog:
   ```bash
   npm run seed
   ```
4. Start the backend (port 5000) and the frontend (port 5173) in two terminals:
   ```bash
   npm run dev:backend
   npm run dev:frontend
   ```
5. Open http://localhost:5173/products

Run the backend tests with `npm test`.

## Design notes

- **Referencing over embedding:** wishlists store product `ObjectId`s (`ref: "Product"`) and use `populate()`, so price and stock changes show up everywhere without stale copies.
- **No client-supplied user IDs:** protected routes read the user from the verified JWT (`req.user._id`), which avoids insecure direct object reference bugs.
- **Cross-origin cookies in production:** CORS and cookie settings are configured so the Vercel frontend and the API can share an authenticated session.
