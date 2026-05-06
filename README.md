# ClickBuy Store

A full-stack mobile point-of-sale and credit management app built with **Flutter** (frontend) and **Node.js + Express** (backend), backed by **Firebase Authentication** and **Firebase Realtime Database**. Customers can browse items, place orders using cash or store credits, view their order history, and download PDF receipts. Admins get a dedicated dashboard to monitor all users and their credit positions.

---

## Screenshots Overview

| Login | Order | History | Admin Dashboard |
|---|---|---|---|
| Email/password auth | Cart + credit/cash payment | Expandable order cards + PDF receipt | User list with credit stats |

---

## Architecture

```
┌─────────────────────────────────────────┐
│           Flutter Mobile App            │
│                                         │
│  LoginPage → SignupPage → HomePage      │
│                                         │
│  Customer role:                         │
│    OrderingPage  (browse + add to cart) │
│    OrderHistoryPage (orders + PDF)      │
│    CreditManagementPage (balance view)  │
│                                         │
│  Admin role:                            │
│    AdminDashboardPage (all users/stats) │
└───────────────┬─────────────────────────┘
                │ HTTP + Firebase ID Token
                │ (Bearer token in header)
┌───────────────▼─────────────────────────┐
│        Node.js / Express Backend        │
│        (index.js — port 3000)           │
│                                         │
│  Auth middleware  → verifyToken         │
│  Role middleware  → isAdmin             │
│                                         │
│  /user/role     GET                     │
│  /init-credit   POST  (on signup)       │
│  /credit        GET | POST | PUT | DEL  │
│  /order         POST                    │
│  /orders        GET                     │
│  /order/:id     GET                     │
│  /order/:id/pdf GET  (PDFKit receipt)   │
│  /admin/users   GET  (admin only)       │
└───────────────┬─────────────────────────┘
                │ Firebase Admin SDK
┌───────────────▼─────────────────────────┐
│        Firebase                         │
│  Authentication  — user identity        │
│  Realtime DB     — users / orders data  │
└─────────────────────────────────────────┘
```

---

## Features

**Customer**
- Email/password signup and login via Firebase Authentication
- Every new account is automatically provisioned with LKR 5,000 store credit
- Browse a product catalogue and manage a cart with quantity controls
- Two payment modes: **Card** (deducts entirely from credits) or **Cash + Credits** (enter cash paid; remaining shortfall is covered by credits automatically)
- Real-time credit balance check before order submission
- Full order history with expandable detail cards (items, payment breakdown, status badge)
- Download a formatted **PDF receipt** for any past order and share it via the system share sheet

**Admin**
- Role-based access: admins are redirected to a dedicated dashboard on login
- Summary stats: total users, total admins, aggregate credit balance across all accounts
- Searchable user list with expandable cards showing credit limit, available balance, unpaid balance, and recent payment history

**Backend**
- Firebase ID Token verification on every endpoint (`verifyToken` middleware)
- Admin-only endpoint protection (`isAdmin` middleware)
- Atomic credit balance updates using Firebase Realtime Database transactions (prevents race conditions)
- PDF receipt generation using PDFKit with itemised table, totals, payment status, and dynamic page numbering

---

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile app | Flutter (Dart) |
| Backend | Node.js, Express.js |
| Authentication | Firebase Authentication |
| Database | Firebase Realtime Database |
| PDF generation | PDFKit |
| Flutter HTTP | `package:http` |
| PDF sharing | `path_provider` + `share_plus` |
| Date formatting | `package:intl` |

---

## Project Structure

```
├── index.js                      # Express backend (all API routes)
├── serviceAccountKey.json        # Firebase Admin SDK key (DO NOT commit)
│
└── lib/
    ├── main.dart                 # App entry point, Firebase init, theme
    ├── login_page.dart           # Email/password login
    ├── signup_page.dart          # Registration + auto credit init
    ├── home_page.dart            # Role check → customer tabs or admin dashboard
    ├── ordering_page.dart        # Product list, cart, payment (card/cash+credits)
    ├── order_history_page.dart   # Past orders list + PDF download/share
    ├── credit_management_page.dart # Credit limit / balance / unpaid summary
    └── admin_dashboard_page.dart # Admin: all users, stats, credit details
```

