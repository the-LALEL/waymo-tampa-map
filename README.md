# Waymo Tampa PWA Bundle (Dec 8, 2026 — 91.2 sq mi)

## 1. Zero-Click GitHub Pages Deployment
1. Create a public GitHub repo (e.g., `waymo-tampa-map`) with `autoInit: true`.
2. Upload all files in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `waymo_tampa_dec2026.geojson`, `waymo_tampa_dec2026.kml`) to `main`.
3. Create a `gh-pages` branch from `main`. GitHub Pages goes live in ~15–30 seconds at:
   `https://the-LALEL.github.io/waymo-tampa-map/`

## 2. Install on Pixel 10 Pro XL (Chrome)
1. Open the live GitHub Pages URL in Chrome on your Pixel 10 Pro XL.
2. Tap **Menu (⋮) → Add to Home screen → Install**.
3. Now you get:
   - **Live GPS ("GPS" button):** Instant "Am I inside the Waymo zone?" check + dashed curb-hop line.
   - **Android Share Target:** In Google Maps, tap **Share → Waymo Tampa** on any place to check eligibility & trip ETA automatically.
   - **Share ETA:** Tap **Share ETA** inside the trip card to share a ready-made surface-street ETA update.

## 3. Home Assistant Green & Google My Maps
- **Google My Maps:** Import `waymo_tampa_dec2026.kml` directly into a custom map layer.
- **Home Assistant Green:** Point any GeoJSON / REST sensor at your hosted `https://the-LALEL.github.io/waymo-tampa-map/waymo_tampa_dec2026.geojson`.
