# Fluxora™

**Private, offline file conversion and desktop automation for macOS 13+ and Windows 10/11 (x64).** Convert 266 file format pairs locally from the Liquid Glass desktop workspace, CLI, or Finder / Windows Explorer drag overlay — with zero cloud uploads, zero accounts, and zero telemetry.

[![Website](https://img.shields.io/badge/Website-fluxora.live-F28A32?style=flat-square)](https://fluxora.live/)
[![Official Release](https://img.shields.io/github/v/release/SahilMore06/Fluxora?label=Official%20Release&style=flat-square&color=16A34A)](https://github.com/SahilMore06/Fluxora/releases/latest)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary%20%28All%20Rights%20Reserved%29-DC2626?style=flat-square)](LICENSE)
[![Copyright](https://img.shields.io/badge/Copyright-%C2%A9%202026%20Fluxora%20%2F%20SahilMore06-1E293B?style=flat-square)](COPYRIGHT.md)
[![Checksum Verified](https://img.shields.io/badge/Binaries-SHA--256%20Verified-0284C7?style=flat-square)](https://github.com/SahilMore06/Fluxora/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-13%2B%20%28Apple%20Silicon%20%26%20Intel%29-222325?style=flat-square)](#download-and-installation)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20%28x64%29-0078D4?style=flat-square)](#download-and-installation)

[Website](https://fluxora.live/) · [Showcase](#product-showcase) · [Download](#download-and-installation) · [Capabilities](#supported-formats) · [System Overview](ARCHITECTURE.md) · [License & Copyright](#copyright-licensing--intellectual-property) · [Privacy](PRIVACY.md) · [Changelog](CHANGELOG.md) · [Report a Bug](https://github.com/SahilMore06/Fluxora/issues/new/choose)

> **Official Public Release Hub & Intellectual Property Notice**
> This repository is the official public distribution hub, documentation portal, and issue tracker for **Fluxora™** (`https://fluxora.live`). **Fluxora™ is proprietary software** (`Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved.`). Source code is maintained privately and is **not** licensed for copying, cloning, reverse engineering, or redistribution. See [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md) for full legal terms.

---

<a id="product-showcase"></a>

![Fluxora offline file converter and batch workflow showcase](docs/assets/fluxora_showcase.webp)

---

![Fluxora radial drag overlay in light and dark mode](docs/assets/drag_wheel_showcase.png)

## Why Fluxora

| Everyday File Workflow Friction | How Fluxora Handles It |
| :--- | :--- |
| **Sensitive Files Leaving Your Device** | Every conversion, preview, compression, and metadata cleanup executes 100% locally on your Mac or Windows PC with zero cloud uploads, accounts, or telemetry ([Privacy Policy](PRIVACY.md)). |
| **Upload Limits & Subscription Walls** | Fast, unlimited offline batch processing on macOS (Apple Silicon & Intel) and Windows 10/11 (x64) in compact native installers. |
| **Context Switching Between Utilities** | Convert, inspect before/after quality with a 2.5× loupe, shrink, crop, split, merge, scrub EXIF/GPS metadata, or trigger native OS actions right from Finder, Windows Explorer, or the Liquid Glass workspace. |
| **Staying Current Safely** | Optional in-app update notifications check public GitHub Releases and cryptographically verify downloads against `SHA256SUMS.txt` before opening the installer (toggleable in Settings). |
| **Accidental File Overwrites** | Source files stay untouched by default; outputs write cleanly beside originals with incremental numbering (`report (1).pdf`). |

---

## Download and Installation

Download official, SHA-256 verified desktop releases exclusively from [fluxora.live](https://fluxora.live/) or [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest):

| Package | Official Download | Platform | Verification / Install |
| :--- | :--- | :--- | :--- |
| **macOS Disk Image** | [Download `Fluxora.dmg`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.dmg) | macOS 13+ | Open `Fluxora.dmg` and drag `Fluxora.app` into `Applications` |
| **macOS Standalone ZIP** | [Download `Fluxora.app.zip`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.app.zip) | macOS 13+ | Extract and move `Fluxora.app` to `/Applications` |
| **Windows Setup Installer** | [Download `Fluxora-Setup-1.2.0-x64.exe`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora-Setup-1.2.0-x64.exe) | Windows 10/11 (x64) | Per-user setup wizard (no Administrator rights required) with optional Explorer right-click menu & system tray startup |
| **Windows Portable ZIP** | [Download `Fluxora-Windows-x64.zip`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora-Windows-x64.zip) | Windows 10/11 (x64) | Extract anywhere and run `Fluxora.exe` or `fluxora-cli.exe` |
| **Integrity Checksums** | [View `SHA256SUMS.txt` & Release Notes](https://github.com/SahilMore06/Fluxora/releases/latest) | All builds | Verify via `shasum -a 256 -c SHA256SUMS.txt` (macOS) or PowerShell `Get-FileHash` (Windows) |

<div align="center">
  <img src="docs/assets/dmg_installer_showcase.webp" alt="Fluxora macOS Drag-to-Applications DMG Installer" width="680" />
</div>

### First-Launch Setup on macOS

1. Open `Fluxora.dmg` and drag `Fluxora.app` onto the `Applications` shortcut.
2. Verify the download checksum against `SHA256SUMS.txt` from the official release page.
3. On first launch, if macOS Gatekeeper prompts for a direct download, right-click `Fluxora.app` and click **Open** (or run `xattr -cr /Applications/Fluxora.app`).
4. Review the offline [Privacy Policy](PRIVACY.md) and [Terms](TERMS.md), accept, and drop any file into the workspace.
5. Optional local tools for extended audio/video/office conversions can be installed via Homebrew and checked in **Settings → Engines → Verify Installed Tools**:

   ```bash
   brew install ffmpeg imagemagick pandoc poppler ghostscript sevenzip
   brew install --cask libreoffice
   ```

### First-Launch Setup on Windows 10 / 11 (x64)

1. Run `Fluxora-Setup-1.2.0-x64.exe` (installs cleanly per-user under `%LOCALAPPDATA%\Programs\Fluxora` without UAC elevation) or extract `Fluxora-Windows-x64.zip`.
2. Optionally enable the **Convert with Fluxora** Windows Explorer right-click menu and System Tray startup during setup or anytime in **Settings → General**.
3. Review the offline [Privacy Policy](PRIVACY.md) and [Terms](TERMS.md) on first launch.
4. Optional local tools for extended audio/video/office conversions can be installed via Winget or Chocolatey and verified in **Settings → Engines → Verify Installed Tools**:

   ```powershell
   choco install -y ffmpeg imagemagick pandoc poppler ghostscript 7zip libreoffice-fresh
   ```

---

## Desktop Workspace & Drag Overlay

![Fluxora Liquid Glass desktop workspace in light mode](docs/assets/main_window_light.png)

![Fluxora Liquid Glass settings and dark theme](docs/assets/main_window_dark.png)

### Finder & Explorer Drag Wheel

Drag any file or folder in macOS Finder or Windows Explorer and tap a modifier key to summon the non-activating floating wheel at your cursor:

| macOS Trigger | Windows Trigger | Mode | Capabilities |
| :--- | :--- | :--- | :--- |
| `Shift` | `Alt` | **Convert** | Context-filtered target formats matched to the dragged file type |
| `Command` | `Ctrl` | **Quick Tools** | Compress, Resize, Rotate, Crop, Trim, Split, Merge, Metadata Strip, To PDF |
| `Control` | `Shift` | **OS Actions** | AirDrop (macOS) / Reveal in Explorer (Windows), Float Preview, Copy, Move, Copy Path, Open in Terminal |

---

<a id="supported-formats"></a>

## Supported Formats

Fluxora supports **266 verified offline conversion pairs** across **47 input extensions**, **39 output formats**, and **9 categories** (browse the full searchable matrix at [fluxora.live/formats](https://fluxora.live/formats)):

| Category | Pairs | Input Extensions | Output Formats |
| :--- | :---: | :--- | :--- |
| **Images** | 72 | `avif`, `bmp`, `heic`, `jpeg`, `jpg`, `png`, `svg`, `tif`, `tiff`, `webp` | `avif`, `bmp`, `heic`, `jpg`, `pdf`, `png`, `tiff`, `webp` |
| **Audio** | 63 | `aif`, `aiff`, `flac`, `m4a`, `mp3`, `ogg`, `opus`, `wav`, `wma` | `aiff`, `flac`, `m4a`, `mp3`, `ogg`, `opus`, `wav`, `wma` |
| **Video** | 49 | `avi`, `gif`, `mkv`, `mov`, `mp4`, `webm`, `wmv` | `avi`, `gif`, `mkv`, `mov`, `mp3`, `mp4`, `webm`, `wmv` |
| **Documents** | 31 | `docx`, `epub`, `html`, `md`, `rtf`, `txt` | `docx`, `epub`, `html`, `md`, `pdf`, `rtf`, `txt` |
| **Spreadsheets** | 21 | `csv`, `ods`, `tsv`, `xls`, `xlsx` | `csv`, `ods`, `pdf`, `tsv`, `xlsx` |
| **Archives** | 12 | `gz`, `rar` (extract), `tar`, `tgz`, `zip` | `gz`, `tar`, `zip` |
| **PDF** | 8 | `pdf` | `docx`, `epub`, `jpg`, `md`, `png`, `pptx`, `txt`, `xlsx` |
| **Slides** | 6 | `ppt`, `pptx` | `jpg`, `pdf`, `png` |
| **Subtitles** | 4 | `srt`, `vtt` | `srt`, `txt`, `vtt` |

---

## Copyright, Licensing & Intellectual Property

- **License:** Fluxora™ is **proprietary software** licensed free of charge for personal and internal commercial end-user use under the [Fluxora Proprietary Software License](LICENSE).
- **Copyright Claim:** `Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved.` The Fluxora™ name, logo, Liquid Glass UI designs, installers, showcase media, documentation, and underlying proprietary codebase are protected under copyright and intellectual property law. Copying, cloning, decompiling, rebranding, or redistributing Fluxora or derivative works without written permission is strictly prohibited (see [COPYRIGHT.md](COPYRIGHT.md) and [NOTICE](NOTICE)).
- **Third-Party Compliance:** Attributions and upstream license notices for open-source libraries and optional local tools are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **Security & Privacy:** Report vulnerabilities privately via [GitHub Security Advisories](https://github.com/SahilMore06/Fluxora/security/advisories/new) ([Security Policy](SECURITY.md) · [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md)).
