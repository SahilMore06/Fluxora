# Reduce ZIP File Size Offline (200 MB+ Archives)

Shrink oversized `.zip` archives using **Smart Shrink** (strips `__MACOSX`, `.DS_Store`, `Thumbs.db`, optimizes embedded images/PDFs while keeping originals if not smaller, and repacks at DEFLATE Level 9 / 7-Zip ultra deflate) or **Lossless Level 9** mode.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | Any `.zip` archive (tested on large 200 MB+ bundles) |
| **Expected Output** | Smaller `.zip` (`_reduced.zip`) with verified archive integrity and zero missing user files |
| **Optional Dependencies** | Built-in (`7zz` optional on desktop for ultra DEFLATE compression) |

## Step-by-Step Instructions

### Desktop Tools Tab
1. Open **Tools → Reduce ZIP**.
2. Choose your `.zip` archive.
3. Pick **Smart Shrink** (maximum savings on media-heavy archives) or **Lossless Level 9** (byte-exact file contents, maximum DEFLATE packing).
4. Run and review the exact size reduction.

### Android & Web App
1. Open **Tools → Reduce ZIP** in the Android app or [fluxora.live/app](https://fluxora.live/app), pick your `.zip`, and save locally.

## Troubleshooting

- **Archive already contains only MP4/JPG files at minimum quality:** Choose **Smart Shrink** to optimize embedded images/PDFs; **Lossless Level 9** cannot shrink already-compressed media streams dramatically.
- **Original ZIP untouched:** Fluxora always writes a separate `_reduced.zip` file.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
