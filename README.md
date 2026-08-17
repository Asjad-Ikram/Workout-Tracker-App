# Ironlog

A workout tracker built around three things: the split you actually run, the weight you're actually lifting, and whether today beat last time.

Installable as a home-screen app, works offline, no account, no server.

---

## What it does

**Build your split, not someone else's.** Start from a template — Bro split, Push/Pull/Legs, Upper/Lower, Full body — or lay out a blank week yourself. Every day gets a name, its muscle groups, and an exercise list with sets and rep targets.

**Pick exercises from a library.** Around 100 lifts grouped by muscle, searchable by either name or muscle group ("biceps" lists every curl). Anything missing can be added as a custom exercise.

**Swap days when life happens.** Shoulders on Wednesday, rest Thursday — or the reverse. Drag a day by its handle onto another to trade places, or tap the handle then tap the target day on mobile. It moves the plan, not your logged history.

**One working weight per exercise.** Set it once in the card corner; the working sets below are just reps and a checkmark. Changing it corrects every set in that exercise.

**Plate math, built in.** Under each working weight is a strip showing the plates to load per side, in competition colours (red 25, blue 20, yellow 15, green 10, white 5). It also warns when a target weight isn't reachable with standard plates. Bar weight is configurable.

**Warm-ups stay out of the way.** They live in a collapsed drawer, and opening it suggests a ramp — 50% × 10, 70% × 6, 85% × 3, snapped to the nearest plate increment — which you can log with one tap. Warm-up sets never count toward PRs or volume.

**PRs detect themselves.** Any completed working set that beats your best weight on a lift is recorded automatically, flashes on the row, and marks the day in the calendar. No manual entry.

**Rest timer.** Starts when you check off a working set. 60/90/120/180 seconds, with a beep and a vibration when time's up.

**History and progress.** A month calendar of training days with PR days marked, plus a searchable exercise list showing each lift's current working weight and PR side by side. Tap any lift for its weight trend and estimated 1RM over time.

---

## Install on your phone

The app must be served over HTTPS — service workers won't run from a `file://` path, so opening `index.html` off your storage will not work.

### Host it

**GitHub Pages** (free, permanent URL)

1. Create a **public** repository. Pages requires public on the free plan.
2. Upload the contents of this folder to the repository root — `index.html` should sit at the top level, not inside a subfolder.
3. **Settings → Pages → Build and deployment**: source `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
4. Wait about a minute for the deploy to go green under the **Actions** tab. Your URL appears at the top of the Pages settings: `https://YOURNAME.github.io/REPONAME/`

All paths in the app are relative, so serving from a subdirectory works without changes.

**Alternatives:** drag this folder onto [Netlify Drop](https://app.netlify.com/drop), or upload it to Cloudflare Pages. Both take under a minute and give HTTPS by default.

### Add to your home screen

- **Android:** open the URL in Chrome → ⋮ menu → *Add to Home screen* → Install. Launches full screen with no address bar.
- **iOS:** open in Safari (not Chrome — it can't install PWAs) → Share → *Add to Home Screen*.

Load it once while online so the service worker caches everything. After that it runs with no connection.

---

## Your data

Workouts are stored in the browser's `localStorage` on the device you're using. Nothing is uploaded anywhere, and there is no account.

Two consequences:

- **Nothing syncs.** Your phone and laptop keep separate logs.
- **Clearing all site data erases it.** Installed apps are usually spared by a routine cache clear, but not by "clear all site data".

So use the backup. **Split → Preferences → Export file** writes a JSON file you can keep in cloud storage; **Import file** restores it, including onto a different device. Worth doing monthly.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | Shell: theming, safe-area insets, service worker registration |
| `app.js` | The application, with React bundled in — no CDN, no network needed |
| `sw.js` | Offline cache. Bump `CACHE = "ironlog-v1"` on every change you deploy |
| `manifest.webmanifest` | Name, icons, standalone display — what makes it installable |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Launcher icons |
| `src/app.jsx` | Source. Single file: components, styles, and exercise library |

## Development

```bash
npm install react react-dom esbuild
npx esbuild src/app.jsx --bundle --minify --format=iife --jsx=automatic --target=es2019 --outfile=app.js
```

Then increment the cache name in `sw.js` and redeploy. Skipping that bump means the service worker keeps serving the old version and your changes won't appear.

The source is deliberately one file, with no framework beyond React and no CSS dependencies — styles are a single template literal at the bottom of `app.jsx`, keyed off CSS custom properties, so the whole palette can be changed in one place.

## Roadmap

Deliberately left out, in rough order of usefulness:

- Cross-device sync (needs a backend — Supabase's free tier would cover it)
- Per-exercise notes and RPE
- Drag-to-reorder exercises within a day
- Deload and progression suggestions based on logged performance
- Body weight and measurement tracking

## Licence

MIT. Do what you like with it.
