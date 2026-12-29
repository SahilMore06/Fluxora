# Download & Verification Center

Always download **Fluxora** exclusively from official channels:

- **GitHub Releases (Latest):** [https://github.com/SahilMore06/Fluxora/releases/latest](https://github.com/SahilMore06/Fluxora/releases/latest)
- **Official Download Page:** [https://fluxora.live/#download](https://fluxora.live/#download)
- **Official Web App (Browser & iPhone/iPad):** [https://fluxora.live/app](https://fluxora.live/app)

---

## Current Release: Fluxora v1.3.2

| Platform | Package | Size | Direct Download | Install Guide |
| :--- | :--- | :---: | :--- | :--- |
| **macOS 13+ (Apple Silicon & Intel)** | `Fluxora.dmg` | 59.0 MB | [Download `Fluxora.dmg`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.dmg) | [macOS Guide](../installation/macos.md) |
| **macOS 13+ (Portable App Bundle)** | `Fluxora.app.zip` | 57.0 MB | [Download `Fluxora.app.zip`](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.app.zip) | [macOS Guide](../installation/macos.md) |
| **Windows 10 / 11 (x64 Setup)** | `Fluxora-Setup-1.3.2-x64.exe` | 55.2 MB | [Download Windows Setup](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora-Setup-1.3.2-x64.exe) | [Windows Guide](../installation/windows.md) |
| **Windows 10 / 11 (x64 Portable)** | `Fluxora-Windows-x64.zip` | 93.2 MB | [Download Windows ZIP](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora-Windows-x64.zip) | [Windows Guide](../installation/windows.md) |
| **Android 8.0+ (Direct APK)** | `Fluxora-Android-1.3.2.apk` | 3.6 MB | [Download Android APK](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora-Android-1.3.2.apk) | [Android Guide](../installation/android.md) |
| **iPhone & iPad (Safari PWA)** | Offline Web App | — | [Open `fluxora.live/app`](https://fluxora.live/app) | [iOS & Web Guide](../installation/ios-and-web.md) |
| **Checksums (All Packages)** | `SHA256SUMS.txt` | — | [Download `SHA256SUMS.txt`](https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt) | See below |

---

## Verify SHA-256 Checksums

Every official Fluxora release passes automated structural, signature, and launch verification before upload and includes `SHA256SUMS.txt`.

### macOS (Terminal)

```bash
cd ~/Downloads
curl -fsSLO https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt
shasum -a 256 Fluxora.dmg
grep "Fluxora.dmg" SHA256SUMS.txt
```

Confirm both 64-character SHA-256 strings match identically before opening the disk image.

### Windows (PowerShell)

```powershell
cd $HOME\Downloads
Invoke-WebRequest -Uri "https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt" -OutFile "SHA256SUMS.txt"
Get-FileHash .\Fluxora-Setup-1.3.2-x64.exe -Algorithm SHA256
Select-String -Path .\SHA256SUMS.txt -Pattern "Fluxora-Setup-1.3.2-x64.exe"
```

### Android

Compare the SHA-256 hash of `Fluxora-Android-1.3.2.apk` against `SHA256SUMS.txt` on desktop or with any local checksum utility before sideloading.

---

## Automatic In-App Updates

Desktop builds check public GitHub Releases automatically (toggleable in **Settings → General**) and verify both the `SHA256SUMS.txt` digest and installer structure (`koly` + `hdiutil` on macOS, PE headers on Windows) before opening a downloaded update. On Android and Web/PWA, pull down to refresh or open **Settings** to check for the latest release.
