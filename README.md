# Training app (MVP v0.2)

Single-user web app for the 12-week plan in `../Fitness Plan v0.1 - DRAFT.md`. No accounts, no server, no network calls at runtime. All data lives on the device that uses it: logs and settings in localStorage, photos in IndexedDB.

## Files
- `index.html`: the whole app (program engine, check-in rules, set logger, rest timer, progress charts, photos, weekly review, PIN lock)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `sw.js`: make it installable and usable offline. `sw.js` has a `VERSION` string (currently `training-v7`). Raise it with every change so phones pick up the new files

## Run it on this PC
From this folder: `python -m http.server 8765 --bind 127.0.0.1`, then open http://127.0.0.1:8765/index.html

Demo mode: add `?date=YYYY-MM-DD` to the address (for example `index.html?date=2026-12-31`). It overrides today's date, uses separate storage and shows "DEMO DATE", so test entries never touch real data.

## Update the live app
1. In the GitHub repo `training-log`, choose Add file, then Upload files.
2. Drag in the changed files (usually `index.html` and `sw.js`) and choose Commit changes.
3. Wait 1-2 minutes. Force-close the app on the phone and reopen it.

Updates replace code only. Logs and photos stay in the phone's browser storage.

## Install on the iPhone
The live app is on GitHub Pages (HTTPS), which gives offline mode and a lasting install. In Safari: Share, Add to Home Screen. Data is per device and per address. Changing the address starts with empty data, so use Settings, Export backup first.

## What it does
- **Today:** check-in (time asleep, sleep quality, energy, soreness, sick, location, minutes) changes the plan using the rules in section 9 of the plan. Also shows a Tomorrow card (session, time estimate, first three exercises with suggested weights, when to leave home) and a This week strip (Mon-Sun, today highlighted, check marks on logged days)
- **Workout:** warm-up and mobility checklists, set logger with weight, reps and effort (Easy, Right, Hard, Missed), rest timer, foot pain 0-10, how-to text and video search link on each move, double progression, and auto-adjust of the remaining sets after an Easy or Missed set
- **Progress:** weight and waist trend with goal lines, estimated 1-rep max for the big four, hard sets per muscle group against the 10-14 target, history
- **Photos:** posture photos (front, back, side) stored on the device only, before/after compare with a guide line, Share button to send a photo out, monthly reminder
- **Review:** weekly summary text to paste into Claude, plus MFP weekly averages
- **Settings:** start date, goal weight and waist, PIN lock, auto-lock time, backup export and import

## Check-in rules in brief
- Sleep under 6 h or energy 2: one fewer set, 2-3 reps in reserve
- Sleep under 5 h or energy 1: the lift becomes a walk
- Sick: rest, or an optional 20-minute easy walk
- Soreness 4 or 5: loads at 90%
- Hotel: dumbbell and machine versions. No gym: home circuit
- 45 minutes: first 5 exercises. 30 minutes: first 3

## Known limits
- No incline walking in Phase 1 (PT advice)
- No Apple Health import yet. Sleep hours are typed in
- Starting weights for the big four are placeholders from your 2019 numbers. Adjust them in the first session
- Weeks 1-12 only. Phase 2 is not written
- No cloud sync. Clearing Safari website data erases the log, so export a backup weekly
- Photos are not part of the JSON backup. Use Share on each photo you want to keep
- Tomorrow's weights use your latest logged session, so they change after you log today. The morning check-in can also change tomorrow's plan
- No push notifications (unreliable for installed iPhone web apps)

## App lock
Optional 4-digit PIN in Settings. The PIN is hashed with a salt and kept on the device. It locks the screen only and does not encrypt data. The app covers the screen in the app switcher and locks after the time you choose (default 15 minutes). Five wrong tries lock it for 30 seconds. Forgot PIN erases the app's data (logs, settings, photos), so export a backup and use Share on photos first.

## Hosting
Published from a personal GitHub Pages repository. The site is public and holds only the code, which includes personal program details. Logs, photos and the PIN stay in the browser storage of the phone. The page carries a `noindex` tag so search engines skip it.
