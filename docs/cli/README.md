# Fluxora CLI Reference

Automate offline file conversions in shell scripts, build steps, and terminal workflows on **macOS** and **Windows**.

Online reference: **[https://fluxora.live/cli](https://fluxora.live/cli)**

---

## Locating the CLI Binary

- **macOS:** Inside the installed app bundle (`/Applications/Fluxora.app/Contents/MacOS/Fluxora`) or via `fluxora` when linked onto your `PATH`.
- **Windows (Setup or Portable ZIP):** `fluxora-cli.exe` located inside `%LOCALAPPDATA%\Programs\Fluxora\` (or your extracted portable folder).

---

## Verified Command Syntax

```text
fluxora [input_file] [--to OUTPUT_FORMAT] [--out-dir OUT_DIR]
        [--overwrite] [--quality QUALITY] [--dpi DPI]
        [--bitrate BITRATE] [--crf CRF]
        [--resolution {original,1080p,720p,480p}]
        [--check-deps] [--list-formats]
```

---

## Complete Flag Reference

| Flag | Values / Default | Description |
| :--- | :--- | :--- |
| `input_file` | Path | Input file to convert or inspect |
| `--to OUTPUT_FORMAT` | Extension (e.g., `jpg`, `webp`, `mp4`, `pdf`, `docx`) | Target output format extension |
| `--out-dir OUT_DIR` | Directory path (default: source folder) | Destination directory for the converted file |
| `--overwrite` | Flag (default: off) | Overwrite an existing target file instead of appending `(1)` |
| `--quality QUALITY` | `1–100` (default: `85`) | Output image quality for lossy formats (`jpg`, `webp`, `avif`, `heic`) |
| `--dpi DPI` | Integer (default: `300`) | Rasterization resolution when rendering PDFs or vectors to images |
| `--bitrate BITRATE` | `128k`, `192k`, `256k`, `320k` | Target audio bitrate |
| `--crf CRF` | `0–51` (default: `23`) | Constant Rate Factor video quality (lower = higher quality, larger file) |
| `--resolution` | `original`, `1080p`, `720p`, `480p` | Target video output resolution |
| `--list-formats` | Flag | Print all verified target formats supported for `input_file` |
| `--check-deps` | Flag | Display detection status of optional local engines (`ffmpeg`, `magick`, `pandoc`, `soffice`, `pdftoppm`, `gs`, `7zz`) |
| `-h`, `--help` | Flag | Display CLI usage summary |

---

## Practical Examples

### Convert iPhone HEIC Photos to WebP
```bash
fluxora IMG_1042.heic --to webp --quality 84
```

### Batch-Convert a Folder of PNGs on macOS / Linux-style Shells
```bash
for img in ./raw/*.png; do
  fluxora "$img" --to webp --quality 82 --out-dir ./web
done
```

### Batch-Convert MOV Videos to 1080p MP4 in Windows PowerShell
```powershell
Get-ChildItem .\clips\*.mov | ForEach-Object {
  & "$env:LOCALAPPDATA\Programs\Fluxora\fluxora-cli.exe" $_.FullName --to mp4 --crf 24 --resolution 1080p --out-dir .\exports
}
```

### Render a PDF Deck to 300 DPI PNG Pages
```bash
fluxora presentation.pdf --to png --dpi 300 --out-dir ./slides
```

### Inspect Compatibility & Local Engines
```bash
fluxora contract.pdf --list-formats
fluxora --check-deps
```

---

## Exit Behavior & Safety

- Source files are **never modified or deleted** by CLI runs.
- Without `--overwrite`, existing output filenames are preserved and new files receive collision-safe numbering (`output (1).webp`).
- Optional engine errors report the exact missing local dependency so you can install it via Homebrew, Winget, or Chocolatey.

Download Fluxora desktop packages: [Download Center](../downloads/README.md).
