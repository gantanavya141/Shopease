# 🛍️ ShopEase – Full-Stack E-Commerce Website

A complete online shopping website built with **Node.js, Express and SQLite** and a responsive vanilla-JS frontend.

## Features

**Customers**
- Browse products, search, filter by category, sort by price
- Product detail page with stock info
- Shopping cart (saved in the browser)
- Register / login (JWT authentication, bcrypt-hashed passwords)
- Checkout with shipping details (Cash on Delivery demo)
- Order history

**Admin**
- Add / delete products, update stock
- View all orders and change status (placed → shipped → delivered / cancelled)

**Security & quality**
- Prices are always calculated on the server (the client can't tamper with them)
- Stock is checked and decremented inside a database transaction
- XSS-safe rendering, parameterised SQL queries
- API smoke tests (`npm test`)

## Tech stack

| Layer    | Technology                          |
|----------|-------------------------------------|
| Backend  | Node.js, Express                    |
| Database | SQLite (built into Node.js)             |
| Auth     | JSON Web Tokens, bcryptjs           |
| Frontend | HTML, CSS, vanilla JavaScript (SPA) |

## Getting started

Requires **Node.js 22.13 or newer**.

```bash
git clone https://github.com/<your-username>/shopease.git
cd shopease
npm install
cp .env.example .env     # on Windows: copy .env.example .env
npm start
```

Open **http://localhost:3000**.

The database (`shop.db`) is created and seeded with sample products automatically on first run.

### Admin login
```
Email:    admin@shop.com
Password: admin123
```
Change these in `.env` **before** the first run (or delete `shop.db` and restart).

### Scripts
| Command         | What it does                              |
|-----------------|-------------------------------------------|
| `npm start`     | Start the server                          |
| `npm run dev`   | Start with auto-restart on file changes   |
| `npm run seed`  | Seed sample data (only if DB is empty)    |
| `npm test`      | Run API smoke tests                       |

## Project structure

```
shopease/
├── server/
│   ├── index.js            # Express app entry
│   ├── db.js               # SQLite connection + schema
│   ├── seed.js             # Sample products + admin user
│   ├── smoke-test.js       # End-to-end API tests
│   ├── middleware/auth.js  # JWT helpers
│   └── routes/
│       ├── auth.js         # register / login / me
│       ├── products.js     # list, search, CRUD (admin)
│       └── orders.js       # place order, history, admin status
├── public/
│   ├── index.html
│   ├── style.css
│   └── app.js              # Router + all pages
├── .env.example
└── package.json
```

## API overview

| Method | Endpoint                    | Access  | Description              |
|--------|-----------------------------|---------|--------------------------|
| POST   | `/api/auth/register`        | Public  | Create account           |
| POST   | `/api/auth/login`           | Public  | Log in                   |
| GET    | `/api/products`             | Public  | List (`search`, `category`, `sort`) |
| GET    | `/api/products/:id`         | Public  | Single product           |
| POST   | `/api/products`             | Admin   | Create product           |
| PUT    | `/api/products/:id`         | Admin   | Update product           |
| DELETE | `/api/products/:id`         | Admin   | Delete product           |
| POST   | `/api/orders`               | User    | Place order              |
| GET    | `/api/orders/mine`          | User    | My orders                |
| GET    | `/api/orders`               | Admin   | All orders               |
| PATCH  | `/api/orders/:id/status`    | Admin   | Update order status      |

## Deploying

Works on any Node host (Render, Railway, Fly.io, a VPS). Set `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` as environment variables and use `npm start`. On hosts with ephemeral disks, mount a persistent volume for `shop.db` (set `DB_FILE`) or switch to a hosted database.

## Ideas to extend

- Real payments (Razorpay / Stripe)
- Product image upload, reviews & ratings
- Wishlist, coupons, email notifications
- Migrate frontend to React and DB to PostgreSQL

## License

MIT
