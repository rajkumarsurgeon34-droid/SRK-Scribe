# SRK Scribe

Android app that turns **handwritten notes** into **typed PDF or Word (.docx)** documents.
Part of the SRK app family by ShazVerse Technologies.

## What it does
- **Input:** handwritten notes as **PDF**, **Word (.docx)** or **photos** — or take a photo with the camera.
  Every PDF page and every handwritten image inside a Word file becomes a page to read.
- **Reads handwriting with Google Gemini** (free API key from https://aistudio.google.com/apikey).
  Keeps abbreviations, doses and units exactly as written; marks unreadable words with `[?]`.
- **Edit and preview** the typed text (headings, bullets, numbered points, bold).
- **Output:** large, dark, printable **PDF** or **Word (.docx)** — Normal 12 pt, Large 14 pt (default) or Extra large 16 pt.
  Saved to `Documents/SRK Scribe/` on the phone, with a Share button to open or send the file.

## Install
1. Open the **Releases** page of this repo on your phone.
2. Download **SRK-Scribe.apk** from the latest release and open it.
3. Allow "Install unknown apps" for Chrome/Files if Android asks.
4. Open SRK Scribe → **Settings** → paste your Gemini API key → **Save and test**.

## Build
Every push to `main` builds the APK with GitHub Actions (`.github/workflows/build-apk.yml`) and publishes it as a release.
Local build: `npm ci && npx cap sync android && cd android && ./gradlew assembleRelease` (needs JDK 17 and the Android SDK).

## Project layout
- `www/` — the app (single `index.html` plus bundled libraries in `www/lib`: jsPDF, docx, JSZip, PDF.js)
- `android/` — Capacitor Android project (app id `com.srk.scribe`)

Note: the signing key (`android/app/srk-scribe.keystore`) is kept in the repo so every build installs over the previous one.
