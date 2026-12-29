# Drag Wheel Handbook (macOS Finder & Windows Explorer)

The **Drag Wheel** lets you convert files, run Quick Tools, or execute native OS actions directly from your cursor while dragging files in **macOS Finder** or **Windows Explorer**—without switching windows.

![Fluxora radial drag wheel in light and dark mode](../assets/drag_wheel_showcase.png)

---

## Default Trigger Keys

Start dragging one or more files (or a folder), then tap one modifier key:

| Mode | macOS Trigger | Windows Trigger | What Appears |
| :--- | :---: | :---: | :--- |
| **Convert** | `Shift` | `Alt` | Compatible output formats filtered for the dragged file type (plus a **MORE…** outer ring when > 8 targets apply) |
| **Quick Tools** | `Command` | `Ctrl` | File-specific tools: Compress, Resize, Rotate, Crop, Trim, Split, Merge, Strip Metadata, To PDF |
| **OS Actions** | `Control` | `Shift` | AirDrop (macOS) / Reveal in Explorer (Windows), Float Preview, Copy, Move, Copy Path, Open in Terminal |

You can customize any trigger key anytime in **Settings → Shortcuts**.

---

## Three Ways to Interact With the Wheel

1. **Drag & Drop (Fastest):** Keep holding the mouse button, move your cursor over a petal, and release to execute immediately.
2. **Switch Modes Mid-Drag:** While the wheel is open, tap another trigger key (e.g., `Shift` → `Command` on macOS, or `Alt` → `Ctrl` on Windows) to rotate cleanly between Convert, Quick Tools, and OS Actions.
3. **Sticky Mode & Keyboard Navigation:**
   - Release your mouse button on the **center hub** before touching a petal to lock the wheel open.
   - Click any petal, or use **Arrow Keys** to move between petals, **`Enter`** to run, and **`Escape`** to cancel.

---

## Smart Context Behavior

- **Mixed file types or folders:** Automatically switches to **OS Actions** (or **Compress to ZIP** under Quick Tools) so you never see invalid format targets.
- **Multi-file batches:** Drag 5 PNGs together, tap `Shift` / `Alt`, drop on `WEBP`, and all 5 convert in parallel with a live progress ring inside the hub.
- **Special characters & multi-monitor setups (`v1.3.2`):** Filenames containing literal `%20`/`%` sequences, macOS file-reference URLs (`file:///.file/id=...`), Windows deferred OLE drops, and secondary monitors with negative coordinates are all handled cleanly.

---

## Privacy & Permissions

- **macOS:** Works without requiring Accessibility or keylogging permissions.
- **Windows:** Uses lightweight polling and native OLE drag-drop—never installs global keyboard hooks.

Pause or re-enable the Drag Wheel anytime from the **Menu Bar / System Tray** popover or **Settings → General**.

Troubleshooting tips: [Drag Wheel Troubleshooting](../troubleshooting/README.md#drag-wheel-issues).
