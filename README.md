# VINYL SELECTOR — GitHub Pages bundle

## Publish (one time)
1. Create a new GitHub repository, e.g. `vinyl-selector`.
   - Free account: repo must be **public** for Pages (anyone with the link can see the collection, incl. values/notes).
   - GitHub Pro: private repo works too.
2. Upload every file in this bundle to the repo root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. Wait ~1 minute. Your app is at `https://<your-username>.github.io/vinyl-selector/`

## Install on the tablet
Open that URL in Chrome (Android) or Safari (iPad) → menu **Add to Home screen** / **Install app**.
It launches full-screen with the vinyl icon. Cover fixes you make are stored on the tablet against this address and survive updates.

## Update later
Replace `index.html` in the repo with the regenerated one (same filename). The tablet picks it up on next launch; cover fixes are kept.
