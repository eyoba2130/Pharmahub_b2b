# PharmaHub B2B

A B2B marketplace platform that connects **pharmacies** with **wholesalers** for medicine sourcing, inventory management, order placement, price negotiation, and real-time order-based chat.

## Overview

PharmaHub B2B lets licensed pharmacies and wholesalers transact with each other:

- **Pharmacies** browse medicines, place orders, negotiate prices, and chat with wholesalers.
- **Wholesalers** manage inventory batches, receive orders, and approve/decline them.
- **Admins** verify licensed users and monitor system statistics.

## Tech Stack

| Layer    | Technology |
|----------|------------|
| Frontend | React 19, Vite 8, Tailwind CSS 4, React Router 7, Axios |
| Backend  | Node.js, Express 5 (ES Modules) |
| Database | MongoDB (Mongoose 9) |
| Auth     | JWT (`jsonwebtoken`), password hashing with `bcryptjs` |
| Security | `helmet`, `cors`, role-based authorization middleware |

## Project Structure

```
Pharmahub_b2b/
├── backend/
│   ├── server.js                 # Express app entry point
│   ├── .env                      # Environment variables (not for version control)
│   └── src/
│       ├── config/db.js          # Mongoose connection
│       ├── controllers/          # auth, inventory, order, chat, admin controllers
│       ├── middleware/           # authMiddleware, errorHandler, upload
│       ├── models/               # User, Medicine, Inventory, Order, ChatMessage (Mongoose)
│       ├── routes/               # Route modules mounted via main.routes.js
│       ├── services/             # adminService
│       ├── utils/               # encryption helpers, PDF generation
│       └── sql/schema.sql        # Legacy MySQL schema (DB is MongoDB now)
└── frontend/
    ├── src/
    │   ├── API/                  # axiosConfig (base URL + token interceptor), endpoint.js
    │   ├── Context/AuthContext.jsx
    │   ├── components/common/    # ProtectedRoute
    │   ├── pages/                # auth (Login, Register), home, pharmacy dashboard
    │   └── Routing.jsx           # App routes
    └── vite.config.js
```

## Getting Started

### Prerequisites

- Node.js (v20+ recommended)
- A MongoDB instance or MongoDB Atlas connection string

### Backend

```bash
cd backend
npm install
cp .env.example .env   # or create .env manually
npm run dev            # development (nodemon)
npm start              # production
```

The server runs on `http://localhost:5000` by default.

Create `backend/.env` with:

```env
PORT=5000
MONGO_URI=<your MongoDB connection string>
JWT_SECRET=<a long random secret>
ENCRYPTION_KEY=<32-char key>
```

### Frontend

```bash
cd frontend
npm install
npm run dev           # Vite dev server
npm run build         # production build
npm run lint          # oxlint
```

Optionally set `VITE_API_URL` to point the frontend at a different backend base URL (defaults to `http://localhost:5000/api`).

## API Overview

The Express app mounts all feature routers under `/api` (see `server.js` and `src/routes/main.routes.js`).

| Feature    | Module          | Key routes |
|------------|-----------------|------------|
| Auth       | authController  | register, login (JWT) |
| Medicines  | medicineRoutes  | list public medicines, create (admin only) |
| Inventory  | inventoryRoutes | list / add / update / delete stock batches (auth required) |
| Orders     | orderRoutes     | create, list, update status (auth required) |
| Chat       | chatRoutes      | get messages (optionally per order), send message |
| Admin      | adminRoutes     | list users, verify user, system stats (admin only) |
| Health     | server.js       | `GET /api/health` |

Roles: `pharmacy`, `wholesaler`, `admin`.

## Roles & Flow

1. A pharmacy or wholesaler registers with company details and EFDA license number.
2. Admin verifies the user account.
3. Pharmacies browse public medicines and place orders from wholesaler inventory.
4. Parties negotiate price and status through chat and order status updates.
5. Wholesalers approve or decline orders; admins oversee the platform.

## Known Issues / Notes

- `server.js` mounts the main router at `/api`, while `main.routes.js` prefixes each sub-router with `/api/...` again. The effective backend paths are therefore double-prefixed (e.g. `/api/api/auth/login`), but the frontend `endpoint.js` calls single-prefixed paths (e.g. `/api/auth/login`). Align these prefixes before integrating end to end.
- `src/sql/schema.sql` is a legacy MySQL schema; the live database is MongoDB via Mongoose models.
- `backend/.env` currently contains real credentials in the repository working tree. Rotate the MongoDB credentials and JWT secret, and keep `.env` out of version control (commit a `.env.example` instead).


