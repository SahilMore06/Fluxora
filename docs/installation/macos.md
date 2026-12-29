# Install Fluxora on macOS

**Minimum Requirements:** macOS 13 (Ventura) or later · Apple Silicon (M1/M2/M3/M4) or Intel Mac.

---

## Option 1: Disk Image Installer (Recommended)

1. Download **[Fluxora.dmg](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.dmg)** from [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest).
2. *(Optional but recommended)* Verify the SHA-256 checksum against [`SHA256SUMS.txt`](https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt):
   ```bash
   shasum -a 256 ~/Downloads/Fluxora.dmg
   ```
3. Double-click `Fluxora.dmg` and drag **Fluxora.app** onto the **Applications** shortcut.
4. Eject the `Fluxora` disk image from Finder and open **Fluxora** from `/Applications`.

## Option 2: Standalone ZIP Archive

1. Download **[Fluxora.app.zip](https://github.com/SahilMore06/Fluxora/releases/latest/download/Fluxora.app.zip)**.
2. Double-click to extract `Fluxora.app`, then move it into `/Applications`.

---

## First Launch & macOS Gatekeeper

Because direct GitHub downloads carry macOS quarantine metadata, Gatekeeper may prompt on first launch:

- **Method A (Finder):** Right-click `Fluxora.app` in `/Applications`, choose **Open**, then click **Open** in the dialog.
- **Method B (System Settings):** Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to Fluxora.
- **Method C (Terminal):**
  ```bash
  xattr -cr /Applications/Fluxora.app
  open /Applications/Fluxora.app
  ```

On first launch, review and accept the offline [Privacy Policy](../../PRIVACY.md) and [Terms](../../TERMS.md).

---

## Optional Local Engines (Extended Formats)

Core image, PDF, archive, and subtitle tools work immediately. To enable full audio/video transcoding, vector rendering, OCR, and Office conversions locally, install optional Homebrew tools:

```bash
brew install ffmpeg imagemagick pandoc poppler ghostscript sevenzip
brew install --cask libreoffice
```

Then open **Fluxora → Settings → Engines → Verify Installed Tools** to confirm detection.

---

## Drag Wheel & Menu Bar Setup

- Fluxora runs cleanly in the macOS **Menu Bar** so you can trigger the **Drag Wheel** anytime from Finder without keeping a window open.
- Drag any file in Finder and tap `Shift` (Convert), `Command` (Quick Tools), or `Control` (OS Actions).
- Toggle **Launch at login** or **Menu bar only** anytime in **Settings → General**.

---

## Uninstall

1. Quit Fluxora from the Menu Bar.
2. Move `/Applications/Fluxora.app` to the Trash.
3. *(Optional)* Remove saved preferences: `rm -f ~/Library/Preferences/com.fluxora.Fluxora.plist` and `rm -rf ~/Library/Logs/Fluxora`.

Need help? Check the [Troubleshooting Handbook](../troubleshooting/README.md) or [Download Center](../downloads/README.md).
