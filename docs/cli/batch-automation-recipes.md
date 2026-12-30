# Fluxora CLI Batch Automation Cookbook

Automate repeatable offline folder conversions, image compression, and PDF pipelines from macOS Terminal, Windows PowerShell, or scheduled local jobs.

## 1. Convert an Entire Folder of Camera Photos to WebP
```bash
# macOS / Linux (zsh/bash)
fluxora convert ~/Pictures/Shoot/*.heic --to webp --quality 84 --output-dir ~/Pictures/Shoot_WebP
```
```powershell
# Windows PowerShell
Get-ChildItem "$env:USERPROFILE\Pictures\Shoot\*.png" | ForEach-Object {
  fluxora convert $_.FullName --to webp --quality 84
}
```

## 2. Batch Strip EXIF & GPS Metadata Before Publishing
```bash
fluxora tool strip-metadata ./client-photos/*.jpg --output-dir ./client-photos-clean
```

## 3. Shrink All Oversized PDFs in a Directory
```bash
for f in ./reports/*.pdf; do
  fluxora tool compress-pdf "$f" --preset ebook
done
```

## 4. Check Installed Local Engines
```bash
fluxora doctor
```

> Full CLI reference: [fluxora.live/cli](https://fluxora.live/cli) · [Download Fluxora](https://github.com/SahilMore06/Fluxora#download)
