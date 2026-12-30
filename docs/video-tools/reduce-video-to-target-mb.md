# Shrink Videos to an Exact Target MB Offline

Reduce large `.mp4`, `.mov`, `.mkv`, or `.webm` videos to fit strict size limits (Discord 10 MB / 25 MB, email 25 MB, WhatsApp, or portal uploads) locally without uploading footage to web compressors.

## Supported Platforms
- **macOS 13+** · **Windows 10/11 (x64)**

## Presets & Target-MB Mode
1. Open **Fluxora -> Tools -> Reduce Video Size**.
2. Drop your video file and choose either:
   - **Exact Target MB** (e.g., `8 MB`, `20 MB`, `45 MB`) — Fluxora probes exact video duration via `ffprobe` and computes the optimal H.264 video + AAC audio bitrate automatically.
   - **Smart Presets:**
     - **Tiny (480p, CRF 32)** — smallest shareable file
     - **Compact (720p, CRF 28)** — WhatsApp / chat sharing
     - **Balanced (1080p, CRF 25)** — sharp visual quality with major savings
     - **High Quality (Original Res, CRF 21)** — minimal visual loss
3. Click **Reduce Size** and inspect the before/after savings directly in Fluxora.

## Prerequisites
- Local **FFmpeg** & **FFprobe** (`brew install ffmpeg` / `winget install Gyan.FFmpeg`).

> **Download Fluxora:** [GitHub Releases](https://github.com/SahilMore06/Fluxora#download)
