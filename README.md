# Caddie – on-course shot logger

A single web page you run in Safari on the iPhone. It shows the course map from
OpenStreetMap with your live GPS position, front/centre/back distances to the
green, a tap-to-set target, club buttons and a **HIT** button. It exports
`caddie_YYYYMMDD_HHMM.csv`, which module 1 of the pipeline reads.

Files in this folder (all needed on the website):

| File | What it is |
|---|---|
| `index.html` | the app |
| `course.json` | the course map, made by `tools/fetch_course.py` |
| `leaflet.js`, `leaflet.css` | map library (Leaflet 1.9.4, BSD-2, see LEAFLET-LICENSE.txt) |
| `sw.js` | makes the app work offline once loaded |
| `manifest.webmanifest`, `icon-*.png` | Home Screen app icon |
| `SHORTCUT.md` | the backup iOS Shortcut design (not needed on the website) |

## 1. Make the course file (Mac)

```bash
cd ~/golf-cinematic && source .venv/bin/activate
python tools/fetch_course.py --name Whittlebury --near 52.0785,-0.9915
```

## 2. Desk test on the Mac (no GPS needed)

```bash
cd ~/golf-cinematic/logger
python -m http.server 8000
```
Open **http://localhost:8000/?sim=1** in Safari or Chrome. Tap **📍**, then tap the
map to "stand" somewhere. Tap 📍 again, then tap the map to set a target. Pick a
club → **HIT**. Press Ctrl+C in Terminal to stop the server.

## 3. Publish on GitHub Pages (free HTTPS)

Safari only gives GPS to `https://` pages, so the app has to be hosted.

1. Go to **github.com/new**. Repository name: `golf-caddie`. Choose **Public**
   (free Pages needs a public repo; it only contains code and public OSM map data,
   never your shots). Click **Create repository**.
2. On the new repo page click **uploading an existing file**.
3. In Finder open `~/golf-cinematic/logger`, press **⌘A** and drag everything into
   the browser. Click **Commit changes**.
4. Repo **Settings** → **Pages** → *Build and deployment* → Source **Deploy from a
   branch** → Branch **main**, folder **/ (root)** → **Save**.
5. Wait 1–2 minutes. Your app is at **https://YOUR-USERNAME.github.io/golf-caddie/**.

To update later (e.g. a new `course.json`): **Add file → Upload files**, drop the
changed files, commit. Open the app twice on the phone to pick up the update
(the first open refreshes the offline copy).

## 4. Install on the iPhone

1. iPhone **Settings → Privacy & Security → Location Services** → on.
   Scroll to **Safari Websites** → **While Using the App**, **Precise Location on**.
2. Open the URL in **Safari** → allow location when asked.
3. **Share** button → **Add to Home Screen** → Add.
4. Open **Caddie from the Home Screen icon** and allow location again (the Home
   Screen app asks separately). Use this icon from now on.

## 5. Using it on the course

- **Before each shot:** tap the club, and optionally tap the map where you're aiming
  (red dot). Tap the red "Target" box to clear it.
- **Right after the shot, standing where you hit:** tap **HIT**.
- **Ball here:** use only if you want to record where a ball ended up without
  hitting from there (lost ball, penalty drop, or the last putt if you like).
- **Undo** removes the last HIT. **Log** lets you change a club or delete a row.
- The hole number moves on automatically when you hit from a new tee. ◀ ▶ fix it
  by hand. Tap the hole name to lock a specific OSM hole if detection is wrong.
- **Export CSV** after every few holes. It opens the share sheet: **Save to Files**
  or **AirDrop** to the Mac. The red badge counts rows not yet exported.
- ⚙︎ → *Keep screen on* stops the phone locking (uses more battery).
- ⚙︎ → *New round* clears the log (it warns you if anything isn't exported).

Map data © OpenStreetMap contributors (ODbL).
