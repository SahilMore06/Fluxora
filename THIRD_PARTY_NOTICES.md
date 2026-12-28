# Third-Party Software Notices

Fluxora is proprietary software (see [LICENSE](LICENSE)) that interoperates with open-source libraries and optional local command-line tools installed on macOS. Each third-party project remains governed by its own respective license.

## Key Runtime & UI Frameworks

| Component | License | Upstream Project |
| :--- | :--- | :--- |
| **Qt / PySide6** | LGPL-3.0-only | https://www.qt.io/licensing/ |
| **Pillow** | MIT-CMU | https://python-pillow.org/ |
| **pillow-heif / libheif** | BSD-3-Clause / LGPL-3.0 | https://github.com/bigcat88/pillow_heif |
| **pypdf** | BSD-3-Clause | https://github.com/py-pdf/pypdf |
| **PyObjC** | MIT | https://pyobjc.readthedocs.io/ |

## Optional External Local CLI Tools (Separate Processes)

When installed locally on your Mac (e.g., via Homebrew), Fluxora invokes these unmodified tools strictly as separate local subprocesses:

| Binary | Upstream Project | License | Source |
| :--- | :--- | :--- | :--- |
| `ffmpeg / ffprobe` | FFmpeg | LGPL-2.1+ / GPL-2.0+ | https://ffmpeg.org/download.html |
| `magick` | ImageMagick | ImageMagick License | https://github.com/ImageMagick/ImageMagick |
| `pandoc` | Pandoc | GPL-2.0-or-later | https://github.com/jgm/pandoc |
| `pdftoppm / pdftotext` | Poppler | GPL-2.0 / GPL-3.0 | https://poppler.freedesktop.org/ |
| `gs` | Ghostscript | AGPL-3.0 / Commercial | https://ghostscript.com/releases/gsdnld.html |
| `soffice` | LibreOffice | MPL-2.0 | https://www.libreoffice.org/download/download-libreoffice/ |
| `7zz` | 7-Zip | LGPL-2.1+ | https://www.7-zip.org/download.html |

> **Compliance Note:** For full license audit details or written source offers for any LGPL components linked dynamically inside Fluxora builds, please contact us via [GitHub Issues](https://github.com/SahilMore06/Fluxora/issues) or [fluxora.live](https://fluxora.live/).
