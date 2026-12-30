# Install & Auto-Updates Guide

[â† Back to README](../README.md)

## Package Name Change (`com.vistaar.tv` â†’ `com.cinex.tv`)

Starting with **CineX v1.0.0 (`versionCode = 7`)**, the Android application ID is **`com.cinex.tv`**.

> **Important:** Android strictly identifies apps by package name. An older `com.vistaar.tv` installation **cannot** auto-update into `com.cinex.tv`. Install **`CineX-1.0.0.apk`** once manually (and uninstall the old app afterward). From v1.0.0 onward, every update pushed to this repo updates **`com.cinex.tv`** cleanly in-place.

---

## Installing on Android TV

### Option A: USB / File Manager
1. Download **`CineX-1.0.0.apk`** from [GitHub Releases](https://github.com/67-aadi-99/CineX/releases).
2. Copy it to a USB drive or download it via your TV browser / Downloader app.
3. Open the APK and allow **Install unknown apps** when prompted.

### Option B: ADB Sideload
```bash
adb install -r CineX-1.0.0.apk
```

---

## Verifying File Integrity (SHA-256)

Check your downloaded `CineX-1.0.0.apk` against `update.json`:

```powershell
Get-FileHash .\CineX-1.0.0.apk -Algorithm SHA256
```

Current release **`v1.0.0` (`versionCode: 7`)** SHA-256:
```text
487aa5e6a9bc7be22b2f8db3cb76914c53174ae44cb07111a0318038f30a1cc4
```

---

## How Automatic Updates Work

Inside **CineX**, `Updater.kt` checks `https://github.com/67-aadi-99/CineX` automatically once every 12 hours (or anytime from **Settings â†’ About â†’ Check for updates**):

1. `https://raw.githubusercontent.com/67-aadi-99/CineX/main/android/update.json` (TV) or `android-phone/update.json` (Phone)
2. `https://raw.githubusercontent.com/67-aadi-99/CineX/main/update.json` (shared fallback)
3. `https://api.github.com/repos/67-aadi-99/CineX/releases/latest` (fallback to latest `.apk` release asset)

Before handing the downloaded APK to the Android installer, CineX verifies the **SHA-256 checksum** matches the manifest.

---

## Publishing a Future Release

1. Increment `versionCode` and `versionName` in `app/build.gradle.kts`.
2. Build the APK (`.\gradlew.bat assembleDebug --no-daemon`).
3. Create a new GitHub Release tag (e.g. `v1.1.0`) and attach the APK.
4. Update `update.json`, `android/update.json`, and `android-phone/update.json` with the new `versionCode`, `versionName`, `notes`, download `url`, and lowercase `sha256`.
