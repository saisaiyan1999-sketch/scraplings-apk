# SCRAPLINGS — Android APK Build Kit

This folder packages the latest **`SCRAPLINGS`** (`v2.4.0`) with mobile-ready touch controls, notch safe-area padding, a landscape prompt, offline Service Worker, PNG app icons (`192×192` & `512×512`), Capacitor config, and a GitHub Actions cloud APK builder.

## Option 1 — Easiest (Zero Installs: GitHub Actions Cloud APK)
1. Create a new repository on **GitHub**.
2. Upload **everything inside this `android-apk-kit` folder** (including the hidden `.github/workflows/build-apk.yml` folder).
3. Go to the repo's **Actions** tab → click **Build Android APK** (runs automatically on push, or click **Run workflow**).
4. Once green (~3 minutes), download **`scraplings-debug-apk`** from **Artifacts**, unzip it, copy `app-debug.apk` to your Android phone, and install it!

## Option 2 — Local Build (Android Studio + Node.js)
1. Install **Node.js (LTS)** and **Android Studio**.
2. Open PowerShell inside this `android-apk-kit` folder and run:
   ```powershell
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Your APK will be at `android/app/build/outputs/apk/debug/app-debug.apk`.
   - *(Tip: set `android:screenOrientation="sensorLandscape"` on `.MainActivity` inside `AndroidManifest.xml` to lock landscape mode.)*

## Option 3 — Fast No-Code Wrapper (PWABuilder / VoltBuilder)
- Host the `www/` folder (for example on GitHub Pages or Netlify) and paste the link into **pwabuilder.com** → **Package for Stores → Android APK**.
- Everything PWABuilder expects (`manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) is already included!

## Updating the Game Later
Whenever you update the root `index.html`, copy it into `www/index.html` (keeping the mobile `<meta>` tags, `rotate-hint` banner, and `sw.js` snippet), then rebuild.
