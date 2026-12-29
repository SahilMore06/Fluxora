# Convert WebP to JPG Offline

Convert downloaded `.webp` web images into standard `.jpg` files compatible with older office apps, printers, and upload portals.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | One or more `.webp` images |
| **Expected Output** | Standard `.jpg` images (transparent regions flatten cleanly to a solid background) |
| **Optional Dependencies** | Built-in |

## Step-by-Step Instructions

1. Drag your `.webp` images into Fluxora's **Convert** view (or drag in Finder/Explorer and tap `Shift` / `Alt`).
2. Select **JPG** and set **Quality** (default `85%`).
3. Click **Convert**.
4. On mobile or browser, open [fluxora.live/app](https://fluxora.live/app), pick the `.webp` file, choose **JPG**, and save.

## CLI Command

```bash
fluxora product.webp --to jpg --quality 88
```

## Troubleshooting

- **Need to preserve transparency?** Convert `.webp` to `.png` instead (`fluxora image.webp --to png`).
- **Animated WebP:** Static frame export saves the primary frame; use Video tools for animated exports.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
