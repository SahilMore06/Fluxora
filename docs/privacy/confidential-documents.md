# Managing Confidential Documents Safely Offline

Best-practice checklist for processing legal contracts, tax filings, HR forms, medical records, and ID scans locally with Fluxora.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), Android APK, Web App & iOS PWA |
| **Required Input** | Confidential `.pdf`, `.docx`, `.xlsx`, or scanned image files |
| **Expected Output** | Protected, redacted, merged, or converted documents that never leave your device |
| **Optional Dependencies** | Built-in (optional local `soffice` for offline Word/Excel to PDF) |

## Step-by-Step Instructions

1. **Convert & Merge Locally:** Use Fluxora's offline [Merge PDF](../pdf-tools/merge-pdf.md), [Split PDF](../pdf-tools/split-pdf.md), and [Document Conversion](../document-tools/document-conversion.md) instead of web upload converters.
2. **Redact Sensitive Fields:** Open **Tools → Redact PDF** to black out account numbers, addresses, or personal identifiers permanently.
3. **Password-Protect Before Sharing:** Open **Tools → Protect PDF** to encrypt the final PDF before sending over email or chat.
4. **Scrub Document & Image Metadata:** Run **METADATA** via Quick Tools so author names, device metadata, and GPS tags do not leak.
5. **Disable Update Checks on Air-Gapped Machines (Optional):** Turn off automatic update checks in **Settings → General**.

## Troubleshooting

- **Need to report a bug with a confidential file?** Never attach the private document to GitHub—reproduce the behavior with a blank or synthetic test file instead.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
