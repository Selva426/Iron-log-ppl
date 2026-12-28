# 🏋️ Iron Log: 5-Day PPL + Cardio Workout Tracker

An offline-first Android app for logging lifts and tracking progressive overload on a 5-day Push / Pull / Legs + Upper / Lower split with cardio.
Open it, log your sets, see exactly what to beat next time. No account, no internet, no tracking. Your data never leaves the phone.

<p align="center">
  <img src="docs/preview.png" alt="Iron Log screens" width="100%">
</p>

## Screenshots

<p align="center">
  <img src="docs/01-home.png" width="23%" alt="Home">
  <img src="docs/02-workout.png" width="23%" alt="Workout">
  <img src="docs/03-progress.png" width="23%" alt="Progress">
  <img src="docs/04-charts.png" width="23%" alt="Charts">
</p>
<p align="center">
  <img src="docs/05-history.png" width="23%" alt="History">
  <img src="docs/06-recovery.png" width="23%" alt="Active recovery day">
  <img src="docs/07-edit-exercise.png" width="23%" alt="Edit exercise">
</p>

| Screen | What it does |
|---|---|
| Home | Today's session as a big headline, streak, sessions, kg lifted and PRs, plus a week strip |
| Workout | Log sets per exercise, see last time's numbers and the goal to beat |
| Progress | Sets per muscle group, 8-week volume, biggest strength gains, per-exercise charts |
| History | Every past session, expandable with sets and weights |
| Recovery day | Cardio and mobility plan with a Done button |
| Edit exercise | Change weight, rep range, sets, increment and muscle group; reorder or remove |

## Features

**Training plan**
- Preloaded 5-day PPL + cardio plan (see below), fully editable
- Add, edit, reorder or remove exercises on any day, including rest days
- Per exercise: weight, min and max reps, number of sets, weight increment, muscle group
- Rename days and edit each day's cardio plan

**Progress tracking**
- **Double progression:** hit the top of the rep range on every set and the weight goes up automatically next session
- **Goal line** on every exercise that says exactly what to beat
- **PR detection** using estimated 1RM (Epley), marked with a 🏆
- **Session strip:** sets done, volume and PRs for today
- **Weekly sets per muscle group** to check your split is balanced
- **8-week volume chart** and a **biggest strength gains** list
- **Per-exercise charts:** top weight, volume, estimated 1RM
- Personal bests and full workout history
- Streaks that ignore your planned rest days

**Gym-friendly**
- Rest timer (1:00 to 3:00) with vibration when time is up
- Cardio logging with minutes
- Large inputs for one-handed use between sets
- Works completely offline, fonts included

**Your data**
- Stored on the device (`localStorage`)
- Export a JSON backup through the Android Share sheet and import it later

## The plan

| Day | Focus | Exercises (sets × reps) | Cardio |
|---|---|---|---|
| Mon | Push | Bench Press 3×6–10, Incline DB Press 3×8–12, Pec Deck Fly 2×12–15, Shoulder Press Machine 2×8–12, Lateral Raises 3×12–15, Triceps Pushdown 2×10–12, Overhead Cable Extension 2×10–12 | 15 min brisk walk |
| Tue | Pull | Lat Pulldown 3×8–12, Seated Row 3×8–12, Smith Bent-Over Row 2×10–12, Reverse Pec Deck 2×12–15, Face Pulls 2×12–15, DB Curls 2×10–12, Hammer Curls 2×10–12 | 15–20 min run-walk |
| Wed | Legs + Abs | Squats 3×8–10, Romanian Deadlifts 2×8–12, Leg Extensions 2×10–12, Leg Curls 2×10–12, Calf Raises 3×12–15, Crunch Machine 2×12–15, Hanging Knee Raises 2×10–15 | optional 5–10 min walk |
| Thu | Active recovery | Walking, mobility, gentle stretching, no heavy lifting | 20–30 min walk |
| Fri | Upper body | Smith Bench 2×8–12, Neutral-Grip Pulldown 2×10–12, Cable Row 2×10–12, Cable Fly 2×12–15, Lateral Raises 2×12–15, Cable Curls 2×10–12, Rope Pushdown 2×10–12 | 15–20 min run-walk |
| Sat | Lower + core | Bulgarian Split Squats 2×8–10, Glute Bridges 2×10–12, Leg Curls, Leg Extensions, Seated Calf Raises 2×12–15, Crunch Machine, Knee Raises | 15 min walk |
| Sun | Rest | Recover, hydrate, sleep 8–10 hours | none |

## How progression works

```
Log your sets
     │
     ▼
Did every set hit the top of the rep range
at or above the current weight?
     │
 yes │                         no
     ▼                          ▼
Weight += increment        Same weight next time.
(shown next session)       Aim to add reps.
```

- The first time an exercise is saved on a day counts for progression. Re-saving the same day does not bump the weight twice.
- A PR is flagged when the estimated 1RM, `weight × (1 + reps / 30)`, beats your previous best.

## Tech stack

| Layer | Tool |
|---|---|
| UI | HTML, CSS, vanilla JavaScript in a single file |
| Fonts | Big Shoulders Display and Instrument Sans, bundled as WOFF2 |
| Storage | `localStorage` on the device |
| Android wrapper | Capacitor 6 with Filesystem and Share plugins |
| Build | Gradle debug build |
| CI/CD | GitHub Actions |

## How the build works

```
git push → GitHub Actions
   → apply the fixed debug signing key
   → patch the page for offline use (local fonts, native export)
   → npm install → cap add android → generate icons
   → cap sync → gradle assembleDebug
   → app-debug.apk uploaded as the "iron-log-apk" artifact
```

A fixed `debug.keystore` is committed on purpose, so each new build installs over the previous one without uninstalling.

## Install

1. Open the **Actions** tab and click the latest successful **Build APK** run
2. Download **iron-log-apk** from Artifacts and unzip it
3. Send `app-debug.apk` to your Android phone and open it
4. Allow **Install unknown apps** if asked, then tap Install
5. If Play Protect warns you, tap **Install anyway**

> This is a debug build for personal use, not a Play Store release.

## Project structure

```
├── www/
│   ├── index.html          the whole app
│   ├── native-export.js    Android Share-sheet backup
│   └── fonts/              bundled fonts
├── assets/                 app icon sources
├── docs/                   README screenshots
├── debug.keystore          fixed debug signing key
├── capacitor.config.json
├── package.json
└── .github/workflows/build.yml
```

## Develop

Edit `www/index.html`, push to `main`, and GitHub builds a new APK.
To try it in a desktop browser, open `www/index.html` directly.

## Limitations

- Android only
- Data lives on one device, so use Export Backup before switching phones
- Exercises that appear on two days (for example lateral raises) share one weight and one history
- Debug build, not signed for the Play Store

## Roadmap

- [ ] Edit or delete past sessions
- [ ] Body-weight log and chart
- [ ] Signed release build
