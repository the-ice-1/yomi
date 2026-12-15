<p align="center">
  <img src="https://the-ice-1.github.io/yomi/icons/icon-192.png" width="96" alt="Yomi icon">
</p>

<h1 align="center">Yomi</h1>

<p align="center">
  An offline manga & PDF reader for iPhone, Android and desktop.<br>
  No App Store. No account. Your books stay on your device.
</p>

<p align="center">
  <a href="https://the-ice-1.github.io/yomi/"><b>Open Yomi →</b></a>
</p>

---

## Features

**Reading**
- Right-to-left or left-to-right page turning
- Tap zones, swipe with finger-follow, double-tap and pinch zoom
- Swipe a book away (up, down or at an angle) to close it; swipe a menu down to close it
- **Single** or **Double page**, in page-by-page or **Scroll** mode
- **Whole page** or **Fill screen** zoom (Fill screen reads through the page with taps, in manga order)
- Light, Dark, Black and Sepia themes
- Bookmarks and automatic reading progress
- Fast page loading with pre-rendering of nearby pages

**Library**
- Import PDFs or ZIPs (a ZIP of PDFs becomes one series with volumes)
- Series grouping with volumes in one place
- Large files (multi-GB) supported, with optional split into sections
- Search and sort (Recent, Title, Added, Size)

**Store**
- Built-in Store tab for downloading books into the app
- Resumable downloads
- Volumes of a series land in the same folder, in any order

**App**
- Works fully offline after the first visit
- Installs like a real app (Home Screen / app drawer / desktop)
- **Auto update** (on/off in Settings) plus a **Check for updates** button
- Copy and paste reading progress between devices

---

## Install

| Device | How |
|---|---|
| **iPhone / iPad** | Open the link in **Safari** → Share → **Add to Home Screen** |
| **Android** | Open the link in **Chrome** → tap **Install** (or menu → Add to Home screen) |
| **Desktop** | Open the link in Chrome or Edge → click the install icon in the address bar |

After installing, open Yomi once while online. After that it works with no internet.

---

## Updating

Automatic by default (Settings → Auto update). Or tap Settings → **Check for updates**.
Your books and progress are kept.

---

## How it works

- Plain HTML, CSS and JavaScript. No framework, no build step.
- PDF rendering with a patched [pdf.js](https://mozilla.github.io/pdf.js/) that reads big files in pieces.
- Books are stored on the device (OPFS, with IndexedDB as a fallback).
- A service worker caches the app so it runs offline.
- Hosted on GitHub Pages. Every push to `main` unpacks `site.zip` and deploys it via GitHub Actions.

---

## Privacy

- No accounts, no tracking, no analytics.
- Imported books never leave your device.

---

## Version

Current: **0.3.10**
