# Verified Local Benchmarks (Fluxora v1.3.2)

All measurements below were run **100% locally** on Apple Silicon with Fluxora `v1.3.2` — zero network requests, zero cloud uploads, and verified output files on disk.

| Workflow | Real Input | Verified Output | Size Reduction | Elapsed Time |
| :--- | :--- | :--- | ---: | ---: |
| **Batch Image Conversion** (`PNG -> WebP`, Q84) | 15 studio PNGs (`1920x1280`, **36.6 MB**) | 15 crisp WebP images (**3.2 MB**) | **-91.2%** | **2.12 s** |
| **ZIP Smart Shrink** (`mode="smart"`, Level 9) | 12 studio PNGs + logs + `__MACOSX`/`.DS_Store` (**29.3 MB**) | Optimized archive (**10.3 MB**) | **-65.0%** | **15.02 s** |
| **PDF Compress** (Ghostscript `/ebook`, 150 DPI) | 6-page `300 DPI` lossless photo PDF (`2400x1600`, **34.7 MB**) | Compressed 6-page PDF (**298 KB**) | **-99.2%** | **0.44 s** |
| **Offline PDF Redaction** (Vector Region Burn) | Compressed 6-page PDF (**298 KB**) | Permanently redacted PDF (**297 KB**) | Permanent burn | **0.06 s** |

## Methodology

- **Zero uploads:** Every conversion, archive shrink, and PDF operation ran completely offline on local files.
- **Real photographic assets:** Full-resolution studio photography (`1920x1280` and `2400x1600 @ 300 DPI`) was used instead of synthetic blank images so compression ratios reflect real workflows.
- **Reproducibility:** Install Fluxora [`v1.3.2`](https://github.com/SahilMore06/Fluxora/releases/latest) on macOS or Windows and run the same operations via the desktop Tools tab, Drag Wheel, or CLI.
