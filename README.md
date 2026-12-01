<div align="center">

<p>
  <img src="https://github.com/LogicVortex123/PawPrint/blob/main/backend/PawPrint%20logo.png?raw=true" alt="PawPrint Logo" width="180">
</p>

<h1>🐾 PawPrint</h1>

<h3>Pet care & health tracking — web dashboard + offline-first mobile</h3>

<p>
  <strong>One account. One backend. Calm records on your phone or in the browser.</strong>
</p>

<p>
  <a href="https://paw-print-green.vercel.app"><b>🌐 Live website</b></a>
  &nbsp;•&nbsp;
  <a href="https://pawprint-2.onrender.com/health"><b>☁️ API health</b></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/LogicVortex123/PawPrint"><b>📦 GitHub</b></a>
</p>

<p>
  <a href="#-whats-in-this-repo">About</a> •
  <a href="#-platforms-at-a-glance">Platforms</a> •
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech stack</a> •
  <a href="#-getting-started">Getting started</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-deployment">Deployment</a> •
  <a href="#-contributor">Contributor</a>
</p>

</div>

---

## 🐾 What's in this repo?

**PawPrint** helps pet owners manage **profiles, vaccinations, weight, vet visits, documents, medications, expenses, and reminders** in one place.

| Folder | What it is |
|--------|------------|
| [`backend/`](backend/) | Shared **REST API** + MongoDB (used by web and mobile) |
| [`frontend/`](frontend/) | **Web dashboard** (React + Vite) — full feature set |
| [`mobile/`](mobile/) | **Expo app** (React Native) — offline-first, syncs when online |

The **web app** talks to the API in real time. The **mobile app** saves to **SQLite on the device** first, then **syncs** to the same API when the phone has internet.

---

## 📱 Platforms at a glance

| Capability | Web | Mobile |
|------------|:---:|:------:|
| Email login & register | ✅ | ✅ |
| Google Sign-In | ✅ | — |
| Multiple pets | ✅ | ✅ |
| Vaccinations, weight, documents | ✅ | ✅ |
| Appointments + nearby clinics | ✅ | ✅ |
| Health timeline | ✅ | ✅ |
| Medications & daily doses | ✅ | sync only* |
| Expenses & analytics | ✅ | — |
| PawPal assistant | ✅ | — |
| Share with vet / PDF summary | ✅ | — |
| Emergency mode screen | ✅ | contacts on pet profile |
| Offline use | — | ✅ (SQLite + sync) |
| Biometric app lock | — | ✅ |

\*Medications are stored and synced on mobile; the **web dashboard** is where you add and manage full medication schedules.

