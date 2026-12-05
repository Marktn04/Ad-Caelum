# Ad Caelum

*Toward Heaven* — a guided Rosary and saint devotions app. Installable as a PWA and works offline.

## Features
- **Guided Rosary** — step through every prayer with an interactive bead tracker, the day's mysteries, Scripture references, fruits and short meditations.
- **Latin Rosary** — the full Rosary in Latin with an ecclesiastical pronunciation guide under every word (stressed syllable in CAPITALS) and an optional English translation.
- **Saint devotions** — 19 saints with feast days, patronages, short biographies, prayers, favorites and a 9-day novena tracker.
- **Prayer library** — traditional prayers in English and Latin.
- **Daily streak**, resume where you left off, upcoming feast on the home screen.

## Install on your phone
- **Android / Chrome / Edge:** open the site and tap **Install**.
- **iPhone:** open in Safari → Share → **Add to Home Screen**.

## Deploy
Static site with no build step.

**Render:** New → **Blueprint** → select this repo → Apply (uses `render.yaml`).
Or New → **Static Site**, build command empty, publish directory `.`.

## Project structure
```
index.html             app (HTML, CSS, JS in one file)
manifest.webmanifest   PWA manifest
sw.js                  service worker (offline cache)
icons/                 app icons
render.yaml            Render Blueprint
```

Traditional prayer texts are in the public domain. Reflections, biographies and saint prayers were written for this app.
