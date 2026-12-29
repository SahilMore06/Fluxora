# Convert HEIC to JPG Offline

Turn Apple iPhone and iPad `.heic` photos into universally compatible `.jpg` images locally—without uploading personal photos to a website.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | One or more `.heic` photos (single file or folder batch) |
| **Expected Output** | Standard `.jpg` images saved beside originals (source files stay untouched) |
| **Optional Dependencies** | Built-in (no extra tools required; `magick` optional for extended color profiles) |

## Step-by-Step Instructions

### Desktop Workspace (macOS & Windows)
1. Open **Fluxora** and drop your `.heic` photos (or an entire photo folder) into **Convert**.
2. Set the target format to **JPG** (or use **Set all to → JPG** for batches).
3. Adjust the **Quality** slider (85–92% preserves crisp detail while cutting size) and click **Compare** for a live split preview.
4. Click **Convert**.

### Drag Wheel (Finder / Windows Explorer)
1. Drag your `.heic` file(s) in Finder or Explorer.
2. Tap `Shift` (macOS) or `Alt` (Windows) and drop onto **JPG**.

### Mobile & Web App
1. Open **Fluxora** on Android or visit [fluxora.live/app](https://fluxora.live/app).
2. Tap **Photos**, select your images, choose **JPG**, and save locally.

## CLI Command

```bash
fluxora IMG_2048.heic --to jpg --quality 90
# Batch folder
for f in ./photos/*.heic; do fluxora "$f" --to jpg --quality 88 --out-dir ./jpg; done
```

## Troubleshooting

- **Colors look slightly shifted on HDR iPhone shots:** Raise Quality to `92` and confirm your viewer supports sRGB/Display P3.
- **Need to strip GPS location too?** Run [Metadata Removal](metadata-removal.md) after or alongside conversion.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
