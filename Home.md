# Welcome to the efispad Wiki

**efispad** is a zero-dependency, low-latency, modular touch flight deck for **X-Plane 12**. Open it in Safari on an iPad (or any tablet, phone, or secondary browser window on your local network) — no app store download, no X-Plane plugin install, and no `pip` or `npm` packages required.

---

## Documentation Guides

| Guide | What You'll Learn |
|---|---|
| **[Installation & Setup](Installation-and-Setup)** | Requirements, X-Plane 12 network settings, Windows/macOS firewall setup, CLI flags, and iPad fullscreen Home Screen setup. |
| **[Customizing Panels](Customizing-Panels)** | Creating and editing cockpit layouts in `panel.json` or Python, grid rows/sections, spans, magnification, hot-reload, and `--check` validation. |
| **[Designing Your Own Instrument](Designing-Your-Own-Instrument)** | Step-by-step instrument designer's handbook: JSON dials, Python `DialGauge`, custom SVG `BaseGauge` instruments, glass EFIS displays, color palette, and 45 Hz animation helpers. |
| **[Creating Custom Components](Creating-Custom-Components)** | Extending `DialGauge` or `Button` in pure Python (zero JS), or building full self-contained JS + CSS graphical instruments. |
| **[Component Reference](Component-Reference)** | Complete catalog of every built-in `"component"` key, options, aliases, and ready-to-paste JSON examples. |
| **[Architecture & Troubleshooting](Architecture-and-Troubleshooting)** | 45 Hz UDP `RREF` + WebSocket + compact SSE pipeline, security model, and troubleshooting common issues. |

---

## Included Panels

Out of the box, **efispad** ships with five ready-to-fly cockpit configurations that appear automatically in the interactive **Panel Selector**:

- **`panels/glass_avionics.json`** — Dual EFIS Attitude (PFD) & HSI, **XP-250** integrated NAV/COM transceiver, **XP-500** AFCS autopilot mode controller, digital Engine & Systems Monitor (EIS), digital Flaps & Pitch Trim, and Switch Panel.
- **`panels/camera_deck.json`** — Programmable Stream Deck-style **Camera Deck** with 18 custom aviation view icons (`Cockpit`, `Chase`, `Circle`, `Left/Right 90°`, `Wing`, `Tower`, `Runway`, `HUD`, `Free Cam`, Quick Looks `0`–`19`), hold-to-save `MEM` mode, and on-device Key Programmer.
- **`panels/digital_panel.json`** — 100% digital glass cockpit with dual EFIS PFD & HSI, digital EIS, digital Flaps/Trim, classic autopilot bar, selectors, COM/NAV stack, and switches.
- **`panels/efis_panel.json`** — Hybrid retrofit combining dual EFIS PFD & HSI with classic tachometer, flaps indicator, selectors, radios, and switches.
- **`panel.json`** (and Python equivalent `panels/cessna172.py`) — Classic six-pack steam-gauge layout with autopilot bar, selectors, dual COM/NAV stack, and switches.
