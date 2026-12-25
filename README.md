# Training app (MVP v0.1)

Single-user web app for the 12-week plan in `../Fitness Plan v0.1 - DRAFT.md`. No accounts, no server, no network calls. All data lives in the browser's localStorage on the device that uses it.

## Files
- `index.html`: the whole app (program engine, check-in rules, set logger, rest timer, progress, weekly review)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `sw.js`: make it installable and usable offline

## Run it on this PC
From this folder: `python -m http.server 8765 --bind 127.0.0.1`, then open http://127.0.0.1:8765/index.html

## Put it on your iPhone
The app must be served over HTTPS for offline mode and a lasting install. Options, cheapest first:
1. Private Claude artifact (the app is one HTML file). Opens from your claude.ai login. Not tested yet
2. Free static host (GitHub Pages, Netlify, Cloudflare Pages). Public URL, but the app holds no data: your data stays on your phone
3. Same Wi-Fi only: serve from this PC and open `http://<PC address>:8765` on the phone. Works for a trial, no offline mode

Then in Safari: Share, Add to Home Screen. Data is per device and per address. Changing the address starts with empty data, so use Settings, Export backup first.

## What it does
- Today: 5-tap check-in (sleep, energy, soreness, location, minutes, sick) changes the plan using the rules in section 9 of the plan
- Workout: set logger with weight, reps, effort, rest timer, foot pain 0-10, double progression suggestions
- Progress: weight and waist trend, estimated 1-rep max for the big four, hard sets per muscle group, history
- Review: weekly summary text to paste into Claude, plus MFP weekly averages
- Settings: start date, backup export and import

## Known limits
- Not yet tested on a real iPhone, and offline mode is untested (the preview pane blocked service worker registration)
- No Apple Health import yet. Sleep hours are typed in
- Starting weights for the big four are placeholders from your 2019 numbers
- Weeks 1-12 only. Phase 2 is not written
- No cloud sync: clearing Safari website data erases the log, so export backups weekly

## App lock
Optional 4-digit PIN in Settings. The PIN is hashed and kept on the device. It locks the screen only and does not encrypt data. Forgot PIN erases the app's data (logs, settings, photos), so export a backup and use Share on photos first.

## Hosting
Published from a personal GitHub Pages repository. The site is public and holds only the code. Logs, photos and the PIN stay in the browser storage of the phone.
