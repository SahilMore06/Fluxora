# Fluxora™ — High-Level Product Architecture

> **Proprietary Notice:** Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved. This document provides a **conceptual system overview** for end users, enterprise security reviewers, and technology evaluators. Proprietary source code, internal algorithms, and packaging pipelines are maintained privately and are protected under [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md).

---

## 1. Core Architectural Guarantees

1. **100% Local-First Execution:** Every conversion, compression, and metadata scrub executes entirely on the user's Mac. No files, filenames, thumbnails, or usage metrics ever leave the device.
2. **Non-Destructive Defaults:** Source files remain untouched unless overwrite or post-conversion deletion is explicitly toggled on in Settings.
3. **Unified Multi-Surface Experience:** The **Desktop Batch Studio**, **Finder Drag Overlay**, and **macOS Finder Quick Action** all feed into one unified local routing and worker layer.
4. **Adaptive Format Filtering:** Fluxora inspects dropped file types locally and surfaces only verified compatible output targets and Quick Tools—eliminating dead options.

---

## 2. Conceptual System Flow

```mermaid
flowchart TD
    subgraph Surfaces["1. User Interaction Layer"]
        S1["Desktop Batch Studio<br/>(Queue, Presets, History, Settings)"]
        S2["Finder Drag Overlay<br/>(Non-Activating Floating HUD)"]
        S3["Finder Quick Action & Menu Bar"]
    end

    subgraph Control["2. Routing & Scheduling Layer"]
        R1["File Type Inspector & Compatibility Matrix<br/>(266 Verified Pairs Across 9 Categories)"]
        R2["Parallel Offline Job Scheduler<br/>(Progress Tracking, Cancellation, Isolated Staging)"]
    end

    subgraph Execution["3. Offline Processing Layer (Zero Network)"]
        E1["Image & Vector Pipeline"]
        E2["Audio & Video Transcoding Pipeline"]
        E3["Document, PDF & Spreadsheet Pipeline"]
        E4["Archive, Subtitle & Privacy Metadata Pipeline"]
    end

    subgraph Output["4. Output & Native macOS Integration"]
        O1["Collision-Safe Local Output<br/>(Incremental Naming)"]
        O2["Native macOS Actions<br/>(Finder Reveal, AirDrop, Preview, Clipboard)"]
    end

    S1 --> R1
    S2 --> R1
    S3 --> R1
    R1 --> R2
    R2 --> E1
    R2 --> E2
    R2 --> E3
    R2 --> E4
    E1 --> O1
    E2 --> O1
    E3 --> O1
    E4 --> O1
    O1 --> O2
```

---

## 3. Privacy & Security Isolation Boundaries

| Boundary | Engineering Guarantee |
| :--- | :--- |
| **Network Isolation** | Conversions, previews, and local tools execute 100% offline with zero uploads, telemetry, crash reports, or tracking cookies. Optional automatic update checks (toggleable in Settings) only perform read-only HTTPS GET requests to allowlisted GitHub Releases hosts and verify `SHA256SUMS.txt` before opening downloads. |
| **Process Safety** | External local command-line runtimes execute strictly via structured argument arrays without shell command interpolation. |
| **Temporary Isolation** | Intermediate staging files are isolated per job and cleaned up automatically upon completion or cancellation. |
| **Minimal macOS Scope** | Drag-state detection operates strictly to position and activate the floating overlay during active Finder file drags—never logging keystrokes, passwords, or screen contents. |
| **Verifiable Releases** | Every official macOS release ships with `SHA256SUMS.txt` digests published exclusively on [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest). |

---

## 4. Product Direction (Fluxora 2.0)

- **Vision Glass Arc Overlay:** Next-generation floating spatial glass overlay with live before/after file-size estimates and instant type-to-filter navigation.
- **Native macOS Acceleration:** Deeper native media and PDF acceleration for faster conversions and smaller local app bundles.
- **Reusable Local Recipes:** Chainable multi-step local workflows (e.g., convert + resize + scrub GPS EXIF in one drop).

Follow official releases in [CHANGELOG.md](CHANGELOG.md) or visit [fluxora.live](https://fluxora.live/).
