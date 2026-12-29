# Privacy Policy

Fluxora runs file conversions strictly offline on your Mac. Your files never leave your machine.

## Data collection and network scope

- Fluxora makes zero network requests for file conversions, previews, telemetry, crash reports, or usage analytics.
- Fluxora does not set cookies, collect device or user identifiers, require an account, or transmit file names, file contents, or conversion history to any server.
- **Optional automatic update checks** (enabled by default and toggleable off anytime in **Settings → General → Software updates**) send read-only HTTPS requests exclusively to official GitHub Releases endpoints for `SahilMore06/Fluxora` to notify you when a newer version is available. When you download an update, Fluxora saves `Fluxora.dmg` to `~/Downloads` and verifies its SHA-256 digest against `SHA256SUMS.txt` before opening the installer.

## Local storage on macOS

- Preferences (theme mode, accent preset, workspace layout, trigger keys, menu-bar mode, output folder, overwrite preference, update check preferences, and legal acceptance) are stored locally in standard macOS user preferences.
- Optional **Launch at Login** creates a local user LaunchAgent at `~/Library/LaunchAgents/com.fluxora.app.plist` and removes it when turned off.
- Converted files are saved beside each source file by default (or to your chosen local output folder) with numeric suffixes (`name (1).ext`) unless overwrite mode is explicitly turned on.

## Finder Drag Wheel

When enabled, the Finder Drag Wheel checks active macOS drag state and dragged file URLs strictly while a file drag or floating overlay is active. Fluxora does not log keystrokes, record typing, inspect passwords, or capture screen contents.
