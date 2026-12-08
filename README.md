# Musahommat

Simple pattern-based music maker. Place notes on a grid, build longer songs bar by bar, pick drum kits and synth sounds. Everything is generated in the browser, no sample files.

(c) Pete Jauhiainen

## Files

- `index.html` is the whole app. For updates, upload a new `index.html`.
- `package.json`, `capacitor.config.json` and `.github/workflows/build-apk.yml` build an Android APK on GitHub Actions.

## Build the APK

1. Upload all files to the repository (the workflow file must be at `.github/workflows/build-apk.yml`).
2. Open the Actions tab and wait for "Build APK" to finish (or run it with "Run workflow").
3. Open the finished run and download the `Musahommat-apk` artifact, unzip it, and install `app-debug.apk`.

## Run in a browser

Open `index.html` in any modern browser, or turn on GitHub Pages for the repository.
