Sissy Workout Roulette v2.9 — Complete Install Package
=====================================================

Included Files:
  - index.html      Main single-file app (with manifest + service worker wired up)
  - manifest.json   PWA web app manifest for home-screen install
  - sw.js           Offline service worker (caches app for offline use)
  - logo.png        Full-resolution SWR logo (no version text)
  - icon-192.png    192x192 app icon
  - icon-512.png    512x512 app icon
  - README.txt      These instructions

How to Install:
  1. Unzip all files into a single folder on your phone, PC, or web host (GitHub Pages / Netlify / TrueNAS).
  2. For full PWA install ("Add to Home Screen" / offline caching), serve the folder over HTTPS or localhost:
       - Python quick test: python3 -m http.server 8080
       - Then open http://localhost:8080 in Chrome/Edge/Safari and tap "Install" / "Add to Home Screen".
  3. You can also open index.html directly in a browser without a server—all features work via localStorage.
