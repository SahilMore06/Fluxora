# Convert iPhone HEIC Photos to PDF Offline

Turn single or multi-page iPhone `.heic` photos (receipts, lecture notes, contracts, or scans) into one clean `.pdf` locally with zero cloud uploads.

## Supported Platforms
- **macOS 13+** · **Windows 10/11** · **Android APK** · **iPhone & iPad Offline PWA** (`fluxora.live/app`)

## Step-by-Step Instructions

### Desktop Batch Workflow
1. Drag your `.heic` photos into **Fluxora -> Tools -> JPG/Images to PDF** (or Convert -> `PDF`).
2. Reorder pages in the queue if combining multiple photos into one PDF.
3. Click **Convert** to generate a single print-ready PDF locally beside the source folder.

### Instant Drag Wheel (Single Photo)
1. Drag any `.heic` file in Finder (tap **Shift**) or Windows Explorer (tap **Alt**).
2. Drop onto **PDF** to export immediately.

### CLI Batch Command
```bash
fluxora convert ./iphone-notes/*.heic --to pdf --output ./notes_bundle.pdf
```

## Privacy Tip
Pair with **Compress PDF** or **Remove Metadata** before emailing contracts or identity documents so GPS coordinates and camera EXIF fields are stripped completely.

> **Download Fluxora:** [GitHub Releases](https://github.com/SahilMore06/Fluxora#download) · [Open Web App](https://fluxora.live/app)
