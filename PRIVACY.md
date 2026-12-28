# Privacy Policy

Fluxora runs completely offline on your Mac. Your files never leave your machine.

## Data Collection

- Fluxora makes zero network requests for conversions, update checks, telemetry, crash reports, or usage analytics.
- Fluxora does not set cookies, collect device identifiers, require an account, or transmit file names, file contents, or conversion history to any server.

## Local Storage on macOS

- Preferences (theme mode, accent color, trigger preferences, menu-bar mode, output directory, overwrite flag, and delete-original option) are stored strictly locally in standard macOS user preferences.
- Optional **Launch at Login** registers a local user LaunchAgent (`~/Library/LaunchAgents/com.fluxora.app.plist`) and removes it when toggled off.
- Converted files are saved beside each source file by default (or to your chosen local output directory) with incremental numeric suffixes (`name (1).ext`) unless overwrite mode is explicitly enabled.

## Finder Drag Overlay

When enabled, Fluxora checks local macOS drag state and active Finder drag URLs strictly while a file drag or floating overlay is active. It does not log keystrokes, record typing or passwords, capture screen contents, or transmit input events anywhere.
