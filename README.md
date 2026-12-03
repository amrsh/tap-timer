# Tap Timer

A countdown timer for iPhone that records a timestamp for every screen tap, plays a soft click for each one, sounds a chime alarm at the end, and analyzes the intervals between taps. Every session is saved to an on-device History.

It is a static PWA: `index.html`, `manifest.webmanifest`, `sw.js` and icons. There is no backend, and all data stays on the phone, in IndexedDB.

## Install on iPhone

1. Open the GitHub Pages URL in Safari.
2. Tap Share, then Add to Home Screen.
3. Always launch from the Home Screen icon. The Home Screen app and Safari keep separate data.

## Deploy

Push to `main` with GitHub Pages enabled (Settings → Pages → Deploy from branch `main`, folder `/`). The service worker serves the cached copy and fetches updates in the background, so a new deploy appears on the second launch after you push.
