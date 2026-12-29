# Compress Audio Files Offline

Shrink large uncompressed `.wav`, `.aiff`, or `.flac` recordings into compact `.m4a`, `.mp3`, or `.opus` files locally.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.wav`, `.aiff`, `.aif`, `.flac`, `.mp3`, `.m4a`, `.ogg`, or `.opus` |
| **Expected Output** | Compact compressed audio file (`_compressed` suffix via Quick Tools, or chosen extension via Convert) |
| **Optional Dependencies** | Local `ffmpeg` |

## Step-by-Step Instructions

### Drag Wheel Quick Tools
1. Drag your audio file in Finder or Explorer and tap `Command` (macOS) or `Ctrl` (Windows).
2. Drop onto **COMPRESS** (automatically encodes uncompressed WAV/AIFF/FLAC into crisp 128 kbps `.m4a`).

### Custom Bitrate in Convert Tab
1. Drop files into **Convert**, select **M4A**, **MP3**, or **OPUS**, choose `128k` or `192k`, and click **Convert**.

## CLI Command

```bash
fluxora podcast_raw.wav --to m4a --bitrate 128k
```

## Troubleshooting

- **Want smallest size for voice?** Choose `OPUS` or `M4A` at `128k`.
- **FFmpeg missing:** Install FFmpeg locally and refresh **Settings → Engines**.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
