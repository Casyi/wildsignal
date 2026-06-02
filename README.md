# WildSignal — Meta Ray-Ban Display web app

A creature-catcher for Meta Ray-Ban Display glasses. Uses the Neural Band
(arrow/Enter input), motion sensors (compass + accelerometer), and phone GPS.

## Deploy to GitHub Pages (free, recommended)

1. Create a new **public** repo at github.com (e.g. `wildsignal`).
2. Upload `index.html` (the file in this folder) to the repo root.
   - Web UI: repo → **Add file** → **Upload files** → drag `index.html` → **Commit**.
3. Repo → **Settings** → **Pages**.
4. Under **Build and deployment**, set **Source: Deploy from a branch**,
   **Branch: main**, folder **/(root)** → **Save**.
5. Wait ~1 minute. Your URL appears at the top of the Pages settings:
   `https://<your-username>.github.io/wildsignal/`
6. That URL is HTTPS — paste it into the Meta AI app
   (App Settings → App Connections → Web Apps → Add a Web App).

## Deploy to Vercel (free Hobby tier; allows private repos)

Option A — no Git needed:
1. Go to vercel.com, sign up (free).
2. **Add New… → Project → Deploy** and drag this folder in, OR
   import a GitHub repo containing `index.html`.
3. No framework, no build command — it's static. Click **Deploy**.
4. Vercel gives you `https://<project>.vercel.app` — use that in the Meta AI app.

Note: Vercel Hobby is non-commercial use only.

## Updating later
Re-upload / push a new `index.html`. The URL stays the same, so your
glasses keep the app pinned and your Field Log (localStorage) persists.
