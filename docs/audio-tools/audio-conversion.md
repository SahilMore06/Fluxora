# Convert Audio Formats Offline

Transcode across 63 verified audio pairs—`FLAC`, `WAV`, `AIFF`, `MP3`, `M4A`, `OGG`, `OPUS`, and `WMA`—with selectable bitrate controls.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.aif`, `.aiff`, `.flac`, `.m4a`, `.mp3`, `.ogg`, `.opus`, `.wav`, or `.wma` |
| **Expected Output** | `.aiff`, `.flac`, `.m4a`, `.mp3`, `.ogg`, `.opus`, `.wav`, or `.wma` |
| **Optional Dependencies** | Local `ffmpeg` |

## Step-by-Step Instructions

1. Drop audio files or an album folder into **Convert** (or use the Drag Wheel with `Shift` / `Alt`).
2. Select your target format (for example, `FLAC → MP3`, `WAV → M4A`, or `AIFF → FLAC`).
3. Choose **Bitrate** (`128k`, `192k`, `256k`, or `320k`) for lossy formats.
4. Click **Convert**.

## CLI Command

```bash
fluxora master.wav --to mp3 --bitrate 320k
fluxora track.flac --to m4a --bitrate 256k
```

## Troubleshooting

- **Need lossless quality?** Choose `FLAC` (compressed lossless) or `WAV` / `AIFF` (uncompressed).
- **FFmpeg missing?** Install via Homebrew (`brew install ffmpeg`) or Winget (`winget install Gyan.FFmpeg`).
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
