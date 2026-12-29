# Compress Images Offline (Batch Shrink)

Reduce photo and graphic file sizes for web pages, email attachments, and forms—100% locally with real-time visual quality comparison.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | `.jpg`, `.jpeg`, `.png`, `.webp`, `.heic`, or `.tiff` images |
| **Expected Output** | Compressed image files saved with `_compressed` suffix (originals untouched) |
| **Optional Dependencies** | Built-in (`magick` optional for extended formats) |

## Step-by-Step Instructions

### Method 1: Desktop Tools Tab
1. Open **Tools → Compress Images**.
2. Add one or more photos and pick your compression strength.
3. Run and inspect the size savings directly.

### Method 2: Drag Wheel Quick Tools
1. Drag an image in Finder or Explorer and tap `Command` (macOS) or `Ctrl` (Windows).
2. Drop onto **COMPRESS**.

### Method 3: Convert Tab with Live Split Preview
1. Drop images into **Convert**, select **JPG** or **WebP**, drag the **Quality** slider while inspecting **Compare** (2.5× loupe), and click **Convert**.

## CLI Command

```bash
fluxora banner.jpg --to jpg --quality 72 --out-dir ./compressed
```

## Troubleshooting

- **PNG barely shrank:** Re-encoding lossless PNG stays large; convert photographic PNGs to **WebP** or **JPG** for dramatic size drops.
- **Target file size under 500 KB:** Lower quality in steps (`75` → `65`) or combine with [Image Resizing](image-resizing.md).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
