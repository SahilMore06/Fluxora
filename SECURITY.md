# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.2.x` | Yes |
| `1.1.x` | Upgrade to `1.2.x` |
| `1.0.x` | Upgrade to `1.2.x` |

## Security Model

Fluxora is engineered for private, local execution on macOS:

- **Offline File Processing:** Conversions, previews, and Quick Tools execute locally on your Mac with zero file uploads, telemetry beacons, crash uploads, or analytics SDKs.
- **Verified Optional Updates:** Automatic update checks use HTTPS exclusively against allowlisted GitHub Releases endpoints for `SahilMore06/Fluxora` and cryptographically verify downloaded `.dmg` installers against `SHA256SUMS.txt` before opening. Automatic checks can be turned off in **Settings → General → Software updates**.
- **Safe Local Tool Execution:** Optional local command-line tools (`ffmpeg`, `magick`, `pandoc`, `pdftoppm`, `gs`, `soffice`, `7zz`) run strictly with structured argument lists without shell command interpolation.
- **Minimal macOS Drag Scope:** Active drag detection checks Finder drag state only during active drags without logging keystrokes, passwords, or screen contents.
- **Non-Destructive Defaults:** Source files stay untouched and existing targets append numeric increments (`name (1).ext`) unless overwrite or delete-after-success is explicitly switched on in Settings.

## Reporting a Vulnerability

If you discover a security bug, please report it privately through [GitHub Security Advisories](https://github.com/SahilMore06/Fluxora/security/advisories/new) instead of opening a public issue with exploit details. Include steps to reproduce and affected versions.
