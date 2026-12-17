# ZENTRO app package

This project keeps the current ZENTRO website as its web app and provides build configuration for Android APK and Windows Setup.exe installers.

## What is included

- `index.html` — supplied ZENTRO source, updated with a messaging-first layout, sender names and avatars below messages, and Android/Windows download links.
- `capacitor.config.json` and `android-package.json` — Capacitor Android wrapper configuration.
- `desktop/` and root `package.json` — Electron Windows wrapper and NSIS installer settings.
- `.github/workflows/build-apps.yml` — GitHub Actions workflow that builds both installers.

## Download URLs used by the welcome page

- Android: `https://github.com/Konandevte/zentro/releases/latest/download/Zentro.apk`
- Windows: `https://github.com/Konandevte/zentro/releases/latest/download/Zentro-Setup.exe`

These URLs become active only after a GitHub Release contains both assets.

## Publish the installers

1. Upload/commit this project to the `Konandevte/zentro` repository, preserving the `.github/workflows` folder.
2. In GitHub, open **Actions** and run **Build ZENTRO Android APK and Windows Setup** once to verify the builds. A manual run uploads build artifacts to that workflow run.
3. To publish permanent download links, create and push a version tag such as `v1.0.0`. The workflow then builds both apps and attaches `Zentro.apk` and `Zentro-Setup.exe` to the GitHub Release.
4. Set the Cloudflare Worker to serve this updated `index.html` (the existing website remains the URL loaded by both wrappers).

## Important build notes

- The Android workflow currently creates a debug APK. It is installable for testing but is not a Play Store production-signed release. A production release needs a private signing key stored as protected GitHub Actions secrets and a separate signing step.
- The Windows workflow creates an x64 NSIS installer. It is not code-signed, so Windows may show its normal publisher warning until the app is signed with a trusted code-signing certificate.
- Both native apps load the hosted ZENTRO site at `https://zentro.konanwork99.workers.dev`. The website must remain online and compatible with mobile/desktop browsers.
- No iOS/iPhone build or download is included.
- This package does not include Supabase service-role keys. The existing browser publishable key remains in the web source as before.
