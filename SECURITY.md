# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.1.x` | Yes |
| `1.0.x` | Security fixes applied on `1.1.x` |

## Security Model

Fluxora is engineered for private, local-only execution on macOS:

- **Offline Execution:** Zero outbound network calls, update checks, telemetry beacons, or analytics collectors.
- **Safe Process Isolation:** External local converters run strictly via structured argument arrays without shell command interpolation.
- **Minimal Input Scope:** Finder drag detection activates only during active file drags and never logs keystrokes or captures screen contents.
- **Non-Destructive Defaults:** Source files stay untouched and existing targets append numeric increments (`name (1).ext`) unless overwrite or delete-after-success is explicitly enabled in Settings.
- **Verifiable Releases:** Official macOS builds ship with `SHA256SUMS.txt` on [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest).

## Reporting a Vulnerability

If you discover a security vulnerability in Fluxora, please report it privately through [GitHub Security Advisories](https://github.com/SahilMore06/Fluxora/security/advisories/new) instead of opening a public issue. Include clear reproduction steps and the affected Fluxora version.
