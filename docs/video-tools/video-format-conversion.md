# Convert Between Video Formats Offline

Convert across 49 verified offline video pairs including `MP4`, `MOV`, `MKV`, `AVI`, `WebM`, `WMV`, animated `GIF`, and `MP3` audio extraction.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.avi`, `.gif`, `.mkv`, `.mov`, `.mp4`, `.webm`, or `.wmv` |
| **Expected Output** | `.avi`, `.gif`, `.mkv`, `.mov`, `.mp3`, `.mp4`, `.webm`, or `.wmv` |
| **Optional Dependencies** | Local `ffmpeg` |

## Step-by-Step Instructions

1. Drop one or more videos into **Convert**.
2. Pick any compatible target (`MP4`, `WebM`, `MKV`, `MOV`, `GIF`, or `MP3`).
3. Set **CRF** (default `23`) and **Resolution** (`original`, `1080p`, `720p`, `480p`) in the Inspector.
4. Click **Convert**.

## CLI Command

```bash
fluxora clip.mkv --to mp4 --crf 22
fluxora reaction.mp4 --to gif --resolution 480p
```

## Troubleshooting

- **Animated GIF is large:** Lower resolution to `480p` and keep source clips short (under 10 seconds).
- See all 49 verified video pairs in [Supported Formats](../supported-formats/README.md#video).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
