# France Region Browser (Android / Jetpack Compose)

A lightweight, isolated Android WebView browser written in Kotlin with Jetpack Compose, designed for managing a French TikTok account while connected to a France VPN.

## Key Features

- **Isolated WebView**: JavaScript, DOM storage, WebDatabase, and cookies enabled for smooth scrolling, login, and uploads. Deep links (`tiktok://`, `tel:`, `geo:`) are blocked so traffic stays isolated.
- **French Request Headers**: `Accept-Language: fr-FR,fr;q=0.9,en;q=0.5` sent on top-level navigations and intercepted main-frame GET requests (while letting POST/multipart video uploads pass directly through Chromium).
- **Pre-Script JS Locale & Timezone Overrides**: Uses `WebViewCompat.addDocumentStartJavaScript` (with `onPageStarted` and `onPageCommitVisible` fallbacks) to set:
  - `navigator.language = "fr-FR"`
  - `navigator.languages = ["fr-FR", "fr"]`
  - `Intl.DateTimeFormat` default locale to `"fr-FR"` and timezone to `"Europe/Paris"`
  - `Date.prototype.getTimezoneOffset()` aligned to Europe/Paris CET (-60) / CEST (-120)
  - `navigator.geolocation` stubbed to return `PERMISSION_DENIED`
- **Zero Location or SIM Permissions**: Only `INTERNET`, `READ_MEDIA_VIDEO`, and legacy `READ_EXTERNAL_STORAGE` (`maxSdkVersion="32"`) are requested.
- **Video Upload Support**: Full `onShowFileChooser` integration with Android's system video picker.
- **Dark TikTok-Inspired UI**: `#121212` background with compact toolbar (Back, Forward, Reload, Upload shortcut, Menu) and bottom sheet containing the France VPN reminder banner, **Check My IP & Location** links (`whoer.net` / `ipinfo.io`), and **Clear Cache & Cookies**.

## How to Build in Android Studio

1. Download the ZIP archive and extract it into a folder named `FranceRegionBrowser`.
2. Open **Android Studio Ladybug (2024.2+)** and select **Open** -> choose the extracted folder.
3. Let Gradle sync (requires JDK 17 and Android SDK 35).
4. Connect an Android device (API 26+) or start an emulator.
5. Click **Run** or run `./gradlew assembleDebug` in the terminal.

## Pre-Login Checklist

1. Connect your VPN to a **France (Paris/Marseille)** server.
2. Open **France Browser** -> tap the Menu icon -> tap **Check My IP & Location (Whoer)**.
3. Confirm your IP shows **France**, language shows **fr-FR**, and timezone shows **Europe/Paris**.
4. Return to **TikTok France Explore** to sign in or upload videos.
