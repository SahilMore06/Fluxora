# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.2.x` | Yes |
| `1.1.x` | Security fixes applied on `1.2.x` |
| `1.0.x` | Upgrade to `1.2.x` |

## Security Model

Fluxora is built for local execution on macOS:

- **Offline File Processing**: Conversions, previews, and tools run strictly locally with zero file uploads, telemetry beacons, crash uploads, or analytics SDKs.
- **Hardened Optional Update Checks**: Outbound HTTPS imports are isolated to a single audited module (`filetool/core/updater.py`), enforced in CI by AST checks (`tests/test_compliance.py`). Update requests and redirects are restricted to an explicit HTTPS-only GitHub Releases host allowlist, and downloaded `.dmg` installers are cryptographically verified against `SHA256SUMS.txt` before opening. Automatic checks can be turned off in **Settings → General → Software updates**.
- **No Shell Interpolation**: External CLI engines (`ffmpeg`, `magick`, `pandoc`, `pdftoppm`, `gs`, `soffice`, `7zz`) execute strictly with argument lists (`shell=False`).
- **Local Drag State Detection**: `MacDragMonitor` queries Quartz `CGEventSource` state APIs (`CGEventSourceButtonState`, `CGEventSourceFlagsState`, `CGEventSourceKeyState`) and `NSDragPboard` change counts only during drags without logging keystrokes or screen contents.
- **Non-Destructive Defaults**: Source files stay untouched and existing targets append numeric increments (`name (1).ext`) unless overwrite or delete-after-success is explicitly switched on in Settings.

## Reporting a Vulnerability

If you discover a security bug or unsafe subprocess handling, please report it privately through [GitHub Security Advisories](https://github.com/SahilMore06/Fluxora/security/advisories/new) instead of opening a public issue with exploit details. Include steps to reproduce and affected versions.
