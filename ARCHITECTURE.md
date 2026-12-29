# Fluxora — High-Level Product Architecture

> **Proprietary Notice:** Copyright © 2026 Fluxora / SahilMore06. All Rights Reserved. This document provides a **high-level conceptual overview** for users, IT administrators, and security reviewers. Proprietary source code, internal algorithms, and private packaging pipelines are maintained separately and are protected under [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md).

---

## 1. Core Architectural Guarantees

1. **100% Local-First Execution:** File conversions, PDF tools, video/ZIP compression, and metadata removal execute directly on your device. No files, filenames, previews, or analytics are uploaded to Fluxora servers.
2. **Non-Destructive Defaults:** Source files stay untouched unless overwrite or post-conversion deletion is explicitly enabled in Settings. Collisions resolve automatically with numbered suffixes (`report (1).pdf`).
3. **Unified Cross-Platform Experience:** The **Desktop Studio** (macOS & Windows), **Drag Wheel**, **CLI**, **Android APK**, and **Offline Web App / iOS PWA** share consistent format support, privacy guarantees, and release verification.
4. **Adaptive Format Filtering:** Fluxora inspects selected or dragged files locally and surfaces only verified compatible output targets and tools.

---

## 2. Conceptual System Flow

```mermaid
flowchart TD
    subgraph Surfaces["1. User Surfaces (macOS, Windows, Android, Web / iOS PWA)"]
        S1["Desktop Liquid Glass Studio<br/>(Batch Convert, 36 Offline Tools, Inspector, History)"]
        S2["Finder & Windows Explorer Drag Wheel<br/>(Non-Activating Floating Radial HUD)"]
        S3["Menu Bar / System Tray, Right-Click Menu & CLI"]
        S4["Android Direct APK & Offline Web App (fluxora.live/app)"]
    end

    subgraph Control["2. Local Routing & Job Control"]
        R1["File Type Inspector & Compatibility Matrix<br/>(266 Verified Pairs Across 9 Categories)"]
        R2["Local Job Queue & Progress Manager<br/>(Parallel Execution, Cancellation, Staging Cleanup)"]
    end

    subgraph Execution["3. Offline Processing Pipelines (Zero Cloud Uploads)"]
        E1["Image, Vector & Metadata Pipeline"]
        E2["Audio & Video Transcoding / Size Reduction"]
        E3["PDF Power Suite, Office & Spreadsheet Pipeline"]
        E4["Archive, ZIP Reducer & Subtitle Pipeline"]
    end

    subgraph Output["4. Collision-Safe Local Output & Native OS Actions"]
        O1["Incremental Safe Output Naming"]
        O2["Native Actions (Reveal, AirDrop, Preview, Copy, Terminal)"]
    end

    S1 --> R1
    S2 --> R1
    S3 --> R1
    S4 --> R1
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
| **Network Isolation** | File conversions, previews, and local tools run offline with zero file uploads, crash telemetry, or tracking cookies. Optional update checks (toggleable in Settings) perform read-only HTTPS requests to allowlisted official release hosts and verify both `SHA256SUMS.txt` and binary installer structure before opening downloads. |
| **Process Safety** | Optional local command-line tools (`ffmpeg`, `magick`, `pandoc`, `soffice`, `pdftoppm`, `gs`, `7zz`) are invoked strictly via structured argument arrays without shell interpolation. |
| **Temporary Isolation** | Intermediate staging files are isolated per operation and cleaned up automatically when jobs finish or cancel. |
| **Minimal OS Input Scope** | Drag-state polling activates only to position and display the floating radial overlay during Finder or Explorer file drags—never installing global keyboard hooks on Windows or logging keystrokes, passwords, or screen content. |
| **Verified Releases** | Every official macOS, Windows, and Android release ships with `SHA256SUMS.txt` digests and passes automated integrity verification before publication on [GitHub Releases](https://github.com/SahilMore06/Fluxora/releases/latest). |

---

Follow releases in [CHANGELOG.md](CHANGELOG.md), check the [Supported Formats Index](docs/supported-formats/README.md), or visit [fluxora.live](https://fluxora.live/).
