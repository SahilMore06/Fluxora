# Compress PDF Files Offline

Shrink heavy PDF reports, slide decks, and scanned documents locally so they fit email or portal upload limits—without uploading private files.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | One or more `.pdf` files |
| **Expected Output** | Smaller `.pdf` (`_compressed.pdf`) with clean text and graphics |
| **Optional Dependencies** | Built-in (optional local Ghostscript `gs` enables stronger PDF image downsampling on desktop) |

## Step-by-Step Instructions

### Desktop Tools Tab
1. Open **Tools → Compress PDF**.
2. Choose your PDF and select a compression profile.
3. Run locally and inspect before/after file size.

### Drag Wheel Quick Tools
1. Drag a `.pdf` in Finder or Explorer, tap `Command` (macOS) or `Ctrl` (Windows), and drop onto **COMPRESS**.

### Android & Web App
1. Open **Fluxora** on Android or [fluxora.live/app](https://fluxora.live/app), tap **Tools → Compress PDF**, pick your file, and save.

## Troubleshooting

- **PDF already tiny or text-only:** Text-only vector PDFs have limited compressible overhead compared to image-heavy scans.
- **Want stronger scan reduction on desktop?** Install Ghostscript (`brew install ghostscript` / `choco install ghostscript`).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
