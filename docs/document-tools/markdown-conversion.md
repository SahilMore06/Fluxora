# Convert Markdown Offline (MD to PDF, DOCX, HTML, EPUB)

Turn technical `.md` documentation, notes, and READMEs into polished `.pdf`, `.docx`, `.html`, `.rtf`, or `.epub` files locally.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.md` (Markdown) files |
| **Expected Output** | `.pdf`, `.docx`, `.html`, `.epub`, `.rtf`, or `.txt` |
| **Optional Dependencies** | Built-in for HTML/TXT; local `pandoc` recommended for rich DOCX/EPUB/PDF styling |

## Step-by-Step Instructions

1. Drop one or more `.md` files into **Convert** (or drag in Finder/Explorer and tap `Shift` / `Alt`).
2. Pick **PDF**, **DOCX**, **HTML**, or **EPUB**.
3. Click **Convert**.

## CLI Command

```bash
fluxora release_notes.md --to pdf
fluxora spec.md --to docx
```

## Troubleshooting

- **Install Pandoc for full Markdown tables & footnotes:** `brew install pandoc` (macOS) or `winget install JohnMacFarlane.Pandoc` (Windows).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
