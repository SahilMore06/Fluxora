# Convert Presentations Offline (PPT & PPTX to PDF, PNG, JPG)

Export PowerPoint decks (`.ppt`, `.pptx`) into shareable `.pdf` handouts or high-resolution `.png` / `.jpg` slide images locally.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.ppt` or `.pptx` presentation files |
| **Expected Output** | `.pdf`, `.png`, or `.jpg` slides |
| **Optional Dependencies** | Local `soffice` (LibreOffice) and `pdftoppm` (for slide-to-image rendering) |

## Step-by-Step Instructions

1. Drop `.ppt` or `.pptx` files into **Convert** (or open **Tools → PowerPoint to PDF**).
2. Choose **PDF**, **PNG**, or **JPG** (adjust **DPI** for slide images).
3. Click **Convert**.

## CLI Command

```bash
fluxora pitch_deck.pptx --to pdf
fluxora pitch_deck.pptx --to png --dpi 300 --out-dir ./slides
```

## Troubleshooting

- **Missing fonts in exported slides:** Install custom deck fonts on your Mac or Windows PC so LibreOffice matches slide typography accurately.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
