# Remove Image Metadata (EXIF, Camera & GPS)

Strip embedded EXIF headers, camera serial numbers, timestamps, and GPS coordinates from photos locally before sharing them online.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | `.jpg`, `.jpeg`, `.png`, `.webp`, `.heic`, `.tiff`, or media/PDF files |
| **Expected Output** | Clean copy (`_clean` suffix) with metadata stripped while preserving visual quality |
| **Optional Dependencies** | Built-in for images & PDFs (`ffmpeg` optional for video/audio metadata) |

## Step-by-Step Instructions

### Drag Wheel Quick Tools (One Gesture)
1. Drag your photo in Finder or Windows Explorer.
2. Tap `Command` (macOS) or `Ctrl` (Windows) and drop onto **METADATA**.
3. Fluxora writes a clean metadata-free copy beside the original.

### Mobile & Web App
1. Open [fluxora.live/app](https://fluxora.live/app) or the Android app.
2. Open **Tools → Strip Metadata**, pick your photo(s), and save the cleaned output.

## Troubleshooting

- **How to verify metadata is gone:** On macOS, select the `_clean` file and press `Cmd+I` (Get Info) → More Info—GPS latitude/longitude and camera fields will be absent. On Windows, check **Properties → Details**.
- See dedicated privacy guides: [Remove EXIF Metadata](../privacy/remove-exif-metadata.md) and [Remove GPS Information](../privacy/remove-gps-information.md).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
