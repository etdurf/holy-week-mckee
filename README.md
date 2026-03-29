# Holy Week Study Experience — Leka's Family

Same app, different family! Real-time synced progress across all devices.

## Setup (same steps as before, new project)

### 1. Create a NEW Firebase project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. **Add project** → name it `holy-week-mckee` → turn off Analytics → Create
3. Click the **Web icon** (`</>`) → nickname `holy-week-mckee` → Register app → **copy the config**
4. Sidebar → **Build → Realtime Database → Create Database → Start in test mode → Enable**
5. Paste your config into `src/firebase.js`

### 2. Create a NEW GitHub repo

1. Go to [github.com/new](https://github.com/new) → name it `holy-week-mckee`

### 3. Push and deploy

```bash
cd holy-week-mckee
npm install
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/etdurf/holy-week-mckee.git
git push -u origin main
npm run deploy
```

### 4. Enable GitHub Pages

1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch** → `gh-pages` / `/ (root)` → Save

Site will be at: **https://etdurf.github.io/holy-week-mckee/**
