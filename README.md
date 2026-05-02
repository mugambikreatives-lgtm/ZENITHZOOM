# 🔍 Zenith Zoom — Full-Stack Web Platform

A professional education and talent-development platform with M-Pesa STK Push payments, PDF resource library, CV builder, and job listings.

---

## 🚀 Features

| Feature | Description |
|---|---|
| **PDF Resource Library** | Admin uploads PDFs; users pay via M-Pesa to download |
| **CV Builder** | Dynamic form with live preview; pay KES 100 to export PDF |
| **Job Listings** | Filter and browse current openings with apply links |
| **Admin Dashboard** | Full management panel for resources, jobs, and payments |
| **M-Pesa STK Push** | Safaricom Daraja API integration (sandbox + production) |

---

## 📁 Project Structure

```
zenith-zoom/
├── server.js               # Express app entry point
├── package.json
├── .env.example            # Copy to .env and fill in your values
├── models/
│   ├── Admin.js            # Admin user model
│   ├── Resource.js         # PDF resources model
│   ├── Job.js              # Job listings model
│   └── Payment.js          # M-Pesa payment records
├── routes/
│   ├── admin.js            # Admin login, dashboard, stats API
│   ├── resources.js        # CRUD for PDF resources
│   ├── jobs.js             # CRUD for job listings
│   └── mpesa.js            # STK Push, callback, download endpoints
├── middleware/
│   └── auth.js             # Session-based admin authentication
├── views/
│   ├── index.html          # Main SPA (Home, Resources, CV, Jobs)
│   ├── admin-login.html    # Admin sign-in page
│   └── admin-dashboard.html# Admin management panel
└── private-uploads/        # Auto-created: stores uploaded PDFs securely
```

---

## ⚙️ Local Setup

### 1. Clone and Install

```bash
cd zenith-zoom
npm install
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Then edit `.env`:

```env
PORT=3000
NODE_ENV=development

# MongoDB — use MongoDB Atlas for production
MONGODB_URI=mongodb://localhost:27017/zenithzoom

# Session security
SESSION_SECRET=change_this_to_a_long_random_string

# Safaricom Daraja API
MPESA_CONSUMER_KEY=your_consumer_key
MPESA_CONSUMER_SECRET=your_consumer_secret
MPESA_SHORTCODE=174379            # Sandbox shortcode
MPESA_PASSKEY=your_lipa_na_mpesa_passkey
MPESA_CALLBACK_URL=https://yourdomain.com/api/mpesa/callback
MPESA_ENV=sandbox                  # Change to 'production' when live

# Admin credentials (created on first run)
ADMIN_EMAIL=admin@zenithzoom.com
ADMIN_PASSWORD=YourSecurePassword123!

APP_URL=https://yourdomain.com
```

### 3. Get KCB BUNI API Credentials

1. Go to https://sandbox.buni.kcbgroup.com and register a developer account
2. Create a new application — you'll get a **Consumer Key** and **Consumer Secret**
3. For sandbox, the default short code is `522522` and passkey can be left blank
4. For production, contact KCB via **buni@kcbgroup.com** with a signed go-live request letter
5. Your callback URL must be public HTTPS — use [ngrok](https://ngrok.com) or [Tunnelmole](https://tunnelmole.com) for local testing

### 4. Run the Server

```bash
# Development (with auto-restart)
npm run dev

# Production
npm start
```

Visit: http://localhost:3000
Admin: http://localhost:3000/admin/login

---

## 🌐 Deployment on Hostinger (Node.js)

### Step 1: Upload Files
Upload all project files to your Hostinger Node.js hosting directory (exclude `node_modules`).

### Step 2: Install Dependencies
In Hostinger's terminal or SSH:
```bash
npm install --production
```

### Step 3: Set Environment Variables
In Hostinger's control panel, add all variables from `.env.example` under **Environment Variables**.

### Step 4: Configure Entry Point
In Hostinger's Node.js settings:
- **Entry point:** `server.js`
- **Node version:** 18+

### Step 5: M-Pesa Callback URL
Your callback URL must be publicly accessible:
```
https://yourdomain.com/api/mpesa/callback
```
Safaricom requires HTTPS for callbacks. Hostinger provides SSL certificates.

### Step 6: MongoDB Atlas (Recommended for Production)
1. Create a free cluster at https://cloud.mongodb.com
2. Get your connection string
3. Set `MONGODB_URI` to your Atlas URI

---

## 🔐 Admin Panel

| URL | Description |
|---|---|
| `/admin/login` | Sign in with your admin credentials |
| `/admin/dashboard` | Full management panel |

**Default credentials** (set via .env):
- Email: `admin@zenithzoom.com`
- Password: `Admin123!`

> ⚠️ Change the default password immediately in your `.env` file!

---

## 💳 KCB BUNI Payment Flow

```
User clicks Download/Pay → Enters phone number
→ App calls KCB BUNI STK Push API (/mm/api/request/1.0.0/stkpush)
→ KCB sends M-Pesa PIN prompt to customer's phone
→ Customer enters PIN → KCB calls /api/mpesa/callback with result
→ Payment record updated → Frontend polls /api/mpesa/status/:id
→ On success: unique download token generated (24h expiry)
→ User clicks download → File served securely from server
```

### KCB BUNI Environment URLs

| Environment | Base URL | Short Code |
|---|---|---|
| Sandbox | `https://uat.buni.kcbgroup.com` | `522522` |
| Production | `https://api.buni.kcbgroup.com` | Your assigned code |

Set `KCB_ENV=sandbox` for development, `KCB_ENV=production` when going live.

> To go live, email a signed go-live request to **buni@kcbgroup.com**

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/mpesa/pay-resource` | Initiate resource payment via KCB BUNI |
| POST | `/api/mpesa/pay-cv` | Initiate CV payment via KCB BUNI |
| POST | `/api/mpesa/callback` | KCB BUNI webhook (payment result) |
| GET | `/api/mpesa/status/:id` | Poll payment status |
| GET | `/api/mpesa/download/:token` | Serve file after verified payment |

---

## 📦 Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 18+ |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Payments | KCB BUNI API — Lipa na M-Pesa STK Push via KCB (paybill 522522) |
| PDF Generation | PDFKit |
| File Uploads | Multer |
| Sessions | express-session + connect-mongo |
| Frontend | Vanilla HTML/CSS/JS (Single Page App) |

---

## 🛡️ Security Notes

- PDF files are stored outside the public directory (`private-uploads/`)
- Downloads are served only after verified payment via a time-limited UUID token
- Admin routes are protected by server-side session authentication
- Passwords are hashed with bcrypt
- All user inputs are sanitized before database insertion

---

## 📞 Support

Built for **Zenith Zoom** — *Empowering Growth. Transforming Lives.*

For issues or customizations, contact your developer.
