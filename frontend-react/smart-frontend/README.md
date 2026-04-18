# 🌱 Smart Irrigation — Frontend React

> Dashboard de contrôle du système d'irrigation intelligent.  
> Control dashboard for the Smart Irrigation System.

[![Demo](https://img.shields.io/badge/Demo-Live-brightgreen?logo=netlify)](https://smart-irrigation-system-insti.netlify.app/)

👉 **For the full project documentation, see the [root README](../../README.md).**

---

## Stack

- **React 18** + **Vite** (HMR, fast builds)
- **Tailwind CSS** (utility-first styling)
- **Firebase Client SDK** (Realtime Database — live updates)
- **Axios** (REST calls to the Node.js backend)

## Quick Start / Démarrage rapide

```bash
# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with your Firebase credentials and backend URL

# Start development server (http://localhost:5173)
npm run dev

# Production build
npm run build

# Preview production build locally
npm run preview
```

## Environment Variables / Variables d'environnement

Copy `.env.example` to `.env` and fill in the values:

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend REST API base URL |
| `VITE_FIREBASE_API_KEY` | Firebase Web API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase auth domain |
| `VITE_FIREBASE_DATABASE_URL` | Firebase Realtime Database URL |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
| `VITE_FIREBASE_APP_ID` | Firebase app ID |
| `VITE_FIREBASE_MEASUREMENT_ID` | Firebase Analytics measurement ID |

> ⚠️ Never commit your `.env` file — it is listed in `.gitignore`.

## Project Structure / Structure

```
src/
├── App.jsx          # Root component + routing
├── pages/           # Dashboard, Login, and other pages
├── components/      # Reusable UI components
├── hooks/           # Custom hooks (Firebase, API)
├── api/             # REST API calls to the backend
├── config/          # Firebase client configuration
└── index.css        # Global styles (Tailwind)
```

## Deployment / Déploiement

The app is deployed on **Netlify** from the `frontend-react/smart-frontend` directory.  
Configuration: see [`netlify.toml`](../../netlify.toml) at the repository root.

```toml
[build]
  base    = "frontend-react/smart-frontend"
  command = "npm run build"
  publish = "dist"
```

SPA routing is handled by a catch-all redirect (`/* → /index.html`).

