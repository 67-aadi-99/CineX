# Admin Panel & GitHub Catalog Guide

[← Back to README](../README.md)

The **CineX OTT Admin Panel** manages Movies, Web Shows, Home rows, trailers, cast, ratings, and stream links directly in your browser — **no Firebase required** and **no Firestore `HTTP 429` limits**.

---

## 1. Zero-Limit GitHub Catalog Hosting

Instead of querying hundreds of database documents per TV open, Admin publishes one static JSON file (`catalog.json`) to your public catalog repository:

- **Primary TV CDN URL:** `https://cdn.jsdelivr.net/gh/<owner>/<repo>@main/catalog.json`
- **Instant Refresh URL:** `https://raw.githubusercontent.com/<owner>/<repo>/main/catalog.json`
- **Disk Cache:** CineX caches `catalog.json` locally for **6 hours** (and tapping **Refresh** fetches fresh updates immediately and reshuffles rows).

### Security Note
- `catalog.json` contains **only** `{ version, updated_at, rows, titles }`.
- Your GitHub Personal Access Token stays **strictly in your browser's `localStorage`** — it is never written into `catalog.json` or into the APK.

---

## 2. Publishing Updates from Admin

1. Open `admin/index.html` in your browser.
2. Open **Settings → 1. GitHub Catalog Hosting**.
3. Enter your **GitHub Repo**, **Branch** (`main`), **File Path** (`catalog.json`), and a fine-grained **GitHub Token** with **Contents: Read & write** permission.
4. Click **`⬆ Publish to GitHub`** from the toolbar whenever you add, edit, or delete titles.
   - *(No token? Click **`Download catalog.json`** in Settings and drag-and-drop it into your GitHub repo.)*

---

## 3. Pushing CineX App Docs & Screenshots to `67-aadi-99/CineX`

1. In **Admin → Settings → 1. GitHub Catalog Hosting**, make sure your GitHub Token has **Contents: Read & write** access to `67-aadi-99/CineX`.
2. Click **`⬆ Push CineX Docs & Images`** and select the **`cinex-github`** folder.
3. Admin uploads `README.md`, `update.json`, `android/update.json`, `android-phone/update.json`, `docs/*.md`, and all `assets/*.png` images directly to `https://github.com/67-aadi-99/CineX` (automatically skipping large `.apk` files, which should be attached under **GitHub Releases**).

---

## 4. Importing Titles & TMDB Episode Names

- Use **Movies Only**, **Web Shows Only**, or **Movies + Web Shows** inside the importer to strictly separate movies and web series.
- For Web Shows, click **`↓ Fetch Missing Show Episodes (TMDB)`** (in the Importer or **Bulk Actions**) to automatically resolve each show's **TMDB ID from its IMDb ID** and populate all seasons, real episode names, overviews, runtimes, and thumbnails.
- Check everything live with **`👁 Preview App`** (`admin/preview.html`) before publishing.
