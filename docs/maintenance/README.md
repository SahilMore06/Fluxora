# Public Repository Maintenance Strategy

This guide defines the ongoing quality and maintenance standards for the public **Fluxora** distribution and documentation repository (`SahilMore06/Fluxora`).

---

## Core Maintenance Principles

1. **Proprietary Boundary First:** Never commit application source code, private configs, credentials, or build artifacts to this public repository. Every commit is explicitly staged and scanned before pushing.
2. **Real Changes Only:** Update documentation, changelogs, compatibility tables, and screenshots only when verified product updates, user feedback, or fixes exist—never generate empty or automated filler commits.
3. **Single Source of Truth for Releases:** Every download link and checksum reference in `README.md`, `CHANGELOG.md`, and `docs/downloads/README.md` must match the live latest release on [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest).

---

## Per-Release Verification Checklist

Whenever a new version of Fluxora publishes:

- [ ] Confirm all release assets (`Fluxora.dmg`, `Fluxora.app.zip`, `Fluxora-Setup-<ver>-x64.exe`, `Fluxora-Windows-x64.zip`, `Fluxora-Android-<ver>.apk`, `SHA256SUMS.txt`) return HTTP 200 with verified sizes and hashes.
- [ ] Update versioned asset links in `README.md`, `docs/downloads/README.md`, `docs/installation/windows.md`, `docs/installation/android.md`, and `FAQ.md`.
- [ ] Add a concise, accurate entry to `CHANGELOG.md`.
- [ ] Re-verify supported format counts and tool documentation if new conversion pairs or tools shipped.
- [ ] Refresh screenshots if visible UI changed meaningfully.

---

## Periodic Quality Audits (Monthly / Quarterly)

| Check | Goal |
| :--- | :--- |
| **Broken Link Audit** | Verify all internal relative Markdown links and external `fluxora.live` / GitHub Releases URLs resolve cleanly. |
| **Markdown & Rendering Check** | Inspect `README.md` and key guides on desktop, mobile, Light Mode, and Dark Mode while signed out. |
| **License & Legal Integrity** | Confirm `LICENSE`, `COPYRIGHT.md`, `NOTICE`, `TERMS.md`, `PRIVACY.md`, `SECURITY.md`, and `THIRD_PARTY_NOTICES.md` remain intact and up to date. |
| **Issue Triage** | Label incoming bug, conversion, format, and installation reports promptly; fold recurring answers into `FAQ.md` and `docs/troubleshooting/README.md`. |
| **Security & Leak Review** | Audit public files and issue attachments to ensure no proprietary code or user-submitted sensitive data appears publicly. |
