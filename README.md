# ⚡ Super App — Full Stack

A multi-feature React + Node.js + MongoDB dashboard combining weather, news, notes, timer, and movie discovery into one personalized app.

---

## 🗂 Project Structure

```
super-app/          ← React frontend (Vite)
super-app-backend/  ← Node.js + Express + MongoDB backend
```

---

## 🚀 Quick Start

### 1. Clone & setup environment files

**Backend** — copy `.env.example` → `.env` and fill in your values:
```bash
cd super-app-backend
cp .env.example .env
```

**Frontend** — copy `.env.example` → `.env`:
```bash
cd super-app
cp .env.example .env
```

---

### 2. Start the Backend

```bash
cd super-app-backend
npm install
npm run dev        # uses nodemon for hot reload
# Server runs on http://localhost:5000
```

### 3. Start the Frontend

```bash
cd super-app
npm install
npm run dev
# App runs on http://localhost:5173
```

---

## 🔑 Environment Variables

### Backend — `super-app-backend/.env`

| Variable | Description | Where to get |
|---|---|---|
| `PORT` | Server port (default: 5000) | — |
| `MONGO_URI` | MongoDB connection string | [cloud.mongodb.com](https://cloud.mongodb.com) |
| `JWT_SECRET` | Random 64-char secret | `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"` |
| `JWT_EXPIRES_IN` | Token expiry (e.g. `7d`) | — |
| `NEWS_API_KEY` | NewsAPI key | [newsapi.org](https://newsapi.org/register) |
| `CLIENT_URL` | Frontend URL for CORS | `http://localhost:5173` |

### Frontend — `super-app/.env`

| Variable | Description | Where to get |
|---|---|---|
| `VITE_API_BASE_URL` | Backend URL | `http://localhost:5000/api` |
| `VITE_WEATHER_API_KEY` | OpenWeatherMap key | [openweathermap.org](https://openweathermap.org/api) |
| `VITE_OMDB_API_KEY` | OMDB movie API key | [omdbapi.com](https://www.omdbapi.com/apikey.aspx) |

---

## 🛠 Tech Stack

### Frontend
| Tool | Purpose |
|---|---|
| React 18 + Vite | UI framework & build tool |
| React Router DOM v6 | Client-side routing |
| Zustand | Global state management |
| Axios | HTTP requests |
| CSS Modules (per component) | Scoped styling |

### Backend
| Tool | Purpose |
|---|---|
| Node.js + Express | REST API server |
| MongoDB + Mongoose | Database & ODM |
| bcryptjs | Password hashing (12 rounds) |
| jsonwebtoken | JWT authentication |
| dotenv | Environment variable management |
| cors | Cross-origin resource sharing |

---

## 📡 API Endpoints

### Auth Routes — `/api/auth`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register new user |
| `POST` | `/api/auth/login` | Public | Login, returns JWT |
| `GET` | `/api/auth/me` | 🔒 Private | Get current user |
| `PUT` | `/api/auth/categories` | 🔒 Private | Save selected categories |

### News Route — `/api/news`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/news?category=general` | 🔒 Private | Proxy headlines (bypasses browser CORS) |

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Confirms server is running |

---

## 🔐 Auth Flow

```
Register / Login
      ↓
Backend validates → creates/finds User in MongoDB
      ↓
Returns JWT token + user object
      ↓
Frontend stores token in localStorage
      ↓
All protected API calls send: Authorization: Bearer <token>
      ↓
Backend middleware verifies token on every protected route
```

---

## 🌐 Features

| Feature | Description |
|---|---|
| 📝 Register | Validated form, password hashed with bcrypt, stored in MongoDB |
| 🔑 Login | Email + password auth, JWT issued on success |
| 🎭 Categories | Select 3+ genres → saved to MongoDB user document |
| 🌤️ Weather | Live weather via OpenWeatherMap, geolocation support |
| 📰 News | Auto-rotating headlines, proxied through backend |
| ⏱️ Timer | Circular countdown with start/pause/reset |
| 📝 Notes | Persisted in localStorage, real-time save |
| 🎬 Movies | OMDB API results by selected genre, detail modal |
| 🔒 Route Guards | All pages protected by JWT; redirect if unauthenticated |

---

## 🚢 Deployment

### Backend → Render
1. Push `super-app-backend/` to GitHub
2. Create new **Web Service** on [render.com](https://render.com)
3. Add all `.env` variables in Render's Environment tab
4. Build command: `npm install` | Start command: `node server.js`

### Frontend → Vercel
1. Push `super-app/` to GitHub
2. Import on [vercel.com](https://vercel.com)
3. Add all `VITE_*` env variables in Vercel's Settings → Environment Variables
4. Set `VITE_API_BASE_URL` to your Render backend URL
5. Build command: `npm run build` | Output dir: `dist`

---

## 📁 Full File Structure

```
super-app-backend/
├── config/
│   └── db.js                  ← MongoDB connection
├── controllers/
│   ├── authController.js      ← register, login, getMe, updateCategories
│   └── newsController.js      ← news proxy endpoint
├── middleware/
│   └── authMiddleware.js      ← JWT protect middleware
├── models/
│   └── User.js                ← Mongoose schema (name, username, email, mobile, password, categories)
├── routes/
│   ├── authRoutes.js
│   └── newsRoutes.js
├── .env                       ← Secret credentials (git-ignored)
├── .env.example               ← Template (safe to commit)
├── .gitignore
├── package.json
└── server.js                  ← Express app entry point

super-app/
├── src/
│   ├── components/
│   │   ├── ProfileWidget.jsx + .css
│   │   ├── WeatherWidget.jsx + .css
│   │   ├── NewsWidget.jsx + .css
│   │   ├── TimerWidget.jsx + .css
│   │   ├── NotesWidget.jsx + .css
│   │   ├── MovieCard.jsx + .css
│   │   └── MovieModal.jsx + .css
│   ├── pages/
│   │   ├── Register.jsx + .css    ← Sign up + Log in tabs
│   │   ├── Categories.jsx + .css
│   │   ├── Dashboard.jsx + .css
│   │   └── Movies.jsx + .css
│   ├── routes/
│   │   └── AppRoutes.jsx          ← Protected route guards
│   ├── services/
│   │   └── apiServices.js         ← All API calls (auth, weather, news, movies)
│   ├── store/
│   │   └── useStore.js            ← Zustand (user, token, categories, notes)
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── .env                           ← VITE_ prefixed keys (git-ignored)
├── .env.example                   ← Template (safe to commit)
└── package.json
```
