# 🎂 House of Bakers — Order Management System

A complete React web app for House of Bakers, Guntur. Customers can register, browse the menu, place orders, and track them in real-time. Admins manage orders, set prices, trigger WhatsApp notifications, and export to Excel/CSV.

---

## 🚀 Quick Start (3 commands)

```bash
npm install
npm run dev
# Open http://localhost:5173
```

---

## �️ Database Setup (for Deployment)

The app uses Supabase for data persistence. Without it, data won't persist on deployment.

1. Create a free Supabase account at [supabase.com](https://supabase.com)
2. Create a new project
3. Go to Settings > API to get your Project URL and anon key
4. Copy `.env.example` to `.env` and fill in your keys:
   ```
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```
5. In Supabase Dashboard > SQL Editor, run this to create tables:

```sql
-- Create orders table
CREATE TABLE orders (
  id TEXT PRIMARY KEY,
  item TEXT,
  itemId TEXT,
  weight TEXT,
  eggless BOOLEAN DEFAULT FALSE,
  cakeMessage TEXT,
  deliveryType TEXT,
  specialNotes TEXT,
  customerName TEXT,
  customerEmail TEXT,
  phone TEXT,
  status TEXT DEFAULT 'PENDING',
  price REAL,
  pickupTime TEXT,
  adminNotes TEXT,
  createdAt TIMESTAMPTZ DEFAULT NOW(),
  updatedAt TIMESTAMPTZ DEFAULT NOW()
);

-- Create users table
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  name TEXT,
  email TEXT UNIQUE,
  phone TEXT,
  password TEXT
);

-- Create menu table
CREATE TABLE menu (
  id TEXT PRIMARY KEY,
  name TEXT,
  category TEXT,
  price REAL,
  unit TEXT,
  emoji TEXT,
  available BOOLEAN DEFAULT TRUE
);

-- Insert initial menu data
INSERT INTO menu (id, name, category, price, unit, emoji, available) VALUES
('cake1', 'Chocolate Cake', 'Cakes', 400, '/kg', '🍫', true),
('cake2', 'Vanilla Cake', 'Cakes', 350, '/kg', '🧁', true),
('cookie1', 'Chocolate Chip Cookies', 'Cookies', 150, '/dozen', '🍪', true);
```

6. Enable Row Level Security (RLS) if needed for security
**For Netlify Deployment:**
- In Netlify Dashboard > Site Settings > Environment Variables, add:
  - `VITE_SUPABASE_URL` = your_project_url
  - `VITE_SUPABASE_ANON_KEY` = your_anon_key
---

## �📁 Project Structure

```
house-of-bakers/
├── index.html                  # Entry HTML
├── vite.config.js              # Vite config
├── netlify.toml                # Netlify deploy config (SPA routing)
├── package.json
└── src/
    ├── main.jsx                # React root
    ├── App.jsx                 # Router & layout
    ├── index.css               # Global styles
    ├── context/
    │   └── AppContext.jsx      # Global state (orders, menu, users)
    ├── components/
    │   ├── Header.jsx          # Sticky nav bar
    │   └── UI.jsx              # Reusable components (Btn, Card, Input, etc.)
    ├── data/
    │   └── constants.js        # Menu items, order statuses, options
    ├── utils/
    │   └── helpers.js          # WhatsApp, CSV export, date format
    └── pages/
        ├── HomePage.jsx        # Public landing page
        ├── LoginPage.jsx       # Login
        ├── RegisterPage.jsx    # Register
        ├── CustomerPage.jsx    # Customer: browse menu + place order + track
        ├── AdminOrdersPage.jsx # Admin: manage all orders
        └── AdminMenuPage.jsx   # Admin: add/remove/toggle menu items
```

---

## 👤 Accounts

| Role     | Email                        | Password   |
|----------|------------------------------|------------|
| Admin    | admin@houseofbakers.com      | admin123   |
| Customer | Register a new account       | Your choice|

---

## 🔄 Full Order Flow

```
1. Customer places order
        ↓
2. Admin reviews → sets price → clicks "Send Price to Customer"
        → Customer gets WhatsApp: "Your order HOB-XXXXXX — Price: ₹649"
        ↓
3. Customer pays → Admin clicks "Payment Received — Confirm Order" + sets pickup time
        → Customer gets WhatsApp: "Order confirmed! Pickup at 6:00 PM"
        ↓
4. Admin clicks "Start Preparing"
        ↓
5. Admin clicks "Mark as Prepared — Notify Customer"
        → Customer gets WhatsApp: "Your cake is ready! 🎂"
        ↓
6. Admin clicks "Mark Delivered / Picked Up" → Order closed
        ↓
7. All orders exportable to CSV/Excel anytime
```

---

## ✨ Features

### Customer
- Register & login with name, email, WhatsApp number, password
- Browse full menu organised by category (Cakes, Cookies, Pastries, etc.)
- Place orders with weight, eggless option, cake message, delivery type, notes
- Real-time order tracking with progress bar (6 stages)
- View price, pickup time, and admin notes after confirmation
- WhatsApp notification on order placement

### Admin
- View all orders with search and filter by status
- Set price and send to customer via WhatsApp (one click)
- Mark payment received, set pickup/delivery time, confirm order
- Mark order as preparing, then prepared (notifies customer)
- Mark as delivered/picked up
- Direct WhatsApp message button for each customer
- Export all orders to CSV (opens in Excel)

### Menu Manager (Admin)
- Add new items with name, category, price, unit, emoji, description
- Toggle items Live/Hidden (hidden items don't show to customers)
- Delete items with confirmation
- Supports: Cakes, Cookies, Pastries, Beverages, Specials

---

## 🌐 Deploy to Netlify

### Option A: Drag & Drop (fastest)
```bash
npm run build
# Drag the /dist folder to https://app.netlify.com/drop
```

### Option B: GitHub Auto-Deploy
1. Push this project to a GitHub repo
2. Go to Netlify → "Add new site" → "Import from Git"
3. Select your repo
4. Set: Build command = `npm run build`, Publish directory = `dist`
5. Click Deploy — every push auto-deploys

The `netlify.toml` handles SPA routing (page refresh won't 404).

---

## 🔥 Recommended Next Upgrades

### 1. Firebase (Persistent Database)
Currently orders reset on page reload. Add Firebase Firestore:
```bash
npm install firebase
```
Replace `useState` in `AppContext.jsx` with Firestore listeners.

### 2. WhatsApp Business API
Currently opens WhatsApp manually. For fully automatic messages:
- Sign up at **Twilio** or **360dialog**
- Add a backend (Node.js/Netlify Functions)
- Call the API instead of `wa.me` links

### 3. Email Notifications (EmailJS)
```bash
npm install @emailjs/browser
```
Add EmailJS template calls in `helpers.js` alongside WhatsApp.

### 4. Image Uploads
Use **Cloudinary** or **Firebase Storage** for:
- Customer reference image uploads
- Admin adding real cake photos to menu

### 5. Payment Gateway
Integrate **Razorpay** for in-app payment:
```bash
npm install razorpay
```

---

## 📞 Contact

House of Bakers, Guntur · +91 91777 62379 · Open 10am–10pm daily
