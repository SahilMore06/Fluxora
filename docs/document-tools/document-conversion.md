# Convert Office & Text Documents Offline

Convert across 31 verified document pairs—`DOCX`, `RTF`, `EPUB`, `HTML`, `Markdown`, `TXT`, and `PDF`—without uploading contracts or manuscripts online.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.docx`, `.epub`, `.html`, `.md`, `.rtf`, or `.txt` |
| **Expected Output** | `.docx`, `.epub`, `.html`, `.md`, `.pdf`, `.rtf`, or `.txt` |
| **Optional Dependencies** | `pandoc` and/or `soffice` (LibreOffice) for extended Office/EPUB/RTF rendering |

## Step-by-Step Instructions

1. Drop document files into **Convert** (or open **Tools → Word to PDF / HTML to PDF**).
2. Choose your target format (`PDF`, `DOCX`, `EPUB`, `HTML`, `MD`, `RTF`, or `TXT`).
3. Click **Convert**.

## CLI Command

```bash
fluxora proposal.docx --to pdf
fluxora book.epub --to docx
```

## Troubleshooting

- **Word-to-PDF reports missing LibreOffice (`soffice`):** Install LibreOffice locally (`brew install --cask libreoffice` on macOS or `winget install TheDocumentFoundation.LibreOffice` on Windows) and verify in **Settings → Engines**.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
