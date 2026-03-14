# SANJI Physique Tracker — PWA

A Progressive Web App for tracking your Sanji V5 physique plan.

## What's included

```
sanji-pwa/
├── index.html       ← Main app (all UI + logic)
├── manifest.json    ← PWA manifest (name, icons, theme)
├── sw.js            ← Service Worker (offline cache)
└── icons/
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-192.png
    ├── icon-384.png
    └── icon-512.png
```

## How to install on your phone

### Option A — Host it yourself (recommended, free)

1. Create a free account at **Netlify** (netlify.com) or **Vercel** (vercel.com)
2. Drag and drop the entire `sanji-pwa` folder into their deploy zone
3. You get a URL like `https://sanji-aayush.netlify.app`
4. Open that URL on your phone in Chrome (Android) or Safari (iPhone)
5. Android: Chrome will show "Add to Home Screen" banner automatically
6. iPhone: tap Share → "Add to Home Screen"

### Option B — GitHub Pages (free)

1. Create a GitHub account
2. New repo → upload all files from `sanji-pwa/`
3. Settings → Pages → Deploy from branch (main)
4. Your URL: `https://yourusername.github.io/sanji-tracker`

### Option C — Local network (if you have a laptop)

Run a local server:
```bash
cd sanji-pwa
python3 -m http.server 8080
```
Open `http://YOUR_LAPTOP_IP:8080` on your phone (same WiFi).
Note: PWA install requires HTTPS — use Netlify for the full experience.

## Features

- **TODAY** — Auto-detects today's session, quick log entry, milestone bars
- **WORKOUT** — Full exercise table with HEAVY/ISO cues for every day  
- **LOG** — All measurements stored in browser localStorage
- **BODY FAT** — Navy Method + BMI-based + WHR with visual gauge + history chart
- **PROGRESS** — Weight/waist trend charts with target line
- **PLAN** — Full split, diet, rules reference

## Data

All data is stored in `localStorage` on your device. It survives browser restarts.
If you clear browser data, logs will be lost — export periodically if needed.

## Offline

Once installed, the app works fully offline — no internet needed after first load.
