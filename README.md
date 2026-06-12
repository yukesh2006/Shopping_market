# AURA | Premium Responsive E-Commerce Marketplace

Aura is a high-fidelity, responsive e-commerce web application modeled after modern marketplaces like Amazon and Flipkart. Built with a modular Single Page Application (SPA) architecture on the frontend (Vanilla HTML/CSS/JS with ES modules) and a lightweight Node.js/Express backend with a built-in JSON file-based database engine that runs instantly with zero extra environment configuration.

---

## Key Features

1. **Elegant Single Page Architecture**: Smooth transitions without page reloads, using native browser Hash-routing.
2. **Midnight Carbon Dark Mode**: Synced theme controls toggled via header button and cached in `localStorage`.
3. **Database Seeding**: Checks on startup and seeds from the `DummyJSON` API or uses an offline fallback dataset.
4. **Infinite Scroll Pagination**: Automatically loads products as the user scrolls, incorporating skeleton loaders.
5. **Interactive Payment Card**: Multi-step checkout with address saving and a flipping credit card mockup on CVV focus.
6. **Robust Admin Panel**: Key metric analytics, full Product catalog CRUD operations (via overlays), order status updates, and user directory lists.
7. **Coupon Checks**: Input `AURA40` to get a 40% discount on order subtotal sums.
8. **Toast Notifications Portal**: Success/warning/error slide-in notifications.

---

## Directory Structure

```
y:/teja/
├── package.json          # Dependency managers & startup scripts
├── README.md             # Project documentation
├── .gitignore            # Exclude node_modules and data files
├── database/
│   ├── db.js             # Local file-based JSON DB engine
│   └── data/             # Persistent JSON tables (auto-created)
├── server/
│   ├── server.js         # Express app entry point
│   ├── middleware/
│   │   └── auth.js       # JWT authorization check
│   └── routes/
│       ├── auth.js       # Register, Login, address, wishlist APIs
│       ├── products.js   # Product query, detail, reviews & CRUD
│       └── orders.js     # Checkout, order states, admin metrics
└── client/
    ├── index.html        # Main SPA frame scaffold
    ├── css/
    │   └── style.css     # CSS Variables (theme switching), layouts
    └── js/
        ├── api.js        # Ajax Fetch API interface
        ├── components.js # Toasts, stars render, skeleton templates
        ├── app.js        # Global state and Hash-router
        └── pages/
            ├── home.js            # Hero sliders, banners, featured grids
            ├── products.js        # Product catalogs, filter sliders
            ├── product-details.js # Image thumbnails, reviews tab forms
            ├── cart.js            # Cart calculations, coupon triggers
            ├── checkout.js        # Accordion checkout, card mockups
            ├── profile.js         # Tabbed profile dashboards, orders
            ├── admin.js           # Analytics metrics, CRUD overlays
            └── auth.js            # Dynamic credentials sheets
```

---

## Server API Endpoints

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| **POST** | `/api/auth/signup` | Register new user profile | No |
| **POST** | `/api/auth/login` | Verify credentials & get JWT token | No |
| **GET** | `/api/auth/profile` | Retrieve current user profile details | Yes |
| **PUT** | `/api/auth/profile/address` | Save/modify delivery address list | Yes |
| **POST** | `/api/auth/wishlist` | Add/remove item to wishlist | Yes |
| **GET** | `/api/products` | Query catalog with filters & sorting | No |
| **GET** | `/api/products/:id` | Fetch specific product detail & reviews | No |
| **POST** | `/api/products/:id/reviews` | Submit product customer review | Yes |
| **POST** | `/api/products` | Create a new product (Admin) | Yes (Admin) |
| **PUT** | `/api/products/:id` | Update product details (Admin) | Yes (Admin) |
| **DELETE** | `/api/products/:id` | Remove product from inventory (Admin) | Yes (Admin) |
| **POST** | `/api/orders/checkout` | Deduct stock, verify payment, save order | Yes |
| **GET** | `/api/orders/my-orders` | Fetch orders for the logged-in user | Yes |
| **GET** | `/api/orders` | Fetch all system orders (Admin) | Yes (Admin) |
| **PUT** | `/api/orders/:id/status` | Update order shipping/delivery status (Admin) | Yes (Admin) |
| **GET** | `/api/orders/admin/users` | List registered accounts (Admin) | Yes (Admin) |
| **GET** | `/api/orders/admin/dashboard-stats` | Get overview analytics values (Admin) | Yes (Admin) |
| **GET** | `/api/cart` | Retrieve user cart from server database | Yes |
| **POST** | `/api/cart` | Synchronize client cart items to server | Yes |

---

## Superuser Credentials

The application auto-promotes the first user registered or any user signing up with `admin@example.com` to the **Administrator** role.

- **Admin Account**: `admin@example.com`
- **Admin Password**: `admin123` *(when registering or logging in)*

---

## Installation & Setup

1. **Install Dependencies**:
   ```powershell
   npm install
   ```

2. **Run Server Locally**:
   ```powershell
   npm run dev
   ```

3. **Access Application**:
   Open your browser and navigate to: **[http://localhost:3000](http://localhost:3000)**
