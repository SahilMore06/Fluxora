# Frequently Asked Questions

Answers to common questions about **Fluxora** across macOS, Windows, Android, iPhone/iPad, and Web.

---

## General & Privacy

### Does Fluxora upload my files to any cloud server?
No. All conversions, PDF edits, video/ZIP size reductions, image optimizations, and EXIF/GPS metadata removals execute locally on your device. See [PRIVACY.md](PRIVACY.md).

### Does Fluxora require an account or subscription?
No. Fluxora works immediately after installation or in your browser at [fluxora.live/app](https://fluxora.live/app) with no login, account, or telemetry.

### Is Fluxora open source?
No. Fluxora is **proprietary software** (`Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved.`) licensed free of charge for personal and internal commercial end-user use. This public repository is the official distribution, documentation, and support hub; source code is maintained privately. See [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md).

### Does Fluxora overwrite my original files?
No. By default, Fluxora leaves original files untouched and creates a new file beside the source with collision-safe numbering (for example, `report (1).pdf`). Overwrite or post-conversion deletion only happens if you explicitly enable those toggles in **Settings → Output**.

---

## Platforms & Downloads

### Which platforms are supported?
- **macOS 13+** (Apple Silicon & Intel) — `Fluxora.dmg` and `Fluxora.app.zip`
- **Windows 10 / 11 (x64)** — `Fluxora-Setup-1.3.2-x64.exe` (per-user, no admin needed) and `Fluxora-Windows-x64.zip` (portable)
- **Android 8.0+** — Direct signed APK (`Fluxora-Android-1.3.2.apk`)
- **iPhone & iPad** — Installable offline Safari Web App via [fluxora.live/app](https://fluxora.live/app) → **Share** → **Add to Home Screen**
- **Desktop Browsers** — Offline-capable Web App at [fluxora.live/app](https://fluxora.live/app)

### Is there a native iOS App Store app?
Not currently. On iPhone and iPad, use the official Web App at [fluxora.live/app](https://fluxora.live/app) and add it to your Home Screen from Safari for full-screen offline access. See [iPhone, iPad & Web Guide](docs/installation/ios-and-web.md).

### How do I verify my download is authentic and uncorrupted?
Every release ships with `SHA256SUMS.txt`. Follow the copy-paste commands in the [Download & Verification Center](docs/downloads/README.md). Fluxora's built-in updater also checks both SHA-256 digests and installer structure automatically before opening any downloaded update.

---

## Features & Optional Local Engines

### Why does Settings → Engines list tools like FFmpeg, ImageMagick, Pandoc, or LibreOffice?
Fluxora handles core image, PDF, archive, and subtitle tasks out of the box. For extended audio/video transcoding and Office document rendering (`DOCX`, `PPTX`, `XLSX`, `MKV`, `FLAC`, `OCR`), Fluxora integrates cleanly with standard local open-source tools already installed on your machine—so the base installer stays compact (~55–59 MB) and keeps processing 100% offline.

- **macOS:** `brew install ffmpeg imagemagick pandoc poppler ghostscript sevenzip && brew install --cask libreoffice`
- **Windows:** `choco install -y ffmpeg imagemagick pandoc poppler ghostscript 7zip libreoffice-fresh` (or Winget commands shown in **Settings → Engines**)

### How does the Drag Wheel work without needing Accessibility or keyboard hooks?
- On **macOS**, drag any file in Finder and tap `Shift` (Convert), `Command` (Quick Tools), or `Control` (OS Actions).
- On **Windows**, drag any file in File Explorer and tap `Alt` (Convert), `Ctrl` (Quick Tools), or `Shift` (OS Actions).
Fluxora never installs global keyboard hooks on Windows and never logs keystrokes. Full details: [Drag Wheel Handbook](docs/drag-wheel/README.md).

### Can I disable automatic update checks?
Yes. Open **Settings → General** and toggle **Check for updates automatically** off. Even when enabled, update checks only make read-only HTTPS requests to official GitHub Releases—your files never leave your device.

### Can I automate Fluxora from the terminal?
Yes. Both macOS and Windows ship with the local CLI (`fluxora` / `fluxora-cli.exe`). See [CLI Documentation](docs/cli/README.md).
