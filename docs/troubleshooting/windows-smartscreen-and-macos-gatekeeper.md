# First-Launch Verification: macOS Gatekeeper & Windows SmartScreen

Every official Fluxora installer is built cleanly in CI and published with verifiable `SHA256SUMS.txt` digests on [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest). Because independent desktop builds may trigger first-launch OS warnings before commercial EV code-signing reputation accrues, follow these verified steps:

## Step 1 — Verify the Official SHA-256 Checksum First
Download [`SHA256SUMS.txt`](https://github.com/SahilMore06/Fluxora/releases/latest/download/SHA256SUMS.txt) from the same release and compare your downloaded file hash:

```bash
# macOS Terminal
shasum -a 256 ~/Downloads/Fluxora.dmg
```
```powershell
# Windows PowerShell
Get-FileHash "$env:USERPROFILE\Downloads\Fluxora-Setup-1.3.2-x64.exe" -Algorithm SHA256
```

## Step 2 — macOS Gatekeeper First Launch
1. Open `Fluxora.dmg` and drag **Fluxora.app** into **Applications**.
2. If macOS displays *"Fluxora cannot be opened because the developer cannot be verified"*, open **System Settings -> Privacy & Security**, scroll to **Security**, and click **Open Anyway** (or right-click `Fluxora.app` in Applications -> **Open**).

## Step 3 — Windows Defender SmartScreen First Launch
1. Run `Fluxora-Setup-1.3.2-x64.exe` (per-user installer — no administrator UAC elevation required).
2. If Windows shows *"Windows protected your PC"*, click **More info**, confirm the filename matches your SHA-256 verified download, and click **Run anyway**.

> Never bypass warnings on installers downloaded outside `https://github.com/SahilMore06/Fluxora/releases` or `https://fluxora.live/#download`.
