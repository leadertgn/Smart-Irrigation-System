<div align="center">

# 🌱 Smart Irrigation System

**Système d'irrigation intelligent connecté — IoT + Cloud + Dashboard React**

[![Demo](https://img.shields.io/badge/Demo-Live-brightgreen?style=for-the-badge&logo=netlify)](https://smart-irrigation-system-insti.netlify.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-v18+-339933?style=for-the-badge&logo=node.js)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-v18-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP32%2F8266-orange?style=for-the-badge&logo=platformio)](https://platformio.org/)
[![Firebase](https://img.shields.io/badge/Firebase-RTDB-FFCA28?style=for-the-badge&logo=firebase)](https://firebase.google.com/)

> Automatise l'arrosage de plusieurs zones de culture en combinant des microcontrôleurs ESP32/ESP8266, Firebase Realtime Database, un backend Node.js et un dashboard React.

**[🔗 Voir la démo en direct](https://smart-irrigation-system-insti.netlify.app/)**

</div>

---

## 📋 Table des matières / Table of Contents

- [FR — Français](#-français)
  - [Fonctionnalités](#-fonctionnalités)
  - [Architecture](#-architecture)
  - [Structure du projet](#-structure-du-projet)
  - [Prérequis](#-prérequis)
  - [Installation & Configuration](#-installation--configuration)
  - [Développement local](#-développement-local)
  - [Firmware IoT — Flash & Monitor](#-firmware-iot--flash--monitor)
  - [Firebase — RTDB & Sécurité](#-firebase--rtdb--sécurité)
  - [Roadmap](#-roadmap)
  - [Contribuer](#-contribuer)
- [EN — English](#-english)
  - [Features](#-features)
  - [Architecture](#-architecture-1)
  - [Project Structure](#-project-structure)
  - [Prerequisites](#-prerequisites)
  - [Installation & Configuration](#-installation--configuration-1)
  - [Local Development](#-local-development)
  - [IoT Firmware — Flash & Monitor](#-iot-firmware--flash--monitor)
  - [Firebase — RTDB & Security](#-firebase--rtdb--security)
  - [Roadmap](#-roadmap-1)
  - [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🇫🇷 Français

### 🌟 Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| 📡 **Collecte multi-capteurs** | ESP32 lit température air, humidité air (DHT11/22) et humidité sol (×2 zones) |
| 🧠 **Moteur de décision** | Backend Node.js évalue 4 critères (urgence, horaire, sécheresse, météo) |
| 🌤️ **Intégration météo** | Récupère les prévisions OpenWeatherMap pour anticiper la pluie |
| 💧 **Commande de pompe** | ESP8266 écoute Firebase RTDB et actionne 2 électrovannes en temps réel |
| 📊 **Dashboard React** | Interface de visualisation, contrôle manuel et historique (Netlify) |
| 🔐 **Sécurité** | Token IoT (`x-device-token`), Auth Firebase, reset automatique des pompes au démarrage |
| ⚙️ **Config sans recâblage** | WiFiManager : portail de configuration Wi-Fi + paramètres IoT via navigateur |

---

### 🏗️ Architecture

```mermaid
graph TD
    subgraph Terrain
        A[ESP32 — Collecte\nDHT + Sol ×2] -->|POST /api/data/collect\nx-device-token| B
        C[ESP8266 — Commande\n2 électrovannes]
    end

    subgraph Cloud
        B[Backend Node.js\nExpress v5\nRender.com] -->|Firebase Admin SDK| D
        D[(Firebase RTDB)] -->|Stream /zones| C
        B -->|Écriture zones/zN/state| D
        E[OpenWeatherMap API] -->|Prévisions pluie| B
    end

    subgraph Frontend
        F[React + Vite + Tailwind\nNetlify] -->|VITE_API_URL| B
        F -->|Firebase SDK Client| D
    end
```

**Flux de données :**
1. L'ESP32 mesure les capteurs toutes les 5 s, fait la moyenne sur 4 mesures et POST au backend.
2. Le backend exécute le moteur de décision et écrit `pump_status` dans Firebase RTDB.
3. L'ESP8266 reçoit le changement via stream Firebase et actionne l'électrovanne correspondante.
4. Le dashboard React lit Firebase en temps réel et permet le contrôle manuel.

---

### 📁 Structure du projet

```
Smart-Irrigation-System/
├── backend-node/               # API Express v5 + Firebase Admin
│   ├── src/
│   │   ├── app.js              # Configuration Express + routes
│   │   ├── config/firebase.js  # Initialisation Firebase Admin SDK
│   │   ├── controllers/        # dataController, zoneController, systemController
│   │   ├── middlewares/        # Vérification token IoT
│   │   ├── routes/             # dataRoutes, zoneRoutes, systemRoutes
│   │   └── services/           # decisionEngine, weatherService, historyService
│   ├── server.js               # Point d'entrée, démarrage serveur
│   ├── .env.example            # Variables d'environnement (template)
│   └── package.json
│
├── frontend-react/
│   └── smart-frontend/         # Application React + Vite + Tailwind
│       ├── src/
│       │   ├── App.jsx
│       │   ├── pages/          # Dashboard, Login, etc.
│       │   ├── components/     # Composants UI
│       │   ├── hooks/          # Hooks custom Firebase/API
│       │   ├── api/            # Appels REST backend
│       │   └── config/         # Configuration Firebase client
│       ├── .env.example        # Variables d'environnement (template)
│       └── package.json
│
├── iot-collecte-32/
│   └── Smart_Irrigation_Collecte/   # Firmware ESP32 (PlatformIO)
│       ├── src/main.cpp        # Logique collecte + envoi HTTP
│       ├── include/
│       │   ├── config.h        # ⚠️ Ignoré par git — voir config.h.example
│       │   └── config.h.example
│       └── platformio.ini
│
├── iot-commande-8266/
│   └── Smart_Irrigation_Commande/   # Firmware ESP8266 (PlatformIO)
│       ├── src/main.cpp        # Stream Firebase + commande pompes
│       ├── include/
│       │   ├── config.h        # ⚠️ Ignoré par git — voir config.h.example
│       │   ├── config.h.example
│       │   └── WateringSystem.h
│       └── platformio.ini
│
├── hardware/                   # Schémas électroniques, PCB
├── documentation/              # Docs techniques supplémentaires
├── netlify.toml                # Config déploiement Netlify
└── README.md
```

---

### ✅ Prérequis

| Outil | Version minimale | Utilisation |
|---|---|---|
| Node.js | 18 LTS | Backend & Frontend |
| npm | 9+ | Gestionnaire de paquets |
| PlatformIO | Latest | Compilation firmware IoT |
| Compte Firebase | — | RTDB + Auth + Admin SDK |
| Compte OpenWeatherMap | — | API météo gratuite |
| ESP32 (esp32dev) | — | Unité de collecte |
| ESP8266 / NodeMCU v2 | — | Unité de commande |

---

### ⚙️ Installation & Configuration

#### 1. Cloner le dépôt

```bash
git clone https://github.com/leadertgn/Smart-Irrigation-System.git
cd Smart-Irrigation-System
```

#### 2. Backend Node.js

```bash
cd backend-node
npm install
cp .env.example .env   # Puis remplir les variables
npm run dev            # Démarre avec nodemon sur http://localhost:3000
```

**Variables `.env` requises** (`backend-node/.env.example`) :

```dotenv
PORT=3000
NODE_ENV=development

# Firebase Admin SDK (Service Account)
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_DB_URL=https://your-project-default-rtdb.firebaseio.com

# Token d'authentification IoT (doit correspondre à DEFAULT_IOT_TOKEN dans config.h)
IOT_SECRET_TOKEN=your-super-secret-iot-token

# OpenWeatherMap
WEATHER_API_KEY=your-openweathermap-api-key
CITY_NAME=Cotonou
```

#### 3. Frontend React

```bash
cd frontend-react/smart-frontend
npm install
cp .env.example .env   # Puis remplir les variables
npm run dev            # Démarre sur http://localhost:5173
```

**Variables `.env` requises** (`frontend-react/smart-frontend/.env.example`) :

```dotenv
VITE_API_URL=http://localhost:3000/api

# Firebase Web SDK
VITE_FIREBASE_API_KEY=your-web-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_DATABASE_URL=https://your-project-default-rtdb.firebaseio.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=000000000000
VITE_FIREBASE_APP_ID=1:000000000000:web:xxxxxxxxxxxx
VITE_FIREBASE_MEASUREMENT_ID=G-XXXXXXXXXX
```

---

### 💻 Développement local

#### Backend

```bash
cd backend-node
npm run dev          # nodemon (hot-reload)
# Vérifier la santé : GET http://localhost:3000/ping
```

**Endpoints principaux :**

| Méthode | Route | Description | Auth |
|---|---|---|---|
| `GET` | `/ping` | Health check | — |
| `POST` | `/api/data/collect` | Réception données ESP32 | `x-device-token` |
| `GET` | `/api/zones` | Liste des zones | — |
| `GET/PUT` | `/api/zones/:id` | Détail / mise à jour zone | — |
| `GET` | `/api/system` | État système | — |

#### Frontend

```bash
cd frontend-react/smart-frontend
npm run dev          # Vite HMR sur http://localhost:5173
npm run build        # Build production → dist/
npm run preview      # Prévisualiser le build
```

---

### 📟 Firmware IoT — Flash & Monitor

> **Prérequis :** PlatformIO installé (`pip install platformio` ou via l'extension VS Code).

#### ESP32 — Collecte (`iot-collecte-32`)

```bash
cd iot-collecte-32/Smart_Irrigation_Collecte

# 1. Copier et éditer la configuration
cp include/config.h.example include/config.h
# Éditer include/config.h avec vos valeurs

# 2. Compiler et flasher
pio run --target upload

# 3. Moniteur série (115200 baud)
pio device monitor
```

**Contenu de `include/config.h`** (voir `config.h.example`) :

```cpp
#define DEFAULT_BACKEND_URL  "https://your-backend.onrender.com/api/data/collect"
#define DEFAULT_IOT_TOKEN    "your-super-secret-iot-token"
#define DEFAULT_DHT_TYPE     "11"         // "11" pour DHT11, "22" pour DHT22

#define PIN_DHT      4                    // GPIO4 — capteur DHT
#define PIN_SOIL_Z1  34                   // GPIO34 (ADC) — humidité sol zone 1
#define PIN_SOIL_Z2  35                   // GPIO35 (ADC) — humidité sol zone 2

#define MEASURE_INTERVAL_MS  5000         // Intervalle mesure (ms)
#define NB_MEASURES_FOR_AVG  4            // Nombre de mesures avant envoi
```

> **Configuration Wi-Fi :** au premier démarrage, l'ESP32 crée un hotspot `Smart_Collecte_AP`. Connectez-vous avec votre navigateur pour saisir le SSID, mot de passe et les paramètres ci-dessus.

#### ESP8266 — Commande (`iot-commande-8266`)

```bash
cd iot-commande-8266/Smart_Irrigation_Commande

# 1. Copier et éditer la configuration
cp include/config.h.example include/config.h
# Éditer include/config.h avec vos valeurs

# 2. Compiler et flasher
pio run --target upload

# 3. Moniteur série (115200 baud)
pio device monitor
```

**Contenu de `include/config.h`** (voir `config.h.example`) :

```cpp
#define FIREBASE_HOST  "https://your-project-default-rtdb.firebaseio.com"
#define FIREBASE_AUTH  "your-firebase-database-secret-or-legacy-token"

#define NTP_SERVER          "pool.ntp.org"
#define GMT_OFFSET_SEC      3600   // UTC+1 (WAT)
#define DAYLIGHT_OFFSET_SEC 0
```

> **Configuration Wi-Fi :** hotspot `SmartIrrigation_AP` au premier démarrage.

---

### 🔥 Firebase — RTDB & Sécurité

#### Structure de la base de données (RTDB)

```json
{
  "zones": {
    "z1": {
      "state": {
        "pump_status": false,
        "last_irrigation": "2025-01-01T08:00:00Z"
      },
      "config": {
        "watering_duration_sec": 30
      }
    },
    "z2": { "..." : "même structure" }
  },
  "environment": {
    "forecast": {
      "rain_prob": 20,
      "description": "légère pluie",
      "last_updated": "2025-01-01T07:00:00Z"
    }
  }
}
```

#### Règles de sécurité RTDB (exemple de base)

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null",
    "zones": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

> ⚠️ **Ne jamais committer** `backend-node/.env`, `frontend-react/smart-frontend/.env` ni `include/config.h`. Ces fichiers sont listés dans `.gitignore`.

---

### 🗺️ Roadmap

- [x] Collecte multi-capteurs ESP32 (DHT + humidité sol ×2)
- [x] Moteur de décision backend (urgence, horaire, sécheresse, météo)
- [x] Commande pompes ESP8266 via Firebase RTDB
- [x] Dashboard React + déploiement Netlify
- [x] Intégration OpenWeatherMap
- [x] Reset de sécurité des pompes au démarrage backend
- [ ] Notifications push (FCM) lors du déclenchement d'arrosage
- [ ] Historique des arrosages avec graphiques (Chart.js / Recharts)
- [ ] Gestion des profils de plantes (seuils par type de culture)
- [ ] Mode hors-ligne ESP8266 (arrosage autonome si Firebase injoignable)
- [ ] Application mobile (React Native / Expo)
- [ ] Tests unitaires backend (Jest)

---

### 🤝 Contribuer

1. Forker le dépôt
2. Créer une branche : `git checkout -b feature/ma-fonctionnalite`
3. Commiter vos changements : `git commit -m 'feat: ajouter ...'`
4. Pousser : `git push origin feature/ma-fonctionnalite`
5. Ouvrir une Pull Request

> Merci de ne pas inclure de secrets dans vos commits. Utilisez les fichiers `.example` comme référence.

---

## 🇬🇧 English

### ✨ Features

| Feature | Description |
|---|---|
| 📡 **Multi-sensor collection** | ESP32 reads air temperature, humidity (DHT11/22) and soil moisture (×2 zones) |
| 🧠 **Decision engine** | Node.js backend evaluates 4 criteria (emergency, schedule, dryness, weather) |
| 🌤️ **Weather integration** | Fetches OpenWeatherMap forecasts to anticipate rain |
| 💧 **Pump control** | ESP8266 listens to Firebase RTDB and triggers 2 solenoid valves in real time |
| 📊 **React Dashboard** | Monitoring UI, manual control and history (hosted on Netlify) |
| 🔐 **Security** | IoT token (`x-device-token`), Firebase Auth, automatic pump safety reset on startup |
| ⚙️ **Wireless config** | WiFiManager: captive portal to set Wi-Fi credentials and IoT parameters |

---

### 🏗️ Architecture

```mermaid
graph TD
    subgraph Field
        A[ESP32 — Collect\nDHT + Soil ×2] -->|POST /api/data/collect\nx-device-token| B
        C[ESP8266 — Control\n2 solenoid valves]
    end

    subgraph Cloud
        B[Node.js Backend\nExpress v5\nRender.com] -->|Firebase Admin SDK| D
        D[(Firebase RTDB)] -->|Stream /zones| C
        B -->|Write zones/zN/state| D
        E[OpenWeatherMap API] -->|Rain forecast| B
    end

    subgraph Frontend
        F[React + Vite + Tailwind\nNetlify] -->|VITE_API_URL| B
        F -->|Firebase Client SDK| D
    end
```

**Data flow:**
1. The ESP32 measures sensors every 5 s, averages 4 readings, then POSTs to the backend.
2. The backend runs the decision engine and writes `pump_status` to Firebase RTDB.
3. The ESP8266 receives the change via a Firebase stream and triggers the relevant solenoid valve.
4. The React dashboard reads Firebase in real time and allows manual override.

---

### 📁 Project Structure

```
Smart-Irrigation-System/
├── backend-node/               # Express v5 API + Firebase Admin
│   ├── src/
│   │   ├── app.js              # Express config + routes
│   │   ├── config/firebase.js  # Firebase Admin SDK init
│   │   ├── controllers/        # dataController, zoneController, systemController
│   │   ├── middlewares/        # IoT token verification
│   │   ├── routes/             # dataRoutes, zoneRoutes, systemRoutes
│   │   └── services/           # decisionEngine, weatherService, historyService
│   ├── server.js               # Entry point
│   ├── .env.example            # Environment variables template
│   └── package.json
│
├── frontend-react/
│   └── smart-frontend/         # React + Vite + Tailwind app
│       ├── src/
│       │   ├── pages/
│       │   ├── components/
│       │   ├── hooks/
│       │   ├── api/
│       │   └── config/
│       ├── .env.example        # Environment variables template
│       └── package.json
│
├── iot-collecte-32/
│   └── Smart_Irrigation_Collecte/   # ESP32 firmware (PlatformIO)
│       ├── src/main.cpp
│       ├── include/config.h.example
│       └── platformio.ini
│
├── iot-commande-8266/
│   └── Smart_Irrigation_Commande/   # ESP8266 firmware (PlatformIO)
│       ├── src/main.cpp
│       ├── include/config.h.example
│       └── platformio.ini
│
├── hardware/                   # Schematics, PCB files
├── documentation/              # Additional technical docs
├── netlify.toml                # Netlify deploy config
└── README.md
```

---

### ✅ Prerequisites

| Tool | Min. version | Usage |
|---|---|---|
| Node.js | 18 LTS | Backend & Frontend |
| npm | 9+ | Package manager |
| PlatformIO | Latest | IoT firmware compilation |
| Firebase account | — | RTDB + Auth + Admin SDK |
| OpenWeatherMap account | — | Free weather API |
| ESP32 (esp32dev) | — | Collection unit |
| ESP8266 / NodeMCU v2 | — | Control unit |

---

### ⚙️ Installation & Configuration

#### 1. Clone the repository

```bash
git clone https://github.com/leadertgn/Smart-Irrigation-System.git
cd Smart-Irrigation-System
```

#### 2. Node.js Backend

```bash
cd backend-node
npm install
cp .env.example .env   # Then fill in your values
npm run dev            # Starts with nodemon on http://localhost:3000
```

#### 3. React Frontend

```bash
cd frontend-react/smart-frontend
npm install
cp .env.example .env   # Then fill in your values
npm run dev            # Starts on http://localhost:5173
```

---

### 💻 Local Development

**API Endpoints:**

| Method | Route | Description | Auth |
|---|---|---|---|
| `GET` | `/ping` | Health check | — |
| `POST` | `/api/data/collect` | Receive ESP32 sensor data | `x-device-token` |
| `GET` | `/api/zones` | List irrigation zones | — |
| `GET/PUT` | `/api/zones/:id` | Zone detail / update | — |
| `GET` | `/api/system` | System status | — |

---

### 📟 IoT Firmware — Flash & Monitor

> **Prerequisite:** PlatformIO installed (`pip install platformio` or via VS Code extension).

#### ESP32 — Collect (`iot-collecte-32`)

```bash
cd iot-collecte-32/Smart_Irrigation_Collecte
cp include/config.h.example include/config.h   # Fill in your values
pio run --target upload                          # Compile & flash
pio device monitor                               # Serial monitor at 115200 baud
```

> **Wi-Fi config:** On first boot, the ESP32 creates the `Smart_Collecte_AP` hotspot. Open your browser, connect to it, then set your Wi-Fi SSID, password, backend URL and IoT token.

#### ESP8266 — Control (`iot-commande-8266`)

```bash
cd iot-commande-8266/Smart_Irrigation_Commande
cp include/config.h.example include/config.h   # Fill in your values
pio run --target upload                          # Compile & flash
pio device monitor                               # Serial monitor at 115200 baud
```

> **Wi-Fi config:** On first boot, the ESP8266 creates the `SmartIrrigation_AP` hotspot.

---

### 🔥 Firebase — RTDB & Security

#### Database structure

```json
{
  "zones": {
    "z1": {
      "state": { "pump_status": false, "last_irrigation": "2025-01-01T08:00:00Z" },
      "config": { "watering_duration_sec": 30 }
    },
    "z2": { "...": "same structure" }
  },
  "environment": {
    "forecast": { "rain_prob": 20, "description": "light rain", "last_updated": "..." }
  }
}
```

#### Basic RTDB security rules

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

> ⚠️ **Never commit** `backend-node/.env`, `frontend-react/smart-frontend/.env` or `include/config.h`. These files are listed in `.gitignore`.

---

### 🗺️ Roadmap

- [x] Multi-sensor ESP32 collection (DHT + soil moisture ×2)
- [x] Backend decision engine (emergency, schedule, dryness, weather)
- [x] ESP8266 pump control via Firebase RTDB
- [x] React dashboard + Netlify deployment
- [x] OpenWeatherMap integration
- [x] Backend safety pump reset on startup
- [ ] Push notifications (FCM) on irrigation trigger
- [ ] Irrigation history charts (Chart.js / Recharts)
- [ ] Plant profile management (thresholds per crop type)
- [ ] Offline mode for ESP8266 (autonomous watering without Firebase)
- [ ] Mobile app (React Native / Expo)
- [ ] Backend unit tests (Jest)

---

### 🤝 Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'feat: add ...'`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

> Please do not include secrets in your commits. Use the `.example` files as reference.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## 📬 Contact

**leadertgn** — [GitHub Profile](https://github.com/leadertgn)

> 💡 *Project built with ❤️ for smart agriculture and water conservation.*
