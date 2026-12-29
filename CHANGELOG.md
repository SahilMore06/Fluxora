# Changelog

All notable official releases of **Fluxora** are documented here. Download verified macOS, Windows, and Android binaries from [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest) or [fluxora.live](https://fluxora.live/).

## [1.3.2] - 2026-12-29

### Fixed & Improved
- **Cross-Platform Drag Wheel Reliability (macOS & Windows 10/11):**
  - Preserved literal `%20` and `%` sequences in local filenames so dragged files never fail path validation.
  - Fixed macOS `NSFilenamesPboardType` reading for PyObjC array objects and added `file:///.file/id=...` file-reference URL resolution.
  - Added immediate ready-state petals on Windows before Explorer OLE drag entry, deferred mouse-release handling to avoid premature cancellation before `dropEvent`, and re-enforced non-activating topmost Win32 overlay styles.
  - Fixed multi-monitor negative coordinate handling and unified canonical modifier aliases (`Shift`, `Command`/`Cmd`, `Control`/`Ctrl`, `Option`/`Alt`).
- **End-to-End Release Integrity:** Every macOS DMG/ZIP, Windows Setup EXE/Portable ZIP, and Android APK passed pre-upload structural, signature, and mount/launch checks plus live CDN re-verification.

## [1.3.1] - 2026-12-29

### Added
- **36 Offline Desktop Tools:** Complete offline PDF Power Suite across Organize, Optimize, Convert To/From PDF, Edit, Security, and Offline Intelligence, plus **Video Size Reducer** (presets and exact Target MB cap) and **ZIP Size Reducer** (Smart Shrink for 200 MB+ archives and Lossless Level 9 mode).
- **Refined Tools Interface:** Single-row filter bar, concise descriptions, and responsive hover states across desktop, mobile, and web.
- **Hardened Installer Verification:** Built-in auto-updater verifies both `SHA256SUMS.txt` digests and binary installer structure (`koly`/`hdiutil` on macOS, PE headers on Windows, archive integrity on ZIP) before opening any update.

## [1.2.1] - 2026-12-29

### Added & Improved
- **Cross-Platform Release Sync:** Unified update manifest across macOS, Windows, Android APK, and the offline Web App (`fluxora.live/app`), with a rate-limit-free GitHub fallback.
- **Mobile Document Scanner & Pull-to-Refresh:** Faster document capture with Magic, B&W, and Color filters, plus pull-to-refresh update detection on Web/PWA and Android.
- **Windows Installer Visual Polish:** Updated high-DPI Inno Setup wizard artwork and streamlined dependency detection.

## [1.2.0] - 2026-12-29

### Added
- **Windows 10 & Windows 11 (x64) Support:** Native per-user Windows Setup installer (`no admin required`), portable ZIP with `fluxora-cli.exe`, Windows Explorer Drag Wheel (zero global keyboard hooks), dark/light titlebar sync, System Tray popover, optional `"Convert with Fluxora"` Explorer right-click menu, and Launch at Login.
- **Liquid Glass Workspace Redesign:** Responsive `Glass`, `Studio`, and `Compact` layouts with live file inspector, interactive before/after split comparison with 2.5× loupe, and full keyboard navigation.
- **Automatic Verified Update Notifications:** Checks public GitHub Releases on launch with SHA-256 verification against `SHA256SUMS.txt`, Skip / Remind Later options, and a Settings opt-out toggle.
- **Android Direct Offline APK & Offline Web App:** Added touch-optimized mobile interface with local browser storage and document scanning.

## [1.1.1] - 2026-11-14

- Rebranded official releases and website to **Fluxora** (`fluxora.live`) with drag-to-Applications macOS DMG installer.

## [1.1.0] - 2026-11-14

- Added Light and Dark WCAG AA themes, four accent presets, menu-bar status popover, and bundled offline legal consent flow.

## [1.0.0] - 2026-10-19

- Initial release with 266 offline conversion pairs across 9 categories, batch conversion studio, Quick Tools, and radial Drag Wheel.
