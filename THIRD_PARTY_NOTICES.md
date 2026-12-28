# Third-Party Software Notices

Fluxora™ is proprietary software licensed under the [Fluxora Proprietary Software License](LICENSE) (Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved.).

This inventory lists the packages in the build environment and the external commands Fluxora can run. Regenerate it with the following command.

```bash
.venv/bin/python scripts/audit_licenses.py --write-notices THIRD_PARTY_NOTICES.md
```

## Distribution notes

- The app uses python-docx and pypdf for Word export. It can use a separately installed pdf2docx command. The app bundle excludes pdf2docx and pymupdf.
- The workspace uses Lucide icons, including icons derived from Feather. See the license text at the end of this file.
- **Qt / PySide6 (`LGPL-3.0-only`):** Dynamically linked under LGPL-3.0 obligations; users can inspect and relink Qt libraries.
- The macOS app reads and writes HEIC through the system codec. It excludes pillow-heif and its native libraries.
- **External CLI tools:** Invoked strictly via separate subprocesses (`shell=False`) and currently installed separately by the user (e.g., via Homebrew).

## Python Packages

| Package | Version | License | Category |
| :--- | :--- | :--- | :--- |
| `altgraph` | `0.17.5` | MIT | `permissive` |
| `dmgbuild` | `2.0.0` | MIT | `permissive` |
| `ds_store` | `1.3.4` | MIT | `permissive` |
| `et_xmlfile` | `2.0.0` | MIT | `permissive` |
| `filetype` | `1.2.0` | MIT | `permissive` |
| `iniconfig` | `2.3.1` | MIT | `permissive` |
| `lxml` | `6.2.1` | BSD-3-Clause | `permissive` |
| `mac_alias` | `2.2.4` | MIT | `permissive` |
| `macholib` | `1.16.4` | MIT | `permissive` |
| `numpy` | `2.5.5` | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | `permissive` |
| `openpyxl` | `3.1.5` | MIT | `permissive` |
| `packaging` | `26.4` | Apache-2.0 OR BSD-2-Clause | `permissive` |
| `pandas` | `3.1.2` | BSD-3-Clause | `permissive` |
| `pillow` | `13.0.0` | MIT-CMU | `permissive` |
| `pip` | `26.3.1` | MIT | `permissive` |
| `pluggy` | `1.7.0` | MIT | `permissive` |
| `Pygments` | `2.21.1` | BSD-2-Clause | `permissive` |
| `pyinstaller` | `6.22.3` | GPL-2.0-or-later WITH Bootloader-exception (build tool only) | `build-exception` |
| `pyinstaller-hooks-contrib` | `2026.11` | Apache-2.0 OR GPL-2.0-only (build tool only) | `build-exception` |
| `pyobjc-core` | `13.1` | MIT | `permissive` |
| `pyobjc-framework-Cocoa` | `13.1` | MIT | `permissive` |
| `pyobjc-framework-Quartz` | `13.1` | MIT | `permissive` |
| `pypdf` | `7.4.2` | BSD-3-Clause | `permissive` |
| `PySide6_Essentials` | `6.12.1` | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | `weak-copyleft` |
| `pytest` | `9.2.0` | MIT | `permissive` |
| `python-dateutil` | `4.0.0` | BSD-3-Clause | `permissive` |
| `python-docx` | `1.2.0` | MIT | `permissive` |
| `python-pptx` | `1.0.2` | MIT | `permissive` |
| `setuptools` | `84.2.1` | MIT | `permissive` |
| `shiboken6` | `6.12.1` | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | `weak-copyleft` |
| `typing_extensions` | `4.16.0` | PSF-2.0 | `permissive` |
| `tzdata` | `2026.6` | Apache-2.0 | `permissive` |
| `xlsxwriter` | `3.3.7` | BSD-2-Clause | `permissive` |

## External CLI Binaries (Separate Subprocesses)

| Binary | Upstream Project | License | Invocation | Phase 2 Direction | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `pdf2docx` | pdf2docx | Separate installation, including its pymupdf dependency | Optional local command | Use the built-in text and image exporter if absent. | https://github.com/ArtifexSoftware/pdf2docx |
| `ffmpeg / ffprobe` | FFmpeg | LGPL-2.1+ or GPL-2.0+ (depends on build flags) | External subprocess (shell=False) | Bundle documented LGPL-only build or prefer AVFoundation for common codecs. | https://ffmpeg.org/download.html |
| `gs` | Ghostscript | AGPL-3.0-only / Artifex Commercial | External subprocess (shell=False) | Replace default PDF compression with native PDFKit/Quartz; keep Ghostscript optional user-installed. | https://ghostscript.com/releases/gsdnld.html |
| `pandoc` | Pandoc | GPL-2.0-or-later | External subprocess (shell=False) | Keep separate unmodified executable with source offer/notices or optional user install. | https://github.com/jgm/pandoc |
| `pdftoppm / pdftotext` | Poppler | GPL-2.0-only / GPL-3.0-only | External subprocess (shell=False) | Prefer native macOS PDFKit rendering/extraction; keep Poppler optional user-installed. | https://poppler.freedesktop.org/ |
| `soffice` | LibreOffice | MPL-2.0 | External subprocess (shell=False) | Keep optional user-installed external process; never bundle inside DMG. | https://www.libreoffice.org/download/download-libreoffice/ |
| `magick` | ImageMagick | ImageMagick (Apache-2.0 compatible) | External subprocess (shell=False) | Prefer native macOS ImageIO + Pillow; keep ImageMagick optional. | https://github.com/ImageMagick/ImageMagick |
| `7zz` | 7-Zip | LGPL-2.1+ with unRAR restriction | External subprocess (shell=False) | Audit unRAR restriction before bundling; use Python stdlib zipfile/tarfile by default. | https://www.7-zip.org/download.html |

## Lucide and Feather

Vector paths from the Fluxora design.

Lucide. ISC License

Copyright (c) 2026 Lucide Icons and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

- --

The following Lucide icons are derived from the Feather project:

airplay, alert-circle, alert-octagon, alert-triangle, aperture, arrow-down-circle, arrow-down-left, arrow-down-right, arrow-down, arrow-left-circle, arrow-left, arrow-right-circle, arrow-right, arrow-up-circle, arrow-up-left, arrow-up-right, arrow-up, at-sign, calendar, cast, check, chevron-down, chevron-left, chevron-right, chevron-up, chevrons-down, chevrons-left, chevrons-right, chevrons-up, circle, clipboard, clock, code, columns, command, compass, corner-down-left, corner-down-right, corner-left-down, corner-left-up, corner-right-down, corner-right-up, corner-up-left, corner-up-right, crosshair, database, divide-circle, divide-square, dollar-sign, download, external-link, feather, frown, hash, headphones, help-circle, info, italic, key, layout, life-buoy, link-2, link, loader, lock, log-in, log-out, maximize, meh, minimize, minimize-2, minus-circle, minus-square, minus, monitor, moon, more-horizontal, more-vertical, move, music, navigation-2, navigation, octagon, pause-circle, percent, plus-circle, plus-square, plus, power, radio, rss, search, server, share, shopping-bag, sidebar, smartphone, smile, square, table-2, tablet, target, terminal, trash-2, trash, triangle, tv, type, upload, x-circle, x-octagon, x-square, x, zoom-in, zoom-out

The MIT License (MIT) (for the icons listed above)

Copyright (c) 2013-present Cole Bemis

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
