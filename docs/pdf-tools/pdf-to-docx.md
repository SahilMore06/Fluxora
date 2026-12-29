# Convert PDF to DOCX (Word) Offline

Turn `.pdf` documents into editable Microsoft Word `.docx` files directly on your Mac or Windows PC—keeping sensitive drafts completely offline.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | A `.pdf` document |
| **Expected Output** | Editable `.docx` file saved beside the original PDF |
| **Optional Dependencies** | Built-in (no internet or cloud conversion service required) |

## Step-by-Step Instructions

1. Drop your `.pdf` into Fluxora's **Convert** queue, or open **Tools → PDF to Word**.
2. Select **DOCX** as the output format (or drag in Finder/Explorer, tap `Shift`/`Alt`, and drop on **DOCX**).
3. Click **Convert** and open the resulting `.docx` in Word, LibreOffice, or Pages.

## CLI Command

```bash
fluxora contract.pdf --to docx --out-dir ./editable
```

## Troubleshooting

- **PDF is a camera scan with no selectable text:** Run **Tools → OCR PDF** first so text can be recognized.
- **Complex multi-column magazine layouts:** Text and structure export cleanly, though specialized desktop-publishing layouts may need light reflow in Word.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
