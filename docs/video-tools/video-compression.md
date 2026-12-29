# Compress Video & Reduce Video Size Offline

Shrink large `.mp4`, `.mov`, `.mkv`, or `.webm` videos locally using smart presets (`Tiny 480p`, `Compact 720p`, `Balanced 1080p`, `High Quality`) or an exact **Target MB** budget.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.mp4`, `.mov`, `.mkv`, `.avi`, `.webm`, or `.wmv` video files |
| **Expected Output** | Smaller `.mp4` (or source-container) video saved beside the original |
| **Optional Dependencies** | Local `ffmpeg` and `ffprobe` |

## Step-by-Step Instructions

### Desktop Tools Tab (Preset or Exact Target MB)
1. Open **Tools → Reduce Video**.
2. Select your video file.
3. Choose a quality preset (`Tiny 480p`, `Compact 720p`, `Balanced 1080p`, `High Quality`) **or** enter a **Target MB** limit (for example, `25 MB` for email or `8 MB` for chat).
4. Click **Run** and track live progress.

### Drag Wheel Quick Tools
1. Drag a video in Finder or Explorer, tap `Command` (macOS) or `Ctrl` (Windows), and drop onto **COMPRESS**.

## CLI Command

```bash
fluxora demo_4k.mov --to mp4 --crf 28 --resolution 720p --out-dir ./smaller
```

## Troubleshooting

- **Need smaller size than CRF 28?** Drop resolution to `720p` or `480p` or use **Tools → Reduce Video** with an explicit Target MB.
- **FFmpeg not detected:** Verify installation in **Settings → Engines**.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
