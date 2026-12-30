# Convert Lossless FLAC to MP3 or AAC Offline

Batch-convert studio `.flac` or `.wav` audio libraries into compact `.mp3`, `.m4a`, or `.aac` tracks completely locally while preserving metadata tags.

## Supported Platforms
- **macOS 13+** · **Windows 10/11 (x64)** · **CLI**

## Step-by-Step Instructions
1. Drag your `.flac` tracks or album folder into **Fluxora -> Convert**.
2. Choose **MP3** (recommended `320k` for archival listening, `192k` for podcasts/mobile) or **M4A / AAC**.
3. Click **Convert All** to transcode the entire batch locally using FFmpeg.

### Command Line
```bash
fluxora convert ./album-flac/ --to mp3 --bitrate 320k
```

## Troubleshooting
- If audio conversion reports a missing engine, install FFmpeg (`brew install ffmpeg` on macOS or `winget install Gyan.FFmpeg` on Windows) and click **Verify Installed Tools** in **Settings -> Engines**.

> **Download Fluxora:** [GitHub Releases](https://github.com/SahilMore06/Fluxora#download)
