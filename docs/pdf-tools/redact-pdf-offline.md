# Permanently Redact Sensitive PDFs Offline

Remove account numbers, addresses, signatures, or confidential clauses from PDFs **100% locally**—never upload confidential contracts, tax forms, or medical records to online PDF editors.

## Why Permanent Redaction Matters
Simply drawing a black rectangle on top of a PDF leaves the underlying text copyable in the file stream. Fluxora's **Redact PDF** tool permanently burns redacted regions and matched keywords out of the output PDF stream locally.

## Verified Performance (v1.3.2)
- Tested on a 6-page document locally on Apple Silicon: **0.06 s** elapsed, zero network requests.

## Step-by-Step Instructions
1. Open **Fluxora -> Tools -> Redact PDF**.
2. Load your `.pdf` document.
3. Enter sensitive keywords to scrub automatically and/or specify target page region boxes.
4. Click **Apply Redaction** to write a new redacted PDF (`*_redacted.pdf`) without modifying your original file.
5. Verify by opening the output PDF and attempting to search or highlight the removed text.

> **Download Fluxora:** [GitHub Releases](https://github.com/SahilMore06/Fluxora#download) · [Privacy Policy](../../PRIVACY.md)
