# Girirajsinh Gohil Portfolio — PWA package

## Included
- `index.html` with PWA metadata and service-worker registration
- `manifest.webmanifest`
- `service-worker.js` with app-shell caching and offline navigation fallback
- `assets/icons/icon-192.png` and `icon-512.png`

## Important: add the original site assets
The HTML supplied for this update references:
- `assets/css/style.css`
- `assets/js/main.js`

Those two files were not included in the supplied HTML source. Copy your existing `assets/css/style.css` and `assets/js/main.js` into the matching paths in this package before deployment. Keep any other referenced images/fonts/assets in their original relative paths.

## Deploy
1. Upload the contents of this folder to the same web root as your portfolio.
2. Serve the site over HTTPS (or `localhost` during development).
3. Open the site once while online, then reload. The service worker will cache available same-origin app-shell files.
4. In Chrome/Edge, use the browser's Install app option when offered. On iOS, use Share → Add to Home Screen.

## Updating the site
When you change cached files, increment `CACHE_NAME` in `service-worker.js` (for example, `girirajsinh-portfolio-v2`) so returning visitors receive the new cache.
