# Convert PDF to Images, Slides, Sheets, EPUB, or Markdown

Export `.pdf` files into 8 verified output formats locally: `DOCX`, `JPG`, `PNG`, `PPTX`, `XLSX`, `EPUB`, `MD`, and `TXT` (plus archival `PDF/A`).

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI (plus core PDF exports on Mobile/Web) |
| **Required Input** | Any readable `.pdf` document |
| **Expected Output** | `.docx`, `.epub`, `.jpg`, `.md`, `.png`, `.pptx`, `.txt`, `.xlsx`, or `PDF/A` |
| **Optional Dependencies** | Built-in for DOCX/PPTX/XLSX/MD/TXT; `pdftoppm` (Poppler) recommended for high-DPI JPG/PNG; `gs` for PDF/A |

## Step-by-Step Instructions

1. Drop a `.pdf` into **Convert** (or open **Tools → From PDF**).
2. Pick your target format (`JPG`, `PNG`, `DOCX`, `PPTX`, `XLSX`, `MD`, `TXT`, or `EPUB`).
3. For image exports (`JPG`/`PNG`), tune **DPI** (default `300 DPI` for print-sharp pages).
4. Click **Convert**.

## CLI Command

```bash
fluxora slides.pdf --to png --dpi 300 --out-dir ./png_pages
fluxora paper.pdf --to md
```

## Troubleshooting

- **Scanned PDF produces blank text when exporting to Markdown/TXT?** Run **Tools → OCR PDF** first to add a searchable text layer.
- **Need Word output?** See the dedicated [PDF to DOCX Guide](pdf-to-docx.md).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
