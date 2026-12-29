# Convert MOV to MP4 Offline

Convert macOS QuickTime and iPhone `.mov` videos into widely compatible H.264 `.mp4` files locally—with zero file-size caps or upload wait times.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | One or more `.mov` video files |
| **Expected Output** | Standard `.mp4` videos playable on Windows, Android, browsers, Discord, and WhatsApp |
| **Optional Dependencies** | Local `ffmpeg` (`brew install ffmpeg` on macOS or `winget install Gyan.FFmpeg` on Windows) |

## Step-by-Step Instructions

### Desktop Studio
1. Drop `.mov` files into Fluxora's **Convert** tab.
2. Select **MP4** as the target format.
3. *(Optional)* Choose **Resolution** (`original`, `1080p`, `720p`, `480p`) and **CRF** quality (`23` default, lower = higher quality).
4. Click **Convert**.

### Drag Wheel
1. Drag a `.mov` file in Finder or Explorer, tap `Shift` (macOS) or `Alt` (Windows), and drop onto **MP4**.

## CLI Command

```bash
fluxora screen_recording.mov --to mp4 --crf 23 --resolution 1080p
```

## Troubleshooting

- **Error says `ffmpeg` is missing:** Install FFmpeg locally and click **Settings → Engines → Verify Installed Tools**.
- **Output file is still too large for Discord/email:** Use [Video Compression](video-compression.md) with an exact **Target MB** cap.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
