# Fluxora™

**Private, offline file conversion and desktop automation for macOS 13+.** Convert 266 file format pairs locally from the Liquid Glass desktop workspace, Finder drag overlay, or Finder Quick Action — with zero cloud uploads, zero accounts, and zero telemetry.

[![Website](https://img.shields.io/badge/Website-fluxora.live-F28A32?style=flat-square)](https://fluxora.live/)
[![Official Release](https://img.shields.io/github/v/release/SahilMore06/Fluxora?label=Official%20Release&style=flat-square&color=16A34A)](https://github.com/SahilMore06/Fluxora/releases/latest)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary%20(All%20Rights%20Reserved)-DC2626?style=flat-square)](LICENSE)
[![Copyright](https://img.shields.io/badge/Copyright-%C2%A9%202026%20Fluxora%20%2F%20SahilMore06-1E293B?style=flat-square)](COPYRIGHT.md)
[![Checksum Verified](https://img.shields.io/badge/Binaries-SHA--256%20Verified-0284C7?style=flat-square)](https://github.com/SahilMore06/Fluxora/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-13%2B%20(Apple%20Silicon%20%26%20Intel)-222325?style=flat-square)](#download-and-installation)

[Website](https://fluxora.live/) · [Showcase](#product-showcase) · [Download](#download-and-installation) · [Capabilities](#supported-formats) · [System Overview](ARCHITECTURE.md) · [License & Copyright](#copyright-licensing--intellectual-property) · [Privacy](PRIVACY.md) · [Changelog](CHANGELOG.md) · [Report a Bug](https://github.com/SahilMore06/Fluxora/issues/new/choose)

> **Official Public Release Hub & Intellectual Property Notice**
> This repository is the official public distribution hub, documentation portal, and issue tracker for **Fluxora™** (`https://fluxora.live`). **Fluxora™ is proprietary software** (`Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved.`). Source code is maintained privately and is **not** licensed for copying, cloning, reverse engineering, or redistribution. See [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md) for full legal terms.

---

<a id="product-showcase"></a>

![Fluxora offline macOS file converter and batch workflow showcase](docs/assets/fluxora_showcase.webp)

---

![Fluxora Finder drag overlay in light and dark mode](docs/assets/drag_wheel_showcase.png)

## Why Fluxora

| Everyday File Workflow Friction | How Fluxora Handles It |
| :--- | :--- |
| **Sensitive Files Leaving Your Mac** | Every conversion, preview, compression, and metadata cleanup executes 100% locally on your Mac with zero cloud uploads, accounts, or telemetry ([Privacy Policy](PRIVACY.md)). |
| **Upload Limits & Subscription Walls** | Fast, unlimited offline batch processing on Apple Silicon and Intel Macs in a compact `56 MB` native bundle. |
| **Context Switching Between Utilities** | Convert, inspect before/after quality with 2.5× loupe, shrink, crop, split, merge, scrub EXIF/GPS metadata, or trigger macOS native actions right from Finder or the Liquid Glass workspace. |
| **Staying Current Safely** | Optional in-app update notifications check public GitHub Releases and cryptographically verify `Fluxora.dmg` against `SHA256SUMS.txt` before opening the installer (toggleable in Settings). |
| **Accidental File Overwrites** | Source files stay untouched by default; outputs write cleanly beside originals with incremental numbering (`report (1).pdf`). |

---

## Download and Installation

Download official, SHA-256 verified macOS releases exclusively from [fluxora.live](https://fluxora.live/) or [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest):

| Package | Official Download | Platform | Verification |
| :--- | :--- | :--- | :--- |
| **macOS Disk Image** | [Download `Fluxora.dmg`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.dmg) | macOS 13+ | Open `Fluxora.dmg` and drag `Fluxora.app` into `Applications` |
| **Standalone Archive** | [Download `Fluxora.app.zip`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.app.zip) | macOS 13+ | Extract and move `Fluxora.app` to `/Applications` |
| **Integrity Checksums** | [View `SHA256SUMS.txt` & Release Notes](https://github.com/SahilMore06/Fluxora/releases/latest) | All builds | Verify via `shasum -a 256 -c SHA256SUMS.txt` |

<div align="center">
  <img src="docs/assets/dmg_installer_showcase.webp" alt="Fluxora macOS Drag-to-Applications DMG Installer" width="680" />
</div>

### First-Launch Setup on macOS

1. Open `Fluxora.dmg` and drag `Fluxora.app` onto the `Applications` shortcut.
2. Verify the download checksum against `SHA256SUMS.txt` from the official release page.
3. On first launch, if macOS Gatekeeper prompts for a direct download, right-click `Fluxora.app` and click **Open** (or run `xattr -cr /Applications/Fluxora.app`).
4. Review and accept the bundled [Privacy Policy](PRIVACY.md) and [Terms & Conditions](TERMS.md).
5. Starting in `v1.2.0`, Fluxora automatically notifies you when newer verified releases are published (toggleable anytime in **Settings → General → Software updates**).
6. Optional local Homebrew runtimes (`ffmpeg`, `imagemagick`, `pandoc`, `poppler`, `ghostscript`, `sevenzip`, `libreoffice`) can be checked and verified in **Settings → Engines**.

---

## Liquid Glass Workspace & Instant Finder Overlay

### Responsive Batch Queue & File Inspector

Drop individual files or nested folders into the Liquid Glass workspace (`Glass`, `Studio`, and `Compact` layouts) to assign per-file or bulk output formats, inspect live before/after quality with the interactive split comparison and 2.5× loupe, adjust quality/CRF/resolution/bitrate/DPI settings, and execute conversions concurrently offline.

![Fluxora desktop conversion queue in light mode](docs/assets/main_window_light.png)

![Fluxora dark theme settings and tool preferences](docs/assets/main_window_dark.png)

### Finder Drag Overlay

Drag any file or folder in Finder and tap a modifier key to summon the floating overlay right at your cursor:

| Trigger | Mode | Capabilities |
| :--- | :--- | :--- |
| `Shift` | **Convert** | Context-filtered target formats matched to the dragged file type |
| `Command` | **Quick Tools** | Compress, Resize, Rotate, Crop, Trim, Split, Merge, Metadata Strip, To PDF |
| `Control` | **macOS Actions** | AirDrop, Floating Preview, Copy, Move, Copy Path, Open in Terminal |

---

## Supported Formats

Fluxora supports **266 local conversion pairs** across **47 input extensions**, **39 output formats**, and **9 categories**. Browse the searchable format matrix at [fluxora.live/formats](https://fluxora.live/formats) or explore guides for [HEIC to JPG](https://fluxora.live/convert/heic-to-jpg), [MOV to MP4](https://fluxora.live/convert/mov-to-mp4), [PDF to DOCX](https://fluxora.live/convert/pdf-to-docx), [Compress PDF](https://fluxora.live/convert/compress-pdf), and [Strip Metadata](https://fluxora.live/convert/strip-exif-metadata).

| Category | Pairs | Input Formats | Output Formats |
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

## High-Level System Overview

Fluxora separates user interaction, format compatibility routing, and isolated offline workers into clean local boundaries so files never leave your device. Read the conceptual architecture in [ARCHITECTURE.md](ARCHITECTURE.md).

```mermaid
flowchart LR
    A["User Surfaces<br/>(Liquid Glass Workspace · Finder Overlay · Quick Action)"] --> B["Smart Format Router<br/>(266 Pairs · Compatibility Filter)"]
    B --> C["Parallel Offline Job Engine<br/>(Isolated Local Workers · Zero Uploads)"]
    C --> D["Local Processing Pipelines<br/>(Images · Video · Audio · PDF · Office · Archives)"]
    D --> E["Non-Destructive Local Output<br/>(Auto-Numbered Files · History · macOS Actions)"]
```

---

## Copyright, Licensing & Intellectual Property

- **Copyright Claim:** Copyright © 2026 **Fluxora / SahilMore06**. All rights reserved worldwide.
- **Proprietary License:** Official Fluxora macOS binaries are licensed free of charge for personal and internal commercial **end-user use only** under the [Fluxora Proprietary Software License](LICENSE).
- **Protected Assets & Anti-Cloning Notice:** The **Fluxora™** brand name, emblems, interface designs (including the Liquid Glass workspace and Finder overlay interaction model), showcase media, documentation, and underlying proprietary codebase are protected under copyright and intellectual property law. Copying, cloning, decompiling, rebranding, or redistributing Fluxora or derivative works without written permission is strictly prohibited (see [COPYRIGHT.md](COPYRIGHT.md) and [NOTICE](NOTICE)).
- **Third-Party Compliance:** Attributions and upstream license notices for open-source libraries and optional local tools are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **Security & Privacy:** Report vulnerabilities privately via [GitHub Security Advisories](https://github.com/SahilMore06/Fluxora/security/advisories/new) ([Security Policy](SECURITY.md) · [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md)).
