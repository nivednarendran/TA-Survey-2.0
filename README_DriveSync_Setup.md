# TA Field Survey v2 — with Google Drive sync

An updated, single-page version of the TA Field Survey app. It keeps everything the
original did — **Form A**, **CPTED** (NS/AC/TD/MT, weighted 30/25/25/20, live score),
**Photographic** records, the full **IQ-30** interview, Excel export, offline use and
"add to home screen" — and adds **Google Drive sync** so records survive a lost phone
and merge across devices.

## Files in this folder
- `index.html` — the whole app (no build step).
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` — PWA shell (offline + installable).
- `README_DriveSync_Setup.md` — this file.

## How sync works
Records are saved on the device first (works fully offline). When you connect a Google
account, the app reads/writes **one file, `ta-survey-data.json`, in your Drive**, merging
records by unique ID and last-edit time. Open the app on another device, connect the same
account, and the data appears. Photos are auto-resized (max 1280 px, JPEG) and travel
inside that file. The app uses the least-privilege **`drive.file`** scope, so it can only
see the one file it creates — not the rest of your Drive.

## One-time setup (≈10 minutes)
You need a free Google OAuth **Client ID**. Do this once:

1. Go to **console.cloud.google.com** → create (or pick) a project.
2. **APIs & Services → Library →** enable **Google Drive API**.
3. **APIs & Services → OAuth consent screen:** choose *External*, fill the app name and
   your email, add yourself (and any field collectors) under **Test users**. (You can stay
   in "Testing" mode — no Google verification needed for a small team.)
4. **APIs & Services → Credentials → Create credentials → OAuth client ID → Web application.**
5. Under **Authorised JavaScript origins** add the exact origin where the app is hosted, e.g.
   - `https://nivednarendran.github.io`  (GitHub Pages)
   - `http://localhost:8000` (if testing locally)
6. Copy the **Client ID** (looks like `1234-abc.apps.googleusercontent.com`).
7. Open the app → tap **☁** → paste the Client ID → **Connect & Sync** → choose your Google
   account and approve. The header chip turns **☁ Drive**. That's it — the ID is remembered
   on the device.

> Note: the Client ID is not a secret; it is safe to keep in the app/settings. Each collector
> connects with their own Google account but writes to **their own** Drive copy. For a shared
> team dataset, have everyone connect the **same** Google account, or share the resulting
> `ta-survey-data.json` and use the JSON export/import.

## Deploy to GitHub Pages
1. Put these files in your repo (e.g. replace the contents of `TA-survey-app/`, or use a new
   `TA-survey-app-v2/` folder).
2. Commit and push; GitHub Pages serves them at `https://<user>.github.io/<repo>/`.
3. Make sure that exact origin is listed in step 5 above.

## Notes & limits
- Sync is automatic (a few seconds after each save) once connected, plus a **Sync now** button.
- Conflict handling is **last-edit-wins per record** and **union across devices** — nothing is
  silently deleted by another device; a record removed only via **Clear all local data** is
  removed locally (the Drive copy is replaced on the next sync from that device).
- The street/segment list (34 streets · 847 segments) is embedded and matches the study-area
  inventory. Edit the `STREETS` object near the top of `index.html` to change it.
- Excel export produces sheets *FormA / CPTED / Photos / Interviews* (the Photos sheet carries
  metadata and a photo count, not the images).
- Everything is client-side; there is no server and no analytics.
