# Terms and Conditions

Last updated: December 2026

By installing or using **Fluxora** on macOS or Windows, you agree to the terms below alongside the [Fluxora Proprietary Software License](LICENSE), [Copyright Notice](COPYRIGHT.md), and the [Privacy Policy](PRIVACY.md).

## 1. Proprietary Software License & Copyright

Fluxora is proprietary software licensed free of charge for personal and internal commercial end-user use (Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved.). Copying, cloning, decompiling, rebranding, or redistributing Fluxora or its assets without written authorization is strictly prohibited.

## 2. Local File Processing and Optional Updates

All conversions, compression, media trimming, document exports, and metadata removal happen locally on your Mac or Windows PC. Fluxora does not host cloud conversion servers, require an account, or send your files off your device. Optional automatic update checks (which can be disabled in **Settings → General → Software updates**) query public GitHub Releases metadata and verify downloaded installers against `SHA256SUMS.txt` before opening.

## 3. File Safety and Backups

- By default, Fluxora keeps source files untouched and writes new outputs beside each source using numeric suffixes (`name (1).ext`).
- Turning on **Overwrite Existing Output Files** or **Delete Original After Success** in Settings permanently modifies or removes files after conversion. You are responsible for keeping backups of critical files before enabling destructive options.

## 4. macOS & Windows System Integrations

- On macOS, when **Finder wheel** is on, Fluxora queries macOS Quartz `CGEventSource` state APIs (`CGEventSourceButtonState`, `CGEventSourceFlagsState`, `CGEventSourceKeyState`) and reads `NSDragPboard` URLs only while a drag is in progress. Enabling **Launch at Login** writes `~/Library/LaunchAgents/com.fluxora.app.plist`.
- On Windows, when **Explorer wheel** is on, Fluxora polls Win32 `GetAsyncKeyState` without installing global `SetWindowsHookEx` hooks and receives dragged file paths via standard OLE drag-and-drop. Enabling **Launch at Login** writes under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`; enabling **Explorer right-click menu** writes under `HKCU\Software\Classes\*\shell\Fluxora`.

## 5. Third-Party Conversion Tools

Fluxora invokes local open-source command-line engines when installed on your device (such as `ffmpeg`, `magick`, `pandoc`, `pdftoppm`, `gs`, `7zz`/`7z`, and LibreOffice). Each third-party binary remains governed by its own license (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).

## 6. No Warranty and Limitation of Liability

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY ARISING FROM THE USE OF THE SOFTWARE.
