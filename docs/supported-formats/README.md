# Supported File Formats — Complete 266-Pair Reference

Fluxora verifies **266 offline conversion pairs** across **47 input extensions**, **39 output formats**, and **9 categories** (verified for Fluxora `v1.3.2`).

You can also search this matrix interactively at **[https://fluxora.live/formats](https://fluxora.live/formats)**.

![Fluxora 266 verified offline conversion pairs across 9 categories](../assets/format_categories.svg)

---

## Category Overview

| Category | Verified Pairs | Input Formats | Output Formats | Optional Local Tools |
| :--- | :---: | :--- | :--- | :--- |
| [**Images**](#images) | 72 | `avif`, `bmp`, `heic`, `jpeg`, `jpg`, `png`, `svg`, `tif`, `tiff`, `webp` | `avif`, `bmp`, `heic`, `jpg`, `pdf`, `png`, `tiff`, `webp` | `magick` |
| [**Audio**](#audio) | 63 | `aif`, `aiff`, `flac`, `m4a`, `mp3`, `ogg`, `opus`, `wav`, `wma` | `aiff`, `flac`, `m4a`, `mp3`, `ogg`, `opus`, `wav`, `wma` | `ffmpeg` |
| [**Video**](#video) | 49 | `avi`, `gif`, `mkv`, `mov`, `mp4`, `webm`, `wmv` | `avi`, `gif`, `mkv`, `mov`, `mp3`, `mp4`, `webm`, `wmv` | `ffmpeg` |
| [**Documents**](#documents) | 31 | `docx`, `epub`, `html`, `md`, `rtf`, `txt` | `docx`, `epub`, `html`, `md`, `pdf`, `rtf`, `txt` | `pandoc`, `soffice` |
| [**Spreadsheets**](#spreadsheets) | 21 | `csv`, `ods`, `tsv`, `xls`, `xlsx` | `csv`, `ods`, `pdf`, `tsv`, `xlsx` | `soffice` |
| [**Archives**](#archives) | 12 | `gz`, `rar`, `tar`, `tgz`, `zip` | `gz`, `tar`, `zip` | `7zz` |
| [**PDF**](#pdf) | 8 | `pdf` | `docx`, `epub`, `jpg`, `md`, `png`, `pptx`, `txt`, `xlsx` | `pandoc`, `pdftoppm`, `pdftotext` |
| [**Slides**](#slides) | 6 | `ppt`, `pptx` | `jpg`, `pdf`, `png` | `pdftoppm`, `soffice` |
| [**Subtitles**](#subtitles) | 4 | `srt`, `vtt` | `srt`, `txt`, `vtt` | Built-in |

---

## Images

**72 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.avif` | `BMP`, `HEIC`, `JPG`, `PDF`, `PNG`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.bmp` | `AVIF`, `HEIC`, `JPG`, `PDF`, `PNG`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.heic` | `AVIF`, `BMP`, `JPG`, `PDF`, `PNG`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.jpeg` | `AVIF`, `BMP`, `HEIC`, `PDF`, `PNG`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.jpg` | `AVIF`, `BMP`, `HEIC`, `PDF`, `PNG`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.png` | `AVIF`, `BMP`, `HEIC`, `JPG`, `PDF`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.svg` | `AVIF`, `BMP`, `HEIC`, `JPG`, `PDF`, `PNG`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.tif` | `AVIF`, `BMP`, `HEIC`, `JPG`, `PDF`, `PNG`, `TIFF`, `WEBP` | `magick` | `dpi`, `quality` |
| `.tiff` | `AVIF`, `BMP`, `HEIC`, `JPG`, `PDF`, `PNG`, `WEBP` | `magick` | `dpi`, `quality` |
| `.webp` | `AVIF`, `BMP`, `HEIC`, `JPG`, `PDF`, `PNG`, `TIFF` | `magick` | `dpi`, `quality` |

## Audio

**63 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.aif` | `FLAC`, `M4A`, `MP3`, `OGG`, `OPUS`, `WAV`, `WMA` | `ffmpeg` | `bitrate` |
| `.aiff` | `FLAC`, `M4A`, `MP3`, `OGG`, `OPUS`, `WAV`, `WMA` | `ffmpeg` | `bitrate` |
| `.flac` | `AIFF`, `M4A`, `MP3`, `OGG`, `OPUS`, `WAV`, `WMA` | `ffmpeg` | `bitrate` |
| `.m4a` | `AIFF`, `FLAC`, `MP3`, `OGG`, `OPUS`, `WAV`, `WMA` | `ffmpeg` | `bitrate` |
| `.mp3` | `AIFF`, `FLAC`, `M4A`, `OGG`, `OPUS`, `WAV`, `WMA` | `ffmpeg` | `bitrate` |
| `.ogg` | `AIFF`, `FLAC`, `M4A`, `MP3`, `OPUS`, `WAV`, `WMA` | `ffmpeg` | `bitrate` |
| `.opus` | `AIFF`, `FLAC`, `M4A`, `MP3`, `OGG`, `WAV`, `WMA` | `ffmpeg` | `bitrate` |
| `.wav` | `AIFF`, `FLAC`, `M4A`, `MP3`, `OGG`, `OPUS`, `WMA` | `ffmpeg` | `bitrate` |
| `.wma` | `AIFF`, `FLAC`, `M4A`, `MP3`, `OGG`, `OPUS`, `WAV` | `ffmpeg` | `bitrate` |

## Video

**49 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.avi` | `GIF`, `MKV`, `MOV`, `MP3`, `MP4`, `WEBM`, `WMV` | `ffmpeg` | `audio_bitrate`, `crf`, `preset`, `resolution` |
| `.gif` | `AVI`, `MKV`, `MOV`, `MP3`, `MP4`, `WEBM`, `WMV` | `ffmpeg` | `audio_bitrate`, `crf`, `preset`, `resolution` |
| `.mkv` | `AVI`, `GIF`, `MOV`, `MP3`, `MP4`, `WEBM`, `WMV` | `ffmpeg` | `audio_bitrate`, `crf`, `preset`, `resolution` |
| `.mov` | `AVI`, `GIF`, `MKV`, `MP3`, `MP4`, `WEBM`, `WMV` | `ffmpeg` | `audio_bitrate`, `crf`, `preset`, `resolution` |
| `.mp4` | `AVI`, `GIF`, `MKV`, `MOV`, `MP3`, `WEBM`, `WMV` | `ffmpeg` | `audio_bitrate`, `crf`, `preset`, `resolution` |
| `.webm` | `AVI`, `GIF`, `MKV`, `MOV`, `MP3`, `MP4`, `WMV` | `ffmpeg` | `audio_bitrate`, `crf`, `preset`, `resolution` |
| `.wmv` | `AVI`, `GIF`, `MKV`, `MOV`, `MP3`, `MP4`, `WEBM` | `ffmpeg` | `audio_bitrate`, `crf`, `preset`, `resolution` |

## Documents

**31 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.docx` | `EPUB`, `HTML`, `MD`, `PDF`, `RTF`, `TXT` | `pandoc`, `soffice` | — |
| `.epub` | `DOCX`, `HTML`, `MD`, `RTF`, `TXT` | `pandoc` | — |
| `.html` | `DOCX`, `EPUB`, `MD`, `RTF`, `TXT` | `pandoc` | — |
| `.md` | `DOCX`, `EPUB`, `HTML`, `RTF`, `TXT` | `pandoc` | — |
| `.rtf` | `DOCX`, `EPUB`, `HTML`, `MD`, `TXT` | `pandoc` | — |
| `.txt` | `DOCX`, `EPUB`, `HTML`, `MD`, `RTF` | `pandoc` | — |

## Spreadsheets

**21 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.csv` | `ODS`, `PDF`, `TSV`, `XLSX` | `soffice` | — |
| `.ods` | `CSV`, `PDF`, `TSV`, `XLSX` | `soffice` | — |
| `.tsv` | `CSV`, `ODS`, `PDF`, `XLSX` | `soffice` | — |
| `.xls` | `CSV`, `ODS`, `PDF`, `TSV`, `XLSX` | `soffice` | — |
| `.xlsx` | `CSV`, `ODS`, `PDF`, `TSV` | `soffice` | — |

## Archives

**12 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.gz` | `TAR`, `ZIP` | `7zz` | `compression_level` |
| `.rar` | `GZ`, `TAR`, `ZIP` | `7zz` | `compression_level` |
| `.tar` | `GZ`, `ZIP` | `7zz` | `compression_level` |
| `.tgz` | `GZ`, `TAR`, `ZIP` | `7zz` | `compression_level` |
| `.zip` | `GZ`, `TAR` | `7zz` | `compression_level` |

## PDF

**8 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.pdf` | `DOCX`, `EPUB`, `JPG`, `MD`, `PNG`, `PPTX`, `TXT`, `XLSX` | `pandoc`, `pdftoppm`, `pdftotext` | `dpi` |

## Slides

**6 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.ppt` | `JPG`, `PDF`, `PNG` | `pdftoppm`, `soffice` | `dpi` |
| `.pptx` | `JPG`, `PDF`, `PNG` | `pdftoppm`, `soffice` | `dpi` |

## Subtitles

**4 verified offline pairs**

| Input Format | Supported Output Formats | Optional Engine(s) | Typical Options |
| :--- | :--- | :--- | :--- |
| `.srt` | `TXT`, `VTT` | Built-in | — |
| `.vtt` | `SRT`, `TXT` | Built-in | — |

---

## Request a New Format

Need an input or output extension not listed above? Open a **[New File Format Request](https://github.com/SahilMore06/Fluxora/issues/new?template=format_request.yml)**.

[Download Fluxora](https://github.com/SahilMore06/Fluxora#download) · [Open Web App](https://fluxora.live/app) · [CLI Documentation](../cli/README.md)

## Popular Step-by-Step Workflow Guides

- **Images:** [AVIF to JPG](../image-tools/avif-to-jpg.md) · [Batch iPhone HEIC to PDF](../image-tools/heic-to-pdf.md)
- **Video:** [MKV to MP4](../video-tools/mkv-to-mp4.md) · [Shrink Video to Exact Target MB](../video-tools/reduce-video-to-target-mb.md)
- **Audio:** [Lossless FLAC to MP3 & AAC](../audio-tools/flac-to-mp3.md)
- **PDF Security & OCR:** [Permanent Offline PDF Redaction](../pdf-tools/redact-pdf-offline.md) · [Offline OCR Searchable PDF](../pdf-tools/ocr-scanned-pdf.md) · [Sign, Protect & Unlock PDF](../pdf-tools/sign-and-protect-pdf.md)
- **Archives & Spreadsheets:** [Shrink 200 MB+ ZIP Archives](../archive-tools/reduce-zip-size.md) · [Excel XLSX to CSV & PDF](../document-tools/xlsx-to-csv-and-pdf.md)
- **Automation & Setup:** [CLI Batch Automation Cookbook](../cli/batch-automation-recipes.md) · [macOS Gatekeeper & Windows SmartScreen Verification](../troubleshooting/windows-smartscreen-and-macos-gatekeeper.md)
