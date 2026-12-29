# Extract Audio (MP3) from Video Offline

Pull clean `.mp3` audio tracks out of `.mp4`, `.mov`, `.mkv`, `.avi`, `.webm`, or `.wmv` videos locally for podcasts, lectures, and voice memos.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.mp4`, `.mov`, `.mkv`, `.avi`, `.webm`, or `.wmv` video with an audio track |
| **Expected Output** | Standalone `.mp3` audio file at your chosen bitrate |
| **Optional Dependencies** | Local `ffmpeg` |

## Step-by-Step Instructions

1. Drop your video into **Convert** (or drag it in Finder/Explorer and tap `Shift` on macOS / `Alt` on Windows).
2. Select **MP3** as the target format.
3. Choose a bitrate (`192k` for speech/podcasts, `256k–320k` for music) and click **Convert**.

## CLI Command

```bash
fluxora lecture.mov --to mp3 --bitrate 192k
```

## Troubleshooting

- **Conversion fails with no audio stream:** Silent screen recordings or GIFs contain no audio track to extract.
- **Verify FFmpeg:** Run `fluxora --check-deps` or inspect **Settings → Engines**.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
