# 🏋️ Iron Log — 5-Day PPL + Cardio Tracker

Offline-first Android workout tracker built around a 5-day Push / Pull / Legs + Upper / Lower split with cardio.
No account, no internet, no tracking.

## Features
- **Preloaded 5-day PPL + cardio plan** (Push, Pull, Legs + Abs, Active Recovery, Upper, Lower + Core, Rest)
- **Fully editable:** add, edit, reorder or remove exercises; set sets, rep range, increment and muscle group; rename days; edit cardio
- **Double progression:** hit the top of the rep range on every set and the weight goes up automatically
- **Goal line** on every exercise showing exactly what to beat next time
- **PR detection** using estimated 1RM
- **Session stats:** sets done, volume, PRs
- **Cardio logging** with minutes
- **Progress dashboard:** weekly sets per muscle group, 8-week volume trend, biggest strength gains, per-exercise charts (top weight, volume, est. 1RM), personal bests
- **Rest timer** (1:00 to 3:00 with vibration)
- **Streaks** that skip your rest days
- **Backup and restore** via the Android Share sheet
- **Works fully offline**

## Tech
HTML, CSS, vanilla JavaScript · Capacitor 6 · GitHub Actions (APK build on every push)

## Install
Actions tab → latest **Build APK** run → download **iron-log-apk** → unzip → install `app-debug.apk`.

## Develop
Edit `www/index.html`, push to `main`, and a new APK is built. Updates install over the old version because the build uses a fixed debug signing key.
