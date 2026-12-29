# Troubleshooting Handbook

Quick, verified fixes for installation, Drag Wheel, optional engines, and conversion issues across macOS, Windows, Android, and Web.

---

## macOS Installation & Gatekeeper

### "Fluxora can't be opened because Apple cannot check it for malicious software"
1. Verify your download checksum against [`SHA256SUMS.txt`](https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt).
2. Right-click `/Applications/Fluxora.app` → click **Open** → click **Open**.
3. Alternatively, clear the quarantine attribute in Terminal:
   ```bash
   xattr -cr /Applications/Fluxora.app
   ```

### "The disk image couldn't be opened"
- Always download **`v1.3.2` or newer** from [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest). Every release starting with `v1.3.1` is mount-verified before upload and checked structurally (`koly` + `hdiutil verify`) by the in-app updater.
- If an incomplete partial download exists in `~/Downloads`, delete it and re-download `Fluxora.dmg`.

---

## Windows Installation & SmartScreen

### "Windows protected your PC" (SmartScreen Notice)
1. Confirm the SHA-256 hash of `Fluxora-Setup-1.3.2-x64.exe` matches `SHA256SUMS.txt`.
2. Click **More info** → **Run anyway**.

### Installer doesn't require Administrator password
Fluxora intentionally installs per-user into `%LOCALAPPDATA%\Programs\Fluxora` so standard corporate or student accounts can install cleanly without UAC prompts.

---

## Drag Wheel Issues

### Drag Wheel does not appear while dragging a file
1. **Confirm Drag Wheel is enabled:** Open the **Menu Bar** (macOS) or **System Tray** (Windows) popover and ensure the Drag Wheel toggle is **Ready** (enabled).
2. **Use the matching OS trigger key while holding the drag:**
   - **macOS:** `Shift` (Convert) · `Command` (Quick Tools) · `Control` (OS Actions)
   - **Windows:** `Alt` (Convert) · `Ctrl` (Quick Tools) · `Shift` (OS Actions)
3. **Update to `v1.3.2`:** Earlier builds could silently skip filenames containing literal `%20` characters or hit a timing race on Windows OLE drops. Update via **Settings → Check for Updates**.
4. **Check Settings → Shortcuts:** Make sure you didn't reassign the trigger keys to a different modifier.

### Wheel stays open after releasing the mouse
That is **Sticky Mode**—triggered intentionally when you release your mouse on the center hub before hovering a petal. Click any petal to run, click outside, or press `Escape` to close.

---

## Missing Optional Local Engines

If a video, audio, or Office conversion says an optional local tool is missing:

1. Open **Fluxora → Settings → Engines**.
2. Install the listed tool locally:
   - **macOS (Homebrew):**
     ```bash
     brew install ffmpeg imagemagick pandoc poppler ghostscript sevenzip
     brew install --cask libreoffice
     ```
   - **Windows (Chocolatey / Winget):**
     ```powershell
     choco install -y ffmpeg imagemagick pandoc poppler ghostscript 7zip libreoffice-fresh
     ```
3. Click **Verify Installed Tools** inside **Settings → Engines**.

---

## Android & iOS / Web App Issues

### Android blocks APK installation
Go to **Settings → Apps → Special app access → Install unknown apps**, allow your browser or Files app, then re-tap `Fluxora-Android-1.3.2.apk`.

### Camera document scanner does not start
- **Android:** Enable **Camera** permission under **Android Settings → Apps → Fluxora → Permissions**.
- **Safari (iPhone/iPad):** Confirm camera access is allowed for `fluxora.live` in **Settings → Safari → Camera**, or tap **Photos** to import an existing photo of your document.

### Web App shows an older version
Pull down to refresh on the Home screen while connected to the internet, or reload `https://fluxora.live/app` to update the offline Service Worker cache.

---

Still stuck? Open a [Bug Report](https://github.com/SahilMore06/Fluxora/issues/new?template=bug_report.yml) or [Conversion Failure Report](https://github.com/SahilMore06/Fluxora/issues/new?template=conversion_failure.yml) (remember never to attach confidential files).
