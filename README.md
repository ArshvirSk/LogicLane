<!-- Banner: add docs/banner.png here -->

<h1 align="center">LogicLane</h1>

<p align="center">Traffic congestion prediction and route planning for Bangalore — an ML model scores congestion per road, and the map breaks a trip into segments with weather and alternate-route context.</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Express" src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white" />
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-Gradient_Boosting-F7931E?logo=scikitlearn&logoColor=white" />
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth_+_Firestore-FFCA28?logo=firebase&logoColor=black" />
</p>

## What is LogicLane?

Most navigation apps route on the traffic that exists right now. LogicLane instead predicts congestion for a chosen area, road, weather condition and roadwork state, then combines that score with route geometry so a commuter can see where the delay will be along the trip. It is built around Bangalore areas and roads, with a React/Leaflet frontend, an Express API, and a scikit-learn model served through a Python prediction script.

## Screenshots

| Landing page | Sign in |
| --- | --- |
| ![Landing page](docs/screenshots/01-landing.png) | ![Sign in](docs/screenshots/02-login.png) |

![Create account](docs/screenshots/03-signup.png)

Dashboard, traffic map and profile screens sit behind Firebase authentication and a running backend, so they are not captured here.

## Features

### Implemented

| Area | What it does | Where |
| --- | --- | --- |
| Congestion prediction | Encodes area, road, weather and roadwork into a trained Gradient Boosting model and returns a congestion score | `backend/predict.py`, `POST /api/predict` |
| Bulk prediction | Predicts for many area/road combinations in one call | `POST /api/predict/bulk` |
| Route planning | Google Routes-backed routing with alternatives, waypoint optimisation and multi-stop trips | `POST /api/routes`, `/alternatives`, `/optimize-waypoints`, `/multi-stop` |
| Location catalogue | Hardcoded Bangalore areas and their roads (Indiranagar, Koramangala, Whitefield and more) that populate the prediction form | `GET /api/locations` |
| Map visualisation | Leaflet map with `leaflet-routing-machine` routes and colour-coded congestion segments | `frontend/src/pages/TrafficMap.jsx` |
| Weather context | OpenWeatherMap data pulled in the client to feed the prediction form | `VITE_OPENWEATHER_API_KEY` |
| Analytics | Recharts dashboards over prediction results | `frontend/src/pages/Dashboard.jsx` |
| Auth | Firebase email/password auth with protected routes, password change and reset | `frontend/src/components/Login.jsx`, `ProtectedRoute.jsx` |
| Hardening | Helmet, compression, CORS allow-list, rate limiting, request size limits, health check | `backend/server.js` |

### Status / Roadmap

- **No published accuracy figure.** The model ships as `congestion_model.pkl` with `encoders.pkl`; the repository contains no evaluation output, so no accuracy number is claimed here.
- **The training CSV is not in the repository.** `predict.py` looks for `Bangalore_Traffic_Pulse.csv` and falls back to synthetically generated historical rows for feature imputation, so predictions without that file are not anchored to real historical data.
- **Areas are hardcoded** to the Bangalore set in `GET /api/locations`; there is no user-supplied location import.
- Route features require a paid-capable Google Routes key; the backend returns an error without one.

## Architecture

```
LogicLane/
├─ backend/
│  ├─ server.js             # Express API: predict, routes, locations
│  ├─ predict.py            # joblib model inference (called via child_process)
│  ├─ congestion_model.pkl  # trained regression model
│  ├─ encoders.pkl          # categorical encoders for area/road/weather
│  └─ .env.example
├─ frontend/
│  ├─ src/pages/            # Landing, Dashboard, TrafficMap, NotFound
│  ├─ src/components/       # PredictionForm, PredictionResults, routes, auth UI
│  ├─ src/services/         # firebase.js, AuthContext
│  └─ src/contexts/         # ThemeContext
└─ LICENSE
```

```mermaid
flowchart LR
    U[React + Leaflet client] -->|POST /api/predict| A[Express API]
    A -->|spawn| P[predict.py]
    P --> M[(congestion_model.pkl)]
    P --> E[(encoders.pkl)]
    A -->|POST /api/routes| G[Google Routes API]
    U -->|weather| W[OpenWeatherMap]
    U --> F[Firebase Auth]
```

## Tech stack

| Layer | Choice |
| --- | --- |
| Frontend | React 19, Vite 7, Tailwind CSS 4, react-router-dom 7 |
| Maps & charts | Leaflet 1.9, react-leaflet 5, leaflet-routing-machine, Recharts 3 |
| Auth | Firebase 12 (email/password) |
| Backend | Node.js, Express 4, helmet, morgan, multer |
| ML | scikit-learn Gradient Boosting, pandas, joblib, served from Python via `child_process.spawn` |
| External APIs | Google Routes, OpenWeatherMap |

## Setup

### Prerequisites

- Node.js 18+ and npm
- Python 3.10+ with `pandas`, `numpy`, `scikit-learn`, `joblib` (the interpreter used by `predict.py`)
- A Google Routes API key; a Firebase project for auth

### Install

```bash
git clone https://github.com/ArshvirSk/LogicLane.git
cd LogicLane
```

```powershell
git clone https://github.com/ArshvirSk/LogicLane.git
Set-Location LogicLane
```

Backend:

```bash
cd backend
npm install
cp .env.example .env          # Windows: copy .env.example .env
npm run dev                   # nodemon, default http://localhost:5000
```

Frontend (separate terminal):

```bash
cd frontend
npm install
cp .env.example .env          # Windows: copy .env.example .env
npm run dev                   # Vite, http://localhost:5173
```

If `python` is not on your PATH, set `PYTHON_PATH` in `backend/.env` to the interpreter that has scikit-learn installed.

### Environment variables

`backend/.env`:

| Variable | Purpose |
| --- | --- |
| `GOOGLE_ROUTES_API_KEY` | Route, alternative and waypoint calls |
| `PYTHON_PATH` | Interpreter used to run `predict.py` (default `python`) |
| `PORT` | API port |
| `NODE_ENV` | Runtime mode |
| `CORS_ORIGINS` | Allowed origins |
| `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX_REQUESTS`, `REQUEST_SIZE_LIMIT` | Rate limiting and body limits |

`frontend/.env`:

| Variable | Purpose |
| --- | --- |
| `VITE_API_BASE_URL` | Backend base URL |
| `VITE_OPENWEATHER_API_KEY` | Weather data for the prediction form |
| `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`, `VITE_FIREBASE_MEASUREMENT_ID` | Firebase web app config |

The frontend needs valid Firebase values to boot — `src/services/firebase.js` initialises the SDK at import time, so an invalid key blanks the page.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Service health |
| POST | `/api/predict` | Predict congestion for one area/road/weather/roadwork combination |
| POST | `/api/predict/bulk` | Predict for many combinations |
| GET | `/api/locations` | Areas and roads for the form |
| POST | `/api/routes` | Route between two points |
| POST | `/api/routes/alternatives` | Alternative routes |
| POST | `/api/routes/optimize-waypoints` | Reorder waypoints |
| POST | `/api/routes/multi-stop` | Multi-stop itinerary |

## License

MIT — see [LICENSE](LICENSE).

---

Built by [Arshvir Singh Kalsi](https://github.com/ArshvirSk)
