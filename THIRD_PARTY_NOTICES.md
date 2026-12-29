# Third-Party Software Notices

**Fluxora™** is proprietary software governed by the [Fluxora Proprietary Software License](LICENSE) (`Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved.`).

Official Fluxora macOS packages include the third-party runtime notices and attributions below. Full license texts for bundled libraries are also included inside `Fluxora.app/Contents/Resources/Licenses`.

## Bundled Runtime Attributions

- **Qt / PySide6 Essentials (`LGPL-3.0-only`):** Dynamically linked in compliance with LGPL-3.0. Users may inspect the bundled Qt frameworks inside `Fluxora.app`.
- **Pillow (`MIT-CMU`), NumPy (`BSD-3-Clause`), Pandas (`BSD-3-Clause`), OpenPyXL (`MIT`), lxml (`BSD-3-Clause`), pypdf (`BSD-3-Clause`), python-docx (`MIT`), python-pptx (`MIT`), filetype (`MIT`), PyObjC (`MIT`):** Permissive open-source runtime libraries.
- **macOS Native HEIC Codec:** Fluxora reads and writes HEIC images using Apple's system codec on macOS.
- **Zero Strong-Copyleft Python Dependencies:** The packaged macOS application bundle contains no bundled AGPL or GPL Python packages.

## Optional User-Installed Local Tools

Fluxora can invoke optional third-party command-line tools separately installed on your Mac (for example via Homebrew). Each external tool remains subject to its own license:

| Tool | Upstream Project | License | Source |
| :--- | :--- | :--- | :--- |
| `ffmpeg / ffprobe` | FFmpeg | LGPL-2.1+ / GPL-2.0+ | https://ffmpeg.org/download.html |
| `magick` | ImageMagick | ImageMagick License | https://github.com/ImageMagick/ImageMagick |
| `pandoc` | Pandoc | GPL-2.0-or-later | https://github.com/jgm/pandoc |
| `pdftoppm / pdftotext` | Poppler | GPL-2.0-only / GPL-3.0-only | https://poppler.freedesktop.org/ |
| `gs` | Ghostscript | AGPL-3.0-only / Commercial | https://ghostscript.com/releases/gsdnld.html |
| `soffice` | LibreOffice | MPL-2.0 | https://www.libreoffice.org/download/download-libreoffice/ |
| `7zz` | 7-Zip | LGPL-2.1+ (with unRAR restriction) | https://www.7-zip.org/download.html |

## Lucide & Feather Icons

Workspace vector iconography uses icons from **Lucide** (ISC License) and icons derived from **Feather** (MIT License):

- Lucide — Copyright (c) 2026 Lucide Icons and Contributors (ISC License)
- Feather — Copyright (c) 2013-present Cole Bemis (MIT License)
