# Yuvenzo Demo

E-commerce website, billing/POS system and admin panel for a multi-shop retail business — one shared database, separate frontends.

**Live demo:** http://yuvenzodemo.free.nf

> ⚠️ This is a demo version. Do not use real customer or payment data.

---

## Overview

| Module | Who uses it | Purpose |
|---|---|---|
| E-commerce website | Customers | Browse products, place orders online |
| POS / Billing | Shop staff | Sell in-store, print invoices, scan barcodes |
| Admin / Owner panel | Owner, admin | Manage products, stock, orders, staff, reports |

All three modules read and write the **same database**, so stock and sales stay in sync across shops and the website.

---

## Features

### 🛒 E-commerce website
- Product catalog with categories and search
- Cart and checkout
- Cash on Delivery (COD) — can be switched on/off by admin
- Delivery-charge advance payment — can be switched on/off by admin
- Manual payment via bKash / Nagad: customer submits the transaction ID, admin verifies and approves before packing and shipping
- Order status tracking

### 🧾 Billing / POS
- Fast billing screen for shop counters
- Barcode scanner support
- Invoice printing
- Separate login and panel for each staff member
- Works per shop (Shop A, Shop B, …)

### 📦 Stock management
- Real-time stock updates on every sale (online or in-store)
- Stock tracking per shop location
- Low-stock visibility for the owner

### 🛠 Admin / Owner panel
- Live sales dashboard
- Product, category, order and customer management
- Staff accounts and role-based access (owner / admin / staff)
- Activity log — records which shop and which staff member did what
- Payment settings (COD toggle, delivery advance toggle, payment verification)

---

## Architecture

```
          ┌──────────────┐
          │   Database   │  (single, shared)
          └──────┬───────┘
     ┌───────────┼────────────┐
┌────▼────┐ ┌────▼────┐ ┌─────▼─────┐
│ Website │ │   POS   │ │   Admin   │
│ (store) │ │ (staff) │ │  (owner)  │
└─────────┘ └─────────┘ └───────────┘
```

---

## Tech Stack

> Fill in what you actually use.

- Frontend: `[e.g. HTML/CSS/JS, React]`
- Backend: `[e.g. PHP, Node.js]`
- Database: `[e.g. MySQL]`
- Hosting: free.nf (demo)

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Configure the database
#    Import the SQL file and update the credentials in the config file

# 3. Run / upload to your server
```

---

## Demo Credentials

> Add only demo accounts here — never real passwords.

| Role | Username | Password |
|---|---|---|
| Admin | `...` | `...` |
| Staff | `...` | `...` |

---

## Roadmap

- [ ] Online payment gateway integration
- [ ] SMS / email order notifications
- [ ] Sales and profit reports (daily / monthly)
- [ ] Mobile-friendly POS

---

## License

`[MIT / Proprietary — choose one]`

## Author

`[S.M TAHASIN]` — `[+8801817778736]`
