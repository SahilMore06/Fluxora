# Privacy Policy

Fluxora runs conversions strictly offline on your Mac or Windows PC. Your files never leave your machine.

## Data collection and network scope

- Fluxora makes zero network requests for file conversions, previews, telemetry, crash reports, or usage analytics.
- Fluxora does not set cookies, collect device or user identifiers, or transmit file names, file contents, or conversion history to any server.
- **Optional automatic update checks** (enabled by default and toggleable off in **Settings → General → Software updates**) send read-only HTTPS GET requests exclusively to official GitHub Releases endpoints to notify you when a newer Fluxora version is available. When you choose to download an update, Fluxora verifies its SHA-256 digest against `SHA256SUMS.txt` before opening the installer.

## Local storage on macOS and Windows

- Preferences (theme mode, accent preset, workspace layout, shortcut keys, menu-bar/system-tray mode, output directory, safety options, update preferences, and legal acceptance) are saved locally on your device.
- Optional **Launch at Login** registers Fluxora strictly for your user account and removes that entry when switched off. Optional Windows Explorer right-click menu registration applies strictly to your current user profile.
- Converted files are saved beside each source file by default (or to your chosen local output folder) with numeric suffixes (`name (1).ext`) unless overwrite mode is enabled.

## Finder & Explorer Drag Wheel

- **macOS:** Reads local drag state only while a file drag or wheel overlay is active; never logs keystrokes, passwords, or screen contents.
- **Windows:** Detects drag triggers without installing global keyboard hooks and receives dropped file paths strictly through standard Windows OLE drag-and-drop into the Fluxora overlay.
