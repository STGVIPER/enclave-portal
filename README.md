# Enclave Portal

A full-stack contact portal built with React (Vite) on the frontend and Node.js/Express with MongoDB (via Mongoose) on the backend.

## 🔗 Live Links

- **Frontend (Vercel):** [https://enclave-portal-omega-six.vercel.app/](https://enclave-portal-omega-six.vercel.app/)
- **Backend API (Render):** [https://enclave-portal-99d7.onrender.com/api](https://enclave-portal-99d7.onrender.com/api)
- **Health Check:** [https://enclave-portal-99d7.onrender.com/api/health](https://enclave-portal-99d7.onrender.com/api/health)
- **Repository:** [https://github.com/STGVIPER/enclave-portal](https://github.com/STGVIPER/enclave-portal)

> ⚠️ The backend is hosted on Render's free tier, which spins down after inactivity. The first request after idle time may take 30–60 seconds to respond.

## 🧱 Tech Stack

**Frontend**
- React 19 + Vite
- React Router DOM
- Axios

**Backend**
- Node.js + Express 5
- MongoDB Atlas + Mongoose
- Zod (request validation)
- Helmet (security headers)
- express-rate-limit (rate limiting)
- Winston + Morgan (logging)

## 📁 Project Structure

```
Enclave-portal-main/
├── client/          # React (Vite) frontend
│   ├── src/
│   │   ├── services/    # API service layer (axios)
│   │   └── ...
│   └── .env         # VITE_API_BASE_URL
└── server/          # Express backend
    ├── src/
    │   ├── config/       # Database connection
    │   ├── controllers/  # Route handlers
    │   ├── middlewares/  # Validation, rate limiting, error handling
    │   ├── routes/       # API routes
    │   ├── schemas/       # Zod validation schemas
    │   └── server.js
    └── .env          # MONGO_URI, PORT, etc.
```

## ⚙️ Running Locally

### Prerequisites
- Node.js 18+
- A MongoDB Atlas cluster (with a database user and your IP whitelisted under Network Access)

### 1. Clone the repo
```bash
git clone https://github.com/STGVIPER/enclave-portal.git
cd enclave-portal
```

### 2. Backend setup
```bash
cd server
npm install
```

Create a `server/.env` file:
```env
PORT=8888
MONGO_URI=<your MongoDB Atlas connection string>
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=5
```

Run the server:
```bash
npm run dev
```
Server runs at `http://localhost:8888`. Verify with `GET /api/health`.

### 3. Frontend setup
```bash
cd client
npm install
```

Create/confirm `client/.env`:
```env
VITE_API_BASE_URL=http://localhost:8888/api
```

Run the client:
```bash
npm run dev
```
Vite serves the app at `http://localhost:5173` (default).

## 🌐 Deployment

### Backend — Render
- **Root Directory:** `server`
- **Build Command:** `npm install`
- **Start Command:** `npm start`
- **Environment Variables:** `MONGO_URI`, `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX_REQUESTS`
- MongoDB Atlas Network Access must allow `0.0.0.0/0` since Render doesn't use static IPs.

### Frontend — Vercel
- **Root Directory:** `client`
- **Framework Preset:** Vite (auto-detected)
- **Environment Variables:** `VITE_API_BASE_URL` → set to the deployed Render API URL (e.g. `https://enclave-portal-99d7.onrender.com/api`)
- Redeploy required whenever `VITE_*` environment variables change, since Vite bakes them in at build time.

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|--------------|
| GET | `/api/health` | Health check |
| POST | `/api/contact` | Submit a contact form entry |
| GET | `/api/admin/contacts` | View all contact submissions |

### Contact form validation rules
| Field | Rule |
|-------|------|
| name | 3–50 characters |
| email | Valid email format |
| subject | 5–100 characters |
| message | Minimum 20 characters |

## 🔒 Security Note

The `/api/admin/contacts` route currently has **no authentication** — anyone with the URL can view (and depending on routes configured, delete) all submitted contact data. This should be secured with an API key or JWT-based auth before any production/public use beyond testing.

## 📄 License

ISC
