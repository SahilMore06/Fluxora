# Convert JPG to PNG Offline

Convert `.jpg` / `.jpeg` images to lossless `.png` locally for design edits, print preparation, or workflows that require lossless pixel storage.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | One or more `.jpg` or `.jpeg` images |
| **Expected Output** | Lossless `.png` images saved beside originals |
| **Optional Dependencies** | Built-in |

## Step-by-Step Instructions

1. Drop your `.jpg` files into **Convert** (or summon the Drag Wheel with `Shift` on macOS / `Alt` on Windows).
2. Choose **PNG** as the output format.
3. Click **Convert** (or drop directly onto the **PNG** petal).
4. On Android or [fluxora.live/app](https://fluxora.live/app), tap **Photos**, select your JPG, pick **PNG**, and save.

## CLI Command

```bash
fluxora logo_scan.jpg --to png
```

## Troubleshooting

- **PNG file is larger than the original JPG:** Expected behavior because PNG uses lossless compression while JPG is lossy.
- **Need smaller file size instead?** Try [PNG to WebP](png-to-webp.md) or [Image Compression](image-compression.md).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
