# Ironlog — standalone install

Seven files, no build step, no server code. Upload the folder to any static host over HTTPS, open it in Chrome on your phone, and install it.

## 1. Put it online

Pick whichever you prefer. All three are free and HTTPS by default, which the install prompt requires.

**Netlify Drop** — the fastest. Go to `app.netlify.com/drop` and drag this folder onto the page. You get a URL immediately.

**Cloudflare Pages** — `dash.cloudflare.com` → Workers & Pages → Create → Pages → Upload assets. Drag the folder, deploy.

**GitHub Pages** — create a repo, upload these files to the root, then Settings → Pages → source `main` / root. Live in a minute at `yourname.github.io/reponame/`. Paths are relative, so a subdirectory works fine.

Opening `index.html` straight off your file system will *not* work — service workers require `http://localhost` or HTTPS.

## 2. Install on Android

1. Open the URL in Chrome.
2. Menu (⋮) → **Add to Home screen** → Install.
3. Launch from the icon. It opens full screen with no browser chrome.

On iPhone, use Safari → Share → Add to Home Screen. (Chrome on iOS can't install PWAs.)

## 3. Offline

The service worker caches the app on first load, so it runs with no connection — useful in gym basements. After you redeploy an update, close and reopen the app once to pick it up.

## Your data

Workouts are stored in this browser's `localStorage`, on this device only. Two consequences worth knowing:

- **Nothing syncs.** Logging on your phone won't show up on your laptop.
- **Clearing browsing data wipes it.** Installed PWAs are generally left alone by "clear cache", but "clear all site data" removes it.

So use the backup: **Split → Preferences → Export file** writes a `.json` you can keep in Drive, and **Import file** restores it, including on another device. Worth doing monthly.

## Files

| File | Purpose |
|---|---|
| `index.html` | Shell, theming, safe-area handling, service worker registration |
| `app.js` | The app with React bundled in (offline, no CDN) |
| `manifest.webmanifest` | Name, icons, standalone display — what makes it installable |
| `sw.js` | Offline cache. Bump `CACHE = "ironlog-v1"` when you change files |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Launcher icons |

## Rebuilding after edits

Source is `src/app.jsx` (included alongside this folder). With Node installed:

```bash
npm install react react-dom esbuild
npx esbuild src/app.jsx --bundle --minify --format=iife --jsx=automatic --target=es2019 --outfile=dist/app.js
```

Then bump the cache name in `sw.js` and redeploy.