---

## Getting Started

### Prerequisites

- Flutter SDK 3.x
- Node.js 18+
- A Firebase project with **Authentication** (Email/Password enabled) and **Realtime Database**

---

### 1. Firebase Setup

1. Go to the [Firebase Console](https://console.firebase.google.com) and create a project.
2. Enable **Email/Password** under Authentication → Sign-in methods.
3. Create a **Realtime Database** in your region.
4. Download your **service account key** (Project Settings → Service Accounts → Generate new private key) and save it as `serviceAccountKey.json` in the backend root directory.
5. In `main.dart`, replace the `FirebaseOptions` values with your own project's configuration (found in Project Settings → Your apps → Flutter).

> ⚠️ Never commit `serviceAccountKey.json` to a public repository. Add it to `.gitignore`.

---

### 2. Backend Setup

```bash
cd backend   # or wherever index.js lives
npm install
```

**Install dependencies:**

```bash
npm install express firebase-admin body-parser cors pdfkit
```

**Set your Firebase database URL** in `index.js`:

```js
databaseURL: 'https://YOUR-PROJECT-ID-default-rtdb.YOUR-REGION.firebasedatabase.app/'
```

**Start the server:**

```bash
node index.js
```

The backend runs on `http://localhost:3000`.

---

### 3. Flutter App Setup

**Install dependencies:**

```bash
flutter pub get
```

**Update the backend URL** in every Dart file that contains `_backendUrl`. Replace the hardcoded LAN IP with your machine's actual local IP address (or a deployed URL for production):

```dart
final String _backendUrl = 'http://YOUR_LOCAL_IP:3000';
```

Files that need updating: `home_page.dart`, `ordering_page.dart`, `order_history_page.dart`, `credit_management_page.dart`, `signup_page.dart`, `admin_dashboard_page.dart`.

**Run the app:**

```bash
flutter run
```

Make sure your phone/emulator and the backend machine are on the same network when using a local IP.

---

### 4. Setting Up an Admin Account

After a user signs up, manually set their role to `admin` in the Firebase Realtime Database:

```
users/
  {uid}/
    role: "admin"
```

That user will be routed to the Admin Dashboard on next login.

---

## API Reference

All endpoints require a Firebase ID token in the `Authorization` header:
```
Authorization: Bearer <firebase_id_token>
```

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/user/role` | User | Get the current user's role |
| `POST` | `/init-credit` | User | Initialize new account with LKR 5,000 credit |
| `GET` | `/credit` | User | Get credit summary (limit, balance, unpaid, history) |
| `POST` | `/credit` | User | Set credit details manually |
| `PUT` | `/credit/payment` | User | Record a payment (updates balances atomically) |
| `DELETE` | `/credit` | User | Clear all credit records |
| `POST` | `/order` | User | Place a new order (deducts credits if used) |
| `GET` | `/orders` | User | Get all orders for the current user |
| `GET` | `/order/:id` | User | Get a single order's details |
| `GET` | `/order/:id/pdf` | User | Generate and download a PDF receipt |
| `GET` | `/admin/users` | Admin only | Get all users with their credit details |

---

## Data Model (Firebase Realtime Database)

```
users/
  {uid}/
    role: "customer" | "admin"
    creditDetails/
      creditLimit: 5000
      currentBalance: 3500
      unpaidBalance: 1500
      paymentHistory/
        - date: "2025-01-01T..."
          amount: 500
          status: "used for order"
          orderId: "abc123"
    orders/
      {orderId}/
        orderNumber: "ABC12345"
        date: "2025-01-01T..."
        items: [ { name, price, quantity } ]
        total: 1500.00
        paymentMethod: "cash" | "card"
        cashPaid: 1000.00
        creditsUsed: 500.00
```

---

## License

MIT
