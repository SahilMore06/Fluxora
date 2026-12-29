# Offline File Processing: How Fluxora Keeps Data Local

Understand how Fluxora converts, compresses, scans, and edits files completely offline—even with Wi-Fi and mobile data turned off.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | Any supported file format |
| **Expected Output** | Local output files written solely to your device storage |
| **Optional Dependencies** | None for core offline processing (optional local tools run offline on your own CPU) |

## Step-by-Step Instructions

1. **Desktop (macOS & Windows):** All 266 conversion pairs, 36 tools, Drag Wheel actions, and CLI commands run directly on your CPU. You can disconnect Wi-Fi completely and every local conversion continues working.
2. **Android APK:** All bundled tools and history storage run locally on-device with zero cloud backend.
3. **Web App & iOS PWA (`fluxora.live/app`):** After the initial page load caches the offline Service Worker, browser conversions and local IndexedDB history continue operating offline.
4. **Optional Update Checks:** Desktop update checks are read-only requests to GitHub Releases and can be disabled anytime in **Settings → General**.

## Troubleshooting

- Review full privacy commitments in [PRIVACY.md](../../PRIVACY.md) and architecture boundaries in [ARCHITECTURE.md](../../ARCHITECTURE.md).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
