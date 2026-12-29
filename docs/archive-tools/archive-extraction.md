# Convert & Repack Archives Offline (ZIP, TAR, TGZ, GZ, RAR)

Convert between `.zip`, `.tar`, `.tgz`, `.gz`, and extract `.rar` archives into standard `.zip` or `.tar` packages locally.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.zip`, `.tar`, `.tgz`, `.gz`, or `.rar` archives |
| **Expected Output** | `.zip`, `.tar`, or `.gz` archives (12 verified archive pairs) |
| **Optional Dependencies** | Built-in for ZIP/TAR/GZ; local `7zz` (7-Zip) required for `.rar` extraction |

## Step-by-Step Instructions

1. Drop `.rar`, `.tar`, `.tgz`, or `.gz` archives into Fluxora's **Convert** tab.
2. Pick **ZIP** (or **TAR** / **GZ**) as the output format.
3. Click **Convert**.

## CLI Command

```bash
fluxora bundle.rar --to zip
fluxora backup.tar --to zip
```

## Troubleshooting

- **`.rar` extraction reports missing `7zz`:** Install 7-Zip (`brew install sevenzip` on macOS or `winget install 7zip.7zip` on Windows) and verify in **Settings → Engines**.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
