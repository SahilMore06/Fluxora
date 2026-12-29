# Install Fluxora on Windows 10 & Windows 11 (x64)

**Minimum Requirements:** Windows 10 (64-bit) or Windows 11 (64-bit). No Administrator privileges required.

---

## Option 1: Per-User Setup Wizard (Recommended)

1. Download **[Fluxora-Setup-1.3.2-x64.exe](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora-Setup-1.3.2-x64.exe)** from [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest).
2. *(Optional)* Verify SHA-256 in PowerShell against [`SHA256SUMS.txt`](https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt):
   ```powershell
   Get-FileHash $HOME\Downloads\Fluxora-Setup-1.3.2-x64.exe -Algorithm SHA256
   ```
3. Run the installer. Fluxora installs cleanly per-user under `%LOCALAPPDATA%\Programs\Fluxora` without requiring UAC Admin elevation.
4. During setup, choose whether to enable:
   - **Desktop shortcut**
   - **"Convert with Fluxora"** Windows Explorer right-click menu
   - **Start Fluxora minimized in System Tray** at login

## Option 2: Portable ZIP Package

1. Download **[Fluxora-Windows-x64.zip](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora-Windows-x64.zip)**.
2. Right-click the ZIP → **Extract All…** to any writable folder (for example, `C:\Tools\Fluxora`).
3. Launch `Fluxora.exe` for the desktop GUI or `fluxora-cli.exe` for terminal automation.

---

## First Launch & Microsoft Defender SmartScreen

For newly published direct-download installers, Microsoft Defender SmartScreen may display a blue *"Windows protected your PC"* notice before the release builds signing reputation:

1. Verify your download matches the official hash in [`SHA256SUMS.txt`](https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt).
2. In the SmartScreen prompt, click **More info**, then click **Run anyway**.

On first launch, review and accept the offline [Privacy Policy](../../PRIVACY.md) and [Terms](../../TERMS.md).

---

## Optional Local Engines (Extended Formats)

Core image, PDF, ZIP, and subtitle operations work immediately out of the box. To unlock full video/audio transcoding and Office document conversions offline, install optional local tools via **Winget** or **Chocolatey**:

**Using Chocolatey:**
```powershell
choco install -y ffmpeg imagemagick pandoc poppler ghostscript 7zip libreoffice-fresh
```

**Or using Winget:**
```powershell
winget install Gyan.FFmpeg
winget install ImageMagick.ImageMagick
winget install JohnMacFarlane.Pandoc
winget install TheDocumentFoundation.LibreOffice
winget install 7zip.7zip
```

Then open **Fluxora → Settings → Engines → Verify Installed Tools**.

---

## Explorer Drag Wheel & Right-Click Menu

- Drag any file or folder in **File Explorer** and tap `Alt` (Convert), `Ctrl` (Quick Tools), or `Shift` (OS Actions) to open the radial wheel at your cursor.
- You can also right-click any file in Explorer and choose **Convert with Fluxora** (toggleable anytime under **Settings → General**).

---

## Uninstall

- **Setup Installer:** Open **Windows Settings → Apps → Installed apps → Fluxora → Uninstall**.
- **Portable ZIP:** Close Fluxora from the System Tray and delete the extracted folder.

Need help? See the [Troubleshooting Handbook](../troubleshooting/README.md).
