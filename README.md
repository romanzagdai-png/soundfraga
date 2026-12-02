# SOUNDFRAGA — PWA package

This package uses the uploaded `SOUNDFRAGA (5).html` as its application source.

## What was added
- `index.html` — the supplied app with only PWA metadata and service-worker registration added.
- `manifest.webmanifest` — installable app metadata.
- `service-worker.js` — app-shell caching for basic offline launch.
- `icons/` — 192px and 512px app icons.
- `.github/workflows/deploy-pages.yml` — automatic deployment to GitHub Pages on pushes to `main`.

The original app UI, CSS and application logic were not intentionally redesigned or rewritten.

## Publish with GitHub Pages
1. Create a new GitHub repository and upload the **contents** of this folder to its root.
2. In GitHub, open **Settings → Pages** and set the source to **GitHub Actions**.
3. Push/commit to the `main` branch (or run the workflow manually under **Actions**).
4. Wait for the `Deploy SOUNDFRAGA PWA to GitHub Pages` workflow to finish. GitHub will show the HTTPS site URL.

## Android installation
After deployment, open the HTTPS URL in Chrome on Android and use **Install app** / **Add to Home screen**. The PWA is installable without an APK.

## About a separate APK
A signed Android APK is a separate build step. The PWA must first have a stable HTTPS URL; then an Android Trusted Web Activity (TWA) can be configured for that exact URL. TWA also needs a package ID, signing key and a Digital Asset Links file hosted at `/.well-known/assetlinks.json`. These values are deliberately not invented or embedded here.

## Notes
- Supabase authentication, database calls, streaming and external APIs still require an internet connection.
- The service worker does not cache Supabase/API responses or audio files.
- If the GitHub repository is private or Pages is unavailable for the account/repository, use an HTTPS static host instead.
