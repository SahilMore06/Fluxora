# Convert PNG to WebP Offline

Shrink heavy `.png` UI screenshots, product assets, and graphics into modern `.webp` files—often 50–80% smaller while preserving alpha transparency.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | One or more `.png` images (opaque or transparent) |
| **Expected Output** | Optimized `.webp` images with transparency preserved |
| **Optional Dependencies** | Built-in (no extra dependencies required) |

## Step-by-Step Instructions

### Desktop Workspace
1. Drop `.png` files into Fluxora's **Convert** tab.
2. Choose **WebP** as the output format.
3. Drag the **Quality** slider (typically `80–86%`) and check the live **Estimated size** readout in the Inspector.
4. Click **Convert**.

### Drag Wheel
1. Drag one or more PNGs in Finder or Explorer.
2. Tap `Shift` (macOS) or `Alt` (Windows) and drop on **WEBP**.

### Web App & Android
1. Open [fluxora.live/app](https://fluxora.live/app) or the Android app, tap **Photos** or **Files**, pick **WebP**, and export.

## CLI Command

```bash
fluxora hero.png --to webp --quality 84 --out-dir ./public/assets
```

## Troubleshooting

- **UI text looks soft at low quality:** Increase `--quality` to `88–95` for crisp interface screenshots.
- **Legacy email client rejects WebP:** Convert to [JPG](webp-to-jpg.md) or keep a PNG fallback.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
