# Convert AVIF to JPG Offline

Convert modern `.avif` images into universally compatible `.jpg` files completely offline on macOS, Windows, Android, or the Fluxora Web App—without uploading photos to third-party servers.

## Supported Platforms

- **macOS 13+** (Desktop Studio, Finder Drag Wheel, CLI)
- **Windows 10/11 (x64)** (Desktop Studio, Explorer Drag Wheel, CLI)
- **Android APK** & **Web / iOS PWA** (`fluxora.live/app`)

## Step-by-Step Instructions

### Desktop App & Drag Wheel
1. **Drag Wheel (Fastest):** Start dragging one or more `.avif` files in Finder or Windows Explorer, tap **Shift** (macOS) or **Alt** (Windows), and drop onto **JPG**.
2. **Batch Studio:** Open Fluxora, drop an entire folder of `.avif` images into the Convert queue, select **JPG** (quality `85` recommended), and click **Convert All**.

### Command Line (CLI)
```bash
fluxora convert photo.avif --to jpg --quality 85
fluxora convert ./avif-folder/ --to jpg --quality 88
```

## Optional Dependencies
- Desktop image decoding works out of the box on macOS and Windows; installing **ImageMagick** (`brew install imagemagick` / `winget install ImageMagick.ImageMagick`) adds extended 10-bit/HDR AVIF color-profile fidelity.

## Troubleshooting
- **Transparent areas turning black:** Fluxora automatically composites transparent AVIF alpha channels onto a clean white matte when exporting to JPEG.

> **Download Fluxora:** [GitHub Releases](https://github.com/SahilMore06/Fluxora#download) · [Open Web App](https://fluxora.live/app)
