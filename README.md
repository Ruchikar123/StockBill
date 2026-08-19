# StockBill — Stock Management & Billing System

A complete, self-contained dynamic web app for managing inventory and generating bills/invoices. Built with a Node.js + Express backend and a vanilla HTML/CSS/JS frontend — no external database server required.

## Features

- **Authentication** — cookie/JWT-based login, password change
- **Product & stock management** — add/edit/delete products, categories, units, cost & selling price, low-stock thresholds
- **Stock in/out tracking** — every adjustment (restock, sale, damage, manual) is logged with a timestamped history per product
- **Billing / POS screen** — search products, build a cart, apply discount % and tax %, capture customer details and payment method, and generate an invoice in one click (stock is deducted automatically and atomically)
- **Printable invoices** — a receipt-styled invoice for every bill, ready to print
- **Bill history** — search past bills by number/customer/phone, filter by date range, reopen and reprint any invoice
- **Dashboard** — today's sales, 30-day sales, inventory value, low/out-of-stock alerts, best sellers, recent bills

## Requirements

- [Node.js](https://nodejs.org) v18 or later (no other software needed — data is stored in a local JSON file, not a separate database server)

## Setup

```bash
npm install
npm start
```

Then open **http://localhost:3000** in your browser.

### Default login

```
Username: admin
Password: admin123
```

Change this password from the app after logging in (or edit `data/db.json` directly), especially before using this in production.

## How data is stored

All data (users, products, stock transactions, bills) lives in `data/db.json`, created automatically on first run with a few sample products. This keeps the app dependency-free and easy to run anywhere. To reset the app to a clean state, stop the server and delete `data/db.json` — it will be recreated with sample data on the next start.

> For a larger, multi-user deployment you would typically swap `src/db.js` for a real database (PostgreSQL/MySQL/MongoDB), but the JSON store works well for a single shop/single machine setup and keeps this project runnable with zero external services.

## Project structure

```
stock-billing-app/
├── server.js                 # Express app entry point
├── src/
│   ├── db.js                 # JSON file data layer
│   ├── auth.js                # JWT helpers + auth middleware
│   └── routes/
│       ├── auth.routes.js     # login/logout/session
│       ├── products.routes.js # product CRUD + stock adjustments
│       ├── bills.routes.js    # bill/invoice creation & lookup
│       └── dashboard.routes.js# stats for the dashboard
├── public/                   # frontend (static, served by Express)
│   ├── index.html            # login page
│   ├── dashboard.html
│   ├── products.html
│   ├── billing.html
│   ├── bills.html
│   ├── css/style.css
│   └── js/                   # api.js, shell.js + one script per page
└── data/db.json               # auto-created data store
```

## API overview

All `/api/*` routes except `/api/auth/login` require a valid session (cookie set on login).

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Log in, sets session cookie |
| POST | `/api/auth/logout` | Clear session |
| GET | `/api/auth/me` | Current logged-in user |
| POST | `/api/auth/change-password` | Change password |
| GET | `/api/products` | List/search/filter products |
| POST | `/api/products` | Add a product |
| PUT | `/api/products/:id` | Edit a product |
| DELETE | `/api/products/:id` | Delete a product |
| POST | `/api/products/:id/stock` | Stock in/out adjustment |
| GET | `/api/products/:id/transactions` | Stock movement history |
| GET | `/api/bills` | List/search bills |
| POST | `/api/bills` | Generate a new bill (deducts stock) |
| GET | `/api/bills/:id` | Bill detail with line items |
| GET | `/api/dashboard/stats` | Dashboard summary numbers |
| GET | `/api/dashboard/sales-by-day` | Daily sales series |

## Notes for going to production

- Set a strong `JWT_SECRET` environment variable (`JWT_SECRET=your-long-random-value npm start`)
- Serve behind HTTPS and set `cookie.secure = true` in `src/auth.js`/`auth.routes.js`
- Swap the JSON file store for a proper database if you expect concurrent multi-device usage at scale
- Add role-based restrictions if you introduce non-admin staff accounts
