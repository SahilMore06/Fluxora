# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.2.x` | Yes (macOS 13+ & Windows 10/11 x64) |
| `1.1.x` | Upgrade to `1.2.x` |
| `1.0.x` | Upgrade to `1.2.x` |

## Security Model

Fluxora is engineered for local execution on macOS and Windows:

- **Offline File Processing:** Conversions, previews, and Quick Tools run strictly locally with zero file uploads, telemetry beacons, crash uploads, or analytics SDKs.
- **Hardened Optional Update Checks:** Automatic update checks use HTTPS-only GitHub Releases host allowlists and cryptographically verify downloaded macOS (`.dmg`) and Windows (`.exe`/`.zip`) packages against `SHA256SUMS.txt` before opening.
- **Safe Local Execution:** Optional external CLI engines execute strictly with structured argument lists (no shell interpolation).
- **Non-Destructive Defaults:** Source files stay untouched and existing targets append numeric increments (`name (1).ext`) unless overwrite or delete-after-success is explicitly switched on in Settings.

## Reporting a Vulnerability

If you discover a security bug, please report it privately through [GitHub Security Advisories](https://github.com/SahilMore06/Fluxora/security/advisories/new) instead of opening a public issue with exploit details.