**Mobile demo:** install [Expo Go](https://expo.dev/go), run `npx expo start` in `mobile/`, scan the QR code. By default the app uses the deployed API at `https://pawprint-2.onrender.com` (no `.env` required).

---

## ✨ Features

<details>
<summary><b>🌐 Web dashboard</b> — full product experience</summary>

<br>

- **Dashboard** — 11 sections per pet: Overview, Profile & ID, Vaccinations, Medications, Weight, Appointments, Expenses, Nearby Clinics, Medical Vault, Timeline, Smart Reminders  
- **Overview & analytics** — care score, weight trends, spending, upcoming visits  
- **Medications** — courses, daily checklist, streaks, adherence stats  
- **Expenses** — categories, charts, CSV export in your currency  
- **Reminders** — in-app, browser notifications, optional email digest  
- **Share with vet** — expiring read-only link + QR code  
- **PawPal** — care assistant (Claude when `ANTHROPIC_API_KEY` is set)  
- **Emergency mode**, printable health summary, account settings, data export  
- Light / dark theme, responsive layout, real pet photography  

</details>

<details>
<summary><b>📱 Mobile app</b> — built for life away from Wi‑Fi</summary>

<br>

- **Onboarding** → **login / register** (email)  
- **Home** — active pet, next vaccine & visit, pet switcher, sync status  
- **Pets** — add/edit, photo (camera or gallery), allergies, emergency contact  
- **Health** — vaccines, weight (bar chart + insight), documents, unified **timeline** with filters  
- **Appointments** — book visits, **find nearby clinics** (location + API)  
- **Profile** — manual sync, theme, reminder toggles, optional **Face ID / fingerprint** lock  
- **Offline** — create and edit records without internet; **sync engine** pushes to the API when online  

</details>

<details>
<summary><b>☁️ Backend</b> — shared by both clients</summary>

<br>

- JWT auth, bcrypt passwords, Google OAuth for web  
- Pets, vaccinations, weight, appointments, documents, medications, expenses, clinics, share links  
- Email (reminders, resets, visit invites), rate limiting, Helmet, input validation  
- **64 automated API tests** (Jest + in-memory MongoDB)  

</details>

---

## 🛠️ Tech stack

### Web — `frontend/`

| | |
|---|---|
| **React 18**, **TypeScript**, **Vite 6** | UI & build |
| **React Router**, **Zustand**, **Tailwind CSS** | Routing, state, styling |
| **Vitest** + Testing Library | Tests (**15** passing) |
| **Google Identity Services** | Sign in with Google |

### Mobile — `mobile/`

| | |
|---|---|
| **React Native**, **Expo SDK 58**, **TypeScript** | App runtime |
| **React Navigation** (tabs + stacks) | Navigation |
| **Expo SQLite** | Offline database |
| **Axios** | API + sync |
| **Expo Image Picker**, **Notifications**, **Location**, **Local Authentication** | Native features |
| Node test runner | Unit tests for sync order, vaccines, weight trend |

### Backend — `backend/`

| | |
|---|---|
| **Node.js 22**, **Express**, **Mongoose** | API + MongoDB |
| **Multer**, **Nodemailer**, **node-cron** | Uploads & scheduled mail |
| **Render** (deploy) | Production API host |

### Hosting (production)

| Service | URL |
|---------|-----|
| Web (Vercel) | [paw-print-green.vercel.app](https://paw-print-green.vercel.app) |
| API (Render) | [pawprint-2.onrender.com](https://pawprint-2.onrender.com) |

> Free Render instances **sleep when idle**; the first request after sleep can take up to a minute to wake.

---

## 🚀 Getting started

**Prerequisites:** [Node.js 22+](https://nodejs.org/) and MongoDB ([Atlas](https://www.mongodb.com/atlas) or local `mongod`).

### Quick commands from repo root

```bash
npm run dev:api      # Backend  → http://localhost:5000  (/health)
npm run dev:web      # Web      → http://localhost:5173
npm run dev:mobile   # Mobile   → Expo dev server (scan QR with Expo Go)
```

### 1. Backend

```bash
cd backend
cp .env.example .env    # MONGO_URI, JWT_SECRET, optional Google / email / Anthropic
npm install
npm run seed:clinics    # optional: sample clinics
npm run dev
```

### 2. Web

```bash
cd frontend
cp .env.example .env    # VITE_API_URL=http://localhost:5000
npm install
npm run dev
```

The web dev server uses port **5173** only (`strictPort`) so Google OAuth origins stay predictable.

### 3. Mobile

```bash
cd mobile
npm install
npx expo start
```

| Scenario | `mobile/.env` |
|----------|----------------|
| Demo against **live** API | Leave unset (defaults to `https://pawprint-2.onrender.com`) |
| **Local** API on a **physical phone** | `EXPO_PUBLIC_API_URL=http://YOUR_PC_LAN_IP:5000` (same Wi‑Fi) |
| **Android emulator** | `EXPO_PUBLIC_API_URL=http://10.0.2.2:5000` |

**Google Sign-In (web only):** set matching `GOOGLE_CLIENT_ID` / `VITE_GOOGLE_CLIENT_ID` and add `http://localhost:5173` plus your Vercel URL to [Google Cloud OAuth origins](https://console.cloud.google.com/apis/credentials).

**Email (optional):** `EMAIL_USER` / `EMAIL_PASS` in `backend/.env` — without SMTP, dev mode prints preview links in the backend console.

API reference: [`backend/API.md`](backend/API.md).

### Troubleshooting

| Problem | Fix |
|---------|-----|
| Port **5000** in use | Stop the other backend process |
| Port **5173** in use | Close the other Vite tab/process |
| Google **origin_mismatch** | Use exactly `http://localhost:5173` and register that origin |
| Nothing saves | Backend shows `MongoDB connected`; `http://localhost:5000/health` returns `ok` |
| Mobile can't reach API | Use LAN IP, not `localhost`, or use the deployed Render URL |

---

## 📁 Project structure

```text
PawPrint/
├── backend/          Express API, models, services, tests, render.yaml
├── frontend/         React web app, Vite, vercel.json
├── mobile/           Expo app — screens, SQLite, sync engine
├── vercel.json       Builds frontend/ when deploying from repo root
├── render.yaml       Render blueprint for backend/
└── package.json      dev:web | dev:api | dev:mobile
```

---

## 🏗️ Architecture

```text
                    ┌─────────────────┐     ┌─────────────────┐
                    │  Mobile (Expo)  │     │  Web (React)    │
                    │  SQLite offline │     │  always online  │
                    └────────┬────────┘     └────────┬────────┘
                             │         sync         │  fetch/axios
                             └──────────┬───────────┘
                                        ▼
                              Node.js + Express API
                                        │
                                        ▼
                                   MongoDB
```

One database, one account — changes from web are visible on mobile after sync, and vice versa.

---

## 📱 Mobile screens (implemented)

| Screen | Purpose |
|--------|---------|
| Splash / loading | Brand while session restores |
| Onboarding | First-run intro |
| Login / Register | Email & password |
| Home | Next care items, pet switcher |
| Pets | List, add/edit pet |
| Health | Timeline, vaccines, weight, documents |
| Vaccination / Weight / Document forms | Add records |
| Appointments | List, book, nearby clinics |
| Profile | Sync, theme, reminders, biometrics, logout |

---

## 🌐 Web routes (implemented)

Home, About, Roadmap · Login / Signup / Forgot / Reset password · **Dashboard** (all pet sections) · Share record (`/share/:token`) · Settings · 404 · PawPal on dashboard pages

---

## 🧪 Testing

```bash
cd backend && npm test           # 64 tests — unit + integration
cd frontend && npm test          # 15 tests — Vitest + RTL
cd frontend && npm run build     # typecheck + production build
cd mobile && npm test            # lib unit tests (sync, vaccines, weight)
```

---

## 📦 Deployment

Already configured for this project:

1. **GitHub** — [LogicVortex123/PawPrint](https://github.com/LogicVortex123/PawPrint)  
2. **Render** — import repo with [`render.yaml`](render.yaml); set `MONGO_URI`, `WEB_ORIGIN`, `APP_URL`  
3. **Vercel** — import repo (root or `frontend/`); set `VITE_API_URL` to `https://pawprint-2.onrender.com`  
4. Match `WEB_ORIGIN` on Render to your Vercel URL (`https://paw-print-green.vercel.app`)

**Mobile store builds** (optional, later): [EAS Build](https://docs.expo.dev/build/introduction/) — not required for Expo Go demos.

See the [Render blueprint comments](render.yaml) for upload disk notes on free tiers.

---

## 🚀 Future ideas

Family sharing · PWA offline on web · richer mobile parity (medications UI, Google sign-in) · EAS CI/CD · object storage for uploads · multilingual UI · expanded test coverage

---

## 👤 Contributor

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/LogicVortex123">
        <img src="https://github.com/LogicVortex123.png" width="100" alt="LogicVortex123" style="border-radius:50%"/>
      </a>
      <br />
      <a href="https://github.com/LogicVortex123"><b>LogicVortex123</b></a>
      <br />
      <sub>Author · design · web · mobile · backend</sub>
    </td>
  </tr>
</table>

---

<div align="center">

**Care for their health. Keep their memories. Stay connected — even offline.**

<br>

<sub>MIT — see <a href="mobile/LICENSE">LICENSE</a> where applicable · Clinic data © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors</sub>

</div>