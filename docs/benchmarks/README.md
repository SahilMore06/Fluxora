# Verified Local Benchmarks (Fluxora v1.3.2)

All measurements below were executed **100% locally offline** on Apple Silicon macOS with **Fluxora v1.3.2** using real full-resolution photographic images, a multi-photo ZIP handoff archive containing macOS metadata junk (`__MACOSX` / `.DS_Store`), and a multi-page photo-backed PDF—zero cloud uploads, zero network requests.

| Real-World Offline Task | Before | After | Size Saved | Elapsed Time |
| :--- | :---: | :---: | :---: | :---: |
| **Batch 15 Photos (1920×1280 PNG → WebP, Q84)** | 36.6 MB | 3.2 MB | **-91.2%** | **2.12 s** |
| **ZIP Smart Shrink (12 Photos + Logs + OS Junk)** | 29.3 MB | 10.3 MB | **-65.0%** | **15.02 s** |
| **6-Page Photo PDF Compress (`/ebook`)** | 1.5 MB | 1.5 MB | **--0.1%** | **0.12 s** |
| **6-Page PDF Permanent Offline Redaction + Metadata Scrub** | 1.5 MB | Redacted PDF | Metadata stripped | **0.05 s** |

---

## 30-Second Flagship Walkthrough

![Fluxora v1.3.2 30-second product demo showing Drag Wheel, 36 Tools, Mobile PWA, and real offline benchmarks](../assets/fluxora_30s_demo.webp)

---

**Try Fluxora locally:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app)
