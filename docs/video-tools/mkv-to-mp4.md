# Convert MKV to MP4 Locally

Convert `.mkv` recordings (OBS captures, screen recordings, and media archives) into standard `.mp4` files playable in QuickTime, macOS Finder, iOS, Premiere Pro, and browsers—100% locally.

## Supported Platforms
- **macOS 13+** (Desktop App & CLI)
- **Windows 10/11 (x64)** (Desktop App & CLI)

## Step-by-Step Instructions
1. Open Fluxora and drop one or more `.mkv` files into **Convert** (or use the Drag Wheel -> **MP4**).
2. Select **MP4** as the output format.
3. Click **Convert** — Fluxora processes the video locally via FFmpeg with H.264 (`yuv420p`) and AAC audio (`+faststart` enabled for immediate web playback).

### Command Line
```bash
fluxora convert recording.mkv --to mp4
```

## Prerequisites
- Requires **FFmpeg** installed locally (`brew install ffmpeg` on macOS or `winget install Gyan.FFmpeg` on Windows). Verify installation inside **Fluxora -> Settings -> Engines**.

> **Download Fluxora:** [GitHub Releases](https://github.com/SahilMore06/Fluxora#download)
