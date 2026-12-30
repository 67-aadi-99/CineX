<p align="center">
  <img src="assets/banner.png" alt="CineX — Live TV · Movies · Shows" width="520" />
</p>

<h1 align="center">CineX</h1>

<p align="center">
  <strong>Lightweight Android TV &amp; Phone OTT App — Live TV · Movies · Web Shows</strong>
</p>

<p align="center">
  <a href="https://github.com/67-aadi-99/CineX/releases"><img alt="Version" src="https://img.shields.io/badge/version-1.0.0-E50914?style=for-the-badge" /></a>
  <img alt="Package" src="https://img.shields.io/badge/package-com.cinex.tv-1F232E?style=for-the-badge" />
  <img alt="Platform" src="https://img.shields.io/badge/Android%20TV%20%26%20Phone-8.0%2B-2D7DD2?style=for-the-badge" />
  <a href="https://instagram.com/67_aadi_99"><img alt="Instagram" src="https://img.shields.io/badge/@67__aadi__99-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
</p>

---

## Overview

**CineX** brings **Live TV channels**, **Movies**, and **Web Shows** into a single fast, cinema-red Android TV & Phone experience. Version **1.0.0 (`com.cinex.tv`)** removes heavy background video decoders from the Home screen for smooth, crash-free navigation on real Android TV hardware, replaces Firestore with a **zero-limit CDN-cached GitHub catalog (`catalog.json`)**, and supports **SHA-256 verified in-app updates** straight from this repository.

- **Author:** Aditya Kumar Yadav
- **Instagram:** [@67_aadi_99](https://instagram.com/67_aadi_99)
- **Repository:** [67-aadi-99/CineX](https://github.com/67-aadi-99/CineX)
- **Package ID:** `com.cinex.tv`

---

## Documentation

| Guide | What's Inside |
| :--- | :--- |
| **[Feature Tour & Screenshots](docs/FEATURES.md)** | Every screen explained with full-resolution Android TV screenshots |
| **[Install & Auto-Updates](docs/INSTALL-AND-UPDATES.md)** | First-time `com.cinex.tv` install, migrating from `com.vistaar.tv`, and GitHub update publishing |
| **[Admin Panel & Catalog Guide](docs/ADMIN-GUIDE.md)** | Managing Movies, Web Shows, TMDB episodes, and GitHub `catalog.json` publishing |

---

## Screenshots

### Home & Personalized Feed
Fast, lightweight Home screen with Live TV hero, ambient glow, and your personalized **Picked for You** row.

![CineX Home Screen](assets/home.png)

### Continue Watching & Portrait Live TV Cards
Unified **Continue watching** row mixing Movies/Shows (`RESUME` badge + progress bar) flush alongside `2:3` portrait **Live TV** cards.

![Continue Watching and Portrait Live TV](assets/continue-watching.png)

### Movies Browser & Category Rows
Dedicated **Movies** tab and mixed category rows (`Now playing`, `Trending in India`, etc.) that reshuffle on every **Refresh**.

| Movies Tab | Home Category Rows |
| :---: | :---: |
| ![Movies Tab](assets/movies-tab.png) | ![Movies Rows](assets/movies-rows.png) |

### Movie Details & Muted Trailer Background
Rich detail screen with IMDb rating, age certification badge, content advisory strip, streams/qualities, trailers, and **muted background trailer playback**.

![Movie Detail Screen](assets/movie-detail.png)

### Unified Search & Channel Dialer
Search across **Live TV, Movies, Web Shows, genres, languages, and cast** — or press **Dial Channel Number** to jump directly to any live channel.

| Unified Search | Channel Dialer |
| :---: | :---: |
| ![Unified Search](assets/search.png) | ![Channel Dialer](assets/channel-dialer.png) |

### 3-Step Taste Onboarding & Phone Remote
Personalize Home with Languages, Live TV Categories, and Movies & Shows tastes — and pair your phone over Wi-Fi as a remote and keyboard.

| Taste Onboarding (Step 3 of 3) | Phone Remote |
| :---: | :---: |
| ![Taste Onboarding](assets/onboarding-taste.png) | ![Phone Remote](assets/phone-remote.png) |

### Settings & About
Built-in GitHub updater (`67-aadi-99/CineX`), version info, device ID, author credit, and Instagram link.

![Settings About](assets/settings-about.png)

---

## Key Features

- **Lightweight Home Screen:** Zero WebView or background ExoPlayer decoders running on Home — instant D-Pad navigation even after signing in to JioTV with 500+ channels.
- **2:3 Portrait Design:** Cohesive rounded poster cards across Home, Continue Watching, Favourites, Search, Movies, and Shows.
- **Picked for You + Smart Shuffle:** 3-step onboarding personalizes Home and randomly mixes Movies & Web Shows on every **Refresh**.
- **Zero-Limit Catalog Hosting:** Reads one CDN-cached `catalog.json` file with persistent 6-hour disk caching — no Firestore `HTTP 429` quota errors.
- **In-App GitHub Updater:** Automatically checks `android/update.json`, `android-phone/update.json`, root `update.json`, and GitHub Releases (`releases/latest`) with SHA-256 verification.
- **Unified Search & Dialer:** Find Live TV, Movies, Shows, or Cast in one keyboard, or dial any live channel number directly.
- **QR Code Phone Remote:** Use your phone as a Wi-Fi remote and text input for long links and searches.

---

## Quick Install (`com.cinex.tv`)

1. Download **`CineX-1.0.0.apk`** from [Releases](https://github.com/67-aadi-99/CineX/releases).
2. Sideload or install on your Android TV / Phone (allow installs from unknown sources once if prompted).
3. If you had the old `com.vistaar.tv` build installed, you can uninstall it after installing **`com.cinex.tv`**.
4. All future releases pushed to **`67-aadi-99/CineX`** will update **`com.cinex.tv`** automatically in-place.

See **[docs/INSTALL-AND-UPDATES.md](docs/INSTALL-AND-UPDATES.md)** for full instructions and SHA-256 details.

---

## Support CineX / Donate

Love **CineX**? Your support helps **Aditya Kumar Yadav** keep the app live, fast, and updated with new features.

| Scan on TV (`Settings → Support`) | Direct UPI QR |
| :---: | :---: |
| ![Support CineX on TV](assets/support-upi.png) | <img src="assets/upi-qr.jpg" alt="Support CineX — UPI QR (cinex@airtel)" width="220" /> |

<p align="center">
  <strong>UPI ID (Phone / GPay / PhonePe / Paytm / BHIM):</strong> <code>cinex@airtel</code>
</p>

---

## Author & Credits

<p align="left">
  <img src="assets/icon.png" alt="CineX Icon" width="48" align="left" style="margin-right:12px" />
  <strong>Created &amp; maintained by Aditya Kumar Yadav</strong><br/>
  Instagram: <a href="https://instagram.com/67_aadi_99">@67_aadi_99</a> &nbsp;·&nbsp; GitHub: <a href="https://github.com/67-aadi-99/CineX">67-aadi-99/CineX</a>
</p>

<br clear="left"/>

> **Disclaimer:** CineX is a media player only. It does not host, store, or provide copyrighted media content. Users are responsible for the sources and subscriptions they access.
