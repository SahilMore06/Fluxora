# Privacy Policy

Fluxora runs conversions strictly offline on your Mac. Your files never leave your machine.

## Data collection and network scope

- Fluxora makes zero network requests for file conversions, previews, telemetry, crash reports, or usage analytics.
- Fluxora does not set cookies, collect device or user identifiers, or transmit file names, file contents, or conversion history to any server.
- **Optional automatic update checks** (enabled by default and toggleable off in **Settings → General → Software updates**) send read-only HTTPS GET requests exclusively to allowlisted GitHub Releases endpoints (`api.github.com/repos/SahilMore06/Fluxora/releases/latest` and official GitHub release asset hosts) to check whether a newer Fluxora version is available. When you choose to download an update, Fluxora saves the DMG to `~/Downloads` and verifies its SHA-256 digest against `SHA256SUMS.txt` before opening the installer.

## Local storage on macOS

- Preferences (theme mode, accent preset, workspace layout, modifier trigger keys, menu-bar mode, output directory, overwrite flag, delete-original option, update check preferences, and legal acceptance) are saved locally in macOS `QSettings` (`Fluxora` / `Fluxora`).
- Optional `Launch at Login` writes a user LaunchAgent plist at `~/Library/LaunchAgents/com.fluxora.app.plist` and removes it when switched off.
- Converted files are saved beside each source file by default (or to your chosen local output directory) with numeric suffixes (`name (1).ext`) unless overwrite mode is enabled.

## Finder Drag Wheel

When enabled, `MacDragMonitor` queries macOS Quartz input state (`CGEventSourceButtonState`, `CGEventSourceFlagsState`, and `CGEventSourceKeyState` for Escape/Return/arrow wheel navigation) together with `NSEvent.mouseLocation` and `NSDragPboard` file URLs only while a file drag or wheel overlay is active. It does not install an input event tap, log keystrokes, or record typing, passwords, or screen contents. Permission behavior on clean macOS accounts is tracked in [docs/TRADEMARK_AND_PERMISSIONS_CHECK.md](docs/TRADEMARK_AND_PERMISSIONS_CHECK.md).
