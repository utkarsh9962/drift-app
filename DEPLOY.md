# Drift PWA — Deployment Guide

## Files in this folder
- `index.html` — The full app (PWA-ready)
- `manifest.json` — App identity for iOS/Android
- `sw.js` — Service worker (offline support)
- `icon-192.png` — App icon (home screen)
- `icon-512.png` — App icon (splash screen)

## Deploy in 2 minutes with Netlify Drop

1. Go to **https://app.netlify.com/drop** in your browser
2. Drag the entire **drift-pwa folder** onto the page
3. Netlify gives you a URL instantly — e.g. `drift-abc123.netlify.app`

## Add to iPhone Home Screen

1. Open your Netlify URL in **Safari** on iPhone (must be Safari, not Chrome)
2. Tap the **Share** button (box with upward arrow) at the bottom
3. Scroll down → tap **Add to Home Screen**
4. Name it **Drift** → tap **Add**

Drift now appears as a full-screen app with no browser bar!

## Custom domain (optional, free)

In Netlify dashboard → Domain settings → Add custom domain
e.g. `drift.yourdomain.com`

## What works offline

Everything! The service worker caches the full app on first visit.
Sounds, games, lullaby, breathing — all work without internet.
(Google Fonts will use cached version after first load)
