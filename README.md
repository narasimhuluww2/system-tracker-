# ⚡ SYSTEM // Progress Tracker

> A solo-leveling inspired daily habit & quest tracker — built as a single HTML file with Firebase cloud sync.

![HTML](https://img.shields.io/badge/HTML-Single%20File-00e5ff?style=flat-square&logo=html5)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20DB-orange?style=flat-square&logo=firebase)
![Chart.js](https://img.shields.io/badge/Chart.js-3.9.1-ff6384?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-39ff14?style=flat-square)

---

## 📸 Overview

SYSTEM // Progress Tracker is a gamified personal productivity dashboard styled after *Solo Leveling* / RPG HUD aesthetics. Track daily habits, earn XP, level up, and visualize your weekly performance — all from a single `index.html` file with no build step required.

---

## ✨ Features

- **RPG Status Panel** — Level, HP/MP/EXP bars (mapped to Exercise, Food, and Learning progress), fatigue meter, and player stats (STR, NUT, INT, REC)
- **Daily Quest Tabs** — Categorized task lists for Training, Nutrition, Intel (learning), and Recreation
- **Overview Schedule** — A full 24-hour daily operation log with time slots, missions, durations, and EXP rewards
- **Weekly Stats & Charts** — Radar and doughnut charts (via Chart.js) showing category breakdowns and weekly completion history
- **Day Streak Tracking** — Tracks consecutive days of activity and rewards consistency
- **Field Notes** — Quick timestamped log for on-the-fly journaling
- **Auto Daily/Weekly Reset** — Checkboxes reset at the start of each day/week while preserving stats and history
- **Firebase Cloud Sync** — Progress is saved to Firebase Realtime Database and synced across devices in real time
- **LocalStorage Fallback** — Works offline; data is mirrored locally for resilience
- **Cyberpunk UI** — Dark HUD aesthetic with cyan glow effects, animated progress bars, clip-path panels, and Orbitron/Rajdhani/Share Tech Mono fonts

---

## 🗂️ Tab Sections

| Tab | Icon | Description |
|---|---|---|
| Overview | ◈ | 24-hour daily schedule with EXP values |
| Training | ⚔ | Exercise & workout quest checklist |
| Nutrition | ◉ | Meal & diet habit tracker |
| Intel | ◆ | Learning tasks (DSA, Java, Linux/Bash, etc.) |
| Recreation | ♦ | Gaming, social media, and leisure |
| Stats | ★ | Weekly completion charts and history |

---

## 🛠️ Tech Stack

- **Vanilla HTML/CSS/JS** — zero dependencies, no framework
- **[Chart.js 3.9.1](https://www.chartjs.org/)** — radar and doughnut charts via CDN
- **[Firebase Realtime Database](https://firebase.google.com/products/realtime-database)** — cloud persistence
- **Google Fonts** — Orbitron, Rajdhani, Share Tech Mono

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/system-progress-tracker.git
cd system-progress-tracker
```

### 2. Set up Firebase

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a project.
2. Enable **Realtime Database** and set rules to allow read/write (or add auth rules as needed).
3. Copy your Firebase config and replace the `firebaseConfig` object in `index.html`:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT",
  storageBucket: "YOUR_PROJECT.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 3. Open in browser

No build step needed — just open `index.html` directly in your browser, or serve it with any static file server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

---

## 🎮 How It Works

- **Check off tasks** by clicking any quest row or its checkbox — the item turns green and triggers a "Quest Objective Completed" alert.
- **Mark All** completes every task in a category at once.
- **Stats auto-update** as you complete tasks — STR, NUT, INT, REC, total points, level, and progress bars all recalculate live.
- **Level up** as your total points accumulate across sessions.
- **Weekly reset** clears the checklist at the start of each new week but preserves your cumulative stats and history.
- **Reset All** wipes all local and cloud data if you want a fresh start.

---

## 📁 File Structure

```
.
└── index.html   # Entire app — styles, markup, and scripts in one file
```

---

## 🔒 Security Note

The Firebase config values in the source are client-side keys intended for browser use. Make sure to configure **Firebase Security Rules** in your project to restrict unauthorized database access. Do not expose sensitive admin credentials in client-side code.

---

## 🧩 Customization

| What to change | Where to find it |
|---|---|
| Player name & title | Search `NAME:` / `TITLE:` in the HTML body |
| Quest items | Each `.task-item` inside the category `<div>` blocks |
| Daily schedule | Rows inside the `<table class="schedule-table">` |
| EXP & point values | `data-points` attributes on task items |
| Color theme | CSS variables in `:root` (e.g. `--cyan`, `--green`, `--gold`) |

---

## 📄 License

MIT — free to use, fork, and customize for your own leveling journey.

---

> *"I alone level up."*
