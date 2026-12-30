# Shrink Large ZIP Archives (200 MB+) Offline

Standard ZIP tools barely reduce archives filled with PNGs, JPEGs, and macOS/Windows system junk. Fluxora's **Reduce ZIP Size** tool combines smart embedded-media optimization with DEFLATE Level 9 recompression and automatic junk stripping.

## Verified Local Benchmark (v1.3.2)
- **Input:** `29.3 MB` archive containing 12 full-resolution studio PNGs, logs, and `__MACOSX` / `.DS_Store` junk.
- **Output:** `10.3 MB` (**-65.0% smaller**) in **15.02 s** completely offline.

## Modes
- **Smart Mode (Recommended):** Optimizes embedded images/media inside the archive, strips `__MACOSX`, `.DS_Store`, and `Thumbs.db` clutter, and re-packs at DEFLATE Level 9.
- **Lossless Max Mode:** Strips OS junk and re-packs every entry at maximum lossless compression without altering image pixels.

## Step-by-Step Instructions
1. Open **Fluxora -> Tools -> Reduce ZIP Size**.
2. Drop any `.zip` archive (supports large 200 MB+ bundles).
3. Select **Smart** or **Lossless** mode and click **Reduce ZIP**.

> **Download Fluxora:** [GitHub Releases](https://github.com/SahilMore06/Fluxora#download)
