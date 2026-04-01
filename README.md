# Finflow — Finance Dashboard

A personal finance tracking web application built with React, PHP, and MySQL. Tracks income, expenses, budgets, and account balances with INR (₹) currency support.

---

## Tech Stack

| Layer    | Technology |
|----------|------------|
| Frontend | React 18, Vite, React Router, Chart.js, Lucide Icons |
| Backend  | PHP 8+ (REST API) |
| Database | MySQL |
| Hosting  | Hostinger (shared hosting) |

---

## Project Structure

```
finance-dashboard/
├── database.sql                  # Database schema + seed data
├── frontend/                     # React source (local development)
│   ├── src/
│   │   ├── api.js                # All API calls to PHP backend
│   │   ├── utils.js              # INR formatter, date formatter
│   │   ├── App.jsx               # Root component, routing, global context
│   │   ├── index.css             # Global CSS variables and base styles
│   │   ├── components/
│   │   │   ├── Layout.jsx        # Sidebar + topbar shell (shared across all pages)
│   │   │   ├── StatCard.jsx      # Reusable summary stat card
│   │   │   ├── Card.jsx          # Generic white card wrapper
│   │   │   ├── TxTable.jsx       # Transactions table with delete support
│   │   │   └── AddTxModal.jsx    # Add transaction modal form
│   │   └── pages/
│   │       ├── Dashboard.jsx     # Overview: stats, charts, insights, recent transactions
│   │       ├── Transactions.jsx  # Full transaction list with filter + search
│   │       ├── Analytics.jsx     # Bar chart, donut chart, category progress bars
│   │       ├── Accounts.jsx      # Bank account cards + activity
│   │       ├── Budget.jsx        # Monthly budget vs actual spending
│   │       ├── Notifications.jsx # Alert and notification list
│   │       └── Settings.jsx      # Profile, notifications, security, data settings
│   ├── vite.config.js            # Vite config with API proxy for local dev
│   └── package.json
└── hostinger_upload/             # Ready-to-upload files for Hostinger
    ├── index.html                # Compiled React app entry
    ├── .htaccess                 # Apache rewrite rules for React Router
    ├── assets/                   # Compiled JS and CSS bundles
    ├── api/
    │   └── transactions.php      # PHP REST API (GET, POST, DELETE)
    └── includes/
        └── db.php                # MySQL PDO connection
```

---

## Features

### Dashboard
- Total Balance, Income, and Expenses summary cards with trend indicators
- Line chart showing monthly income vs expenses
- Donut chart showing spending breakdown by category
- Smart insights panel (top spending category, transaction count, average expense)
- Recent transactions table with quick link to full list

### Transactions
- Full paginated transaction list
- Filter by All / Income / Expense
- Live search (debounced) across title and notes
- Admin role: Add new transaction via modal, delete existing entries

### Analytics
- Bar chart comparing monthly income vs expenses
- Donut chart for category-wise expense breakdown
- Progress bars showing each category's share of total spending

### Accounts
- Bank account cards (SBI, HDFC, ICICI) with balance display
- Recent account activity table

### Budget Goals
- Predefined monthly limits per category
- Visual progress bars with color coding:
  - Green: under 75%
  - Amber: 75–99%
  - Red: over budget

### Notifications
- Unread/read notification list
- Mark individual or all as read

### Settings
- Profile update (name, email, currency)
- Notification toggles (budget alerts, monthly report, transaction alerts)
- Security (password change, two-factor auth toggle)
- Data management (export, clear all)

### Role-Based Access
- **Viewer**: read-only, no add/delete controls visible
- **Admin**: full access including add transaction button and delete buttons

---

## Local Development Setup

### Prerequisites
- Node.js 18+
- XAMPP (or any local PHP + MySQL server)
- MySQL

### 1. Set up the database

Start XAMPP, open phpMyAdmin at `http://localhost/phpmyadmin`, create a database and import:

```
finance-dashboard/database.sql
```

### 2. Configure database credentials

Edit `finance-dashboard/hostinger_upload/includes/db.php`:

```php
define('DB_HOST', 'localhost');
define('DB_USER', 'your_db_user');
define('DB_PASS', 'your_db_password');
define('DB_NAME', 'your_db_name');
```

### 3. Place the API on XAMPP

Copy the `hostinger_upload/` contents into your XAMPP `htdocs` folder:

```
C:/xampp/htdocs/finance-dashboard/
```

### 4. Start the React dev server

```bash
cd finance-dashboard/frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

The Vite dev server proxies all `/api` requests to `http://localhost/finance-dashboard/api/` via XAMPP automatically.

---

## Deployment to Hostinger

### 1. Build the React app

```bash
cd finance-dashboard/frontend
npm run build
```

This updates the compiled files in `hostinger_upload/assets/`.

### 2. Upload to Hostinger

Log in to hPanel → File Manager → open `public_html` and upload everything inside `hostinger_upload/`:

```
public_html/
├── index.html
├── .htaccess
├── assets/
├── api/
│   └── transactions.php
└── includes/
    └── db.php
```

### 3. Import the database

hPanel → Databases → phpMyAdmin → select your database → Import → choose `database.sql`.

### 4. Verify credentials

Make sure `includes/db.php` on the server has the correct Hostinger database credentials.

---

## API Reference

All requests go to `api/transactions.php`.

| Method | Params | Description |
|--------|--------|-------------|
| GET | `action=summary` | Returns total balance, income, expense, trends |
| GET | `action=chart` | Monthly income vs expense data (last 7 months) |
| GET | `action=categories` | Expense totals grouped by category |
| GET | `action=insights` | Top category, transaction count, average expense |
| GET | `search=`, `type=`, `limit=` | List transactions with optional filters |
| POST | JSON body | Add a new transaction |
| DELETE | `id=` | Delete a transaction by ID |

---

## Database Schema

```sql
CREATE TABLE transactions (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    title       VARCHAR(255) NOT NULL,
    amount      DECIMAL(12,2) NOT NULL,
    type        ENUM('income','expense') NOT NULL,
    category    VARCHAR(100) NOT NULL,
    date        DATE NOT NULL,
    note        TEXT,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Rebuild After Code Changes

Whenever you edit any file inside `frontend/src/`, rebuild before uploading:

```bash
cd finance-dashboard/frontend
npm run build
```

Then re-upload the updated `hostinger_upload/assets/` files to Hostinger.
