# kartavyeah.com — KARTAVYEAH! studio site

Static single page. No build step: open `index.html` or serve the folder.

```bash
cd ~/Desktop/Github/kartavyeah.com && python3 -m http.server 8080
# → http://localhost:8080
```

## Links (one place)

All Shabdkhoj links are driven by the `SHABDKHOJ_URL` const at the bottom of
`index.html` (`https://shabdkhoj.kartavyeah.com`). All Swife links are driven by
`SWIFE_URL` (`https://swife.kartavyeah.com`) next to it — static buttons use
`data-shabdkhoj-link` / `data-swife-link`, and the Swife shelf tool links are
built from `SWIFE_URL` + route path. Swap a URL once and every button updates.

## Assets

- `assets/shabdkhoj.png` — real gameplay capture from Shabdkhoj-web (1280×633).
  Re-capture: run Shabdkhoj-web dev server (proxied API), play a guess, screenshot.
- `assets/swife-knife.js` — the Swife web build's Three.js knife scene
  (`Swife/web/dist/three/knife.js`, ~152 KB gzip, Three.js bundled). Copied as-is
  except the logo texture path, repointed from `./icons/logo-mark.png` to
  `./assets/swife-mark.png`. Re-copy from Swife after rebuilding `build:web`.
  Loaded lazily when the Swife section nears the viewport; pauses off-screen and
  falls back to the poster when WebGL is unavailable.
- `assets/swife-knife-poster-desktop.jpg` (1072×620) and
  `assets/swife-knife-poster-mobile.jpg` (652×1400) — static fallback stills of
  the same 3D knife, rendered from `swife-knife.js` on the same studio stage
  (shown before WebGL paints, and when WebGL / the chunk is unavailable).
- `assets/swife-mark.png` — Swife logo mark (from `Swife/web/dist/icons/`).
- `assets/logo-combo-dark.svg` — master lockup (V3 runner mark + KARTAVYEAH!
  wordmark). Also inlined in the nav of `index.html` (IDs prefixed `lg`
  to avoid collisions).
- `assets/mark-k-solid.svg` — the V3 runner mark alone; also the favicon.

## Deploy (suggested)

Any static host: GitHub Pages / Cloud Storage + CDN / Cloud Run (nginx).
Custom domain: `kartavyeah.com`; map `shabdkhoj.kartavyeah.com` → Shabdkhoj-web
Cloud Run service and `swife.kartavyeah.com` → the Swife web/PWA static build.
