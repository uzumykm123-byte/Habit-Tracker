# Steady Path

An organised routine tracker: daily checklist with streaks, calendar, journal, mood, weekly review and a phased roadmap.
It runs as a website (GitHub Pages) and as an Android app (an APK that opens the live site).

## How updates reach the phone

1. Change something in `www/` and push to `main`.
2. The **Deploy site** workflow publishes it to GitHub Pages.
3. The installed app loads the live site, so the phone updates on its own. No reinstall.

The **Build APK** workflow only needs to run when the native shell changes (icon, name, `capacitor.config.json`).
Run it from the Actions tab, then download `app-debug.apk` from the **Releases** page on your phone.

## Install on Android

1. On the phone, open the repo's **Releases** page and download `app-debug.apk`.
2. Open it. Android will ask to allow installs from your browser. Allow it for this install.
3. Open Steady Path from your app drawer.

Quicker alternative with no APK: open the site in Chrome and choose **Add to Home screen**.

## Where data lives

Progress is saved in the app on your phone (browser storage). It is not synced between devices yet.
Uninstalling the app or clearing its data erases it.

## Layout

- `www/` the web app (single `index.html`, manifest, service worker, icons)
- `capacitor.config.json` the Android shell; `__PAGES_URL__` is filled in by the workflow
- `.github/workflows/pages.yml` deploys the site
- `.github/workflows/apk.yml` builds the APK
