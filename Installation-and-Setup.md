# Installation & Setup

**efispad** runs entirely on Python's standard library and native browser ES modules — there are **no `pip` packages, no `npm` build steps, and no X-Plane plugins** to install.

---

## 1. Requirements

- **X-Plane 12.1.1 or newer** (verified on X-Plane 12.4.5).
  - Uses X-Plane's built-in **Local Web API** (`127.0.0.1:8086`) for dataref discovery, command execution, and WebSocket fallback.
  - Uses X-Plane's built-in **Local UDP `RREF`** (`127.0.0.1:49000`) for ultra-low-latency 45 Hz primary flight telemetry.
- **Python 3.8 or newer** on the PC running X-Plane.
- **Any modern browser** (iPadOS Safari, Android Chrome, desktop Chrome/Edge/Firefox/Safari) on the **same Wi-Fi / LAN**.

---

## 2. Download a Release or Clone

### Option A — Pre-built Release (Recommended)
Download the latest package from **[GitHub Releases](https://github.com/lilrom13/efispad/releases)**:
- **Windows standalone (`efispad-v*-windows-x64.zip`)**: No Python required — extract and double-click **`efispad.exe`** *(editable `panel.json` and `panels/` live right next to the `.exe`; click "More info → Run anyway" if Windows SmartScreen prompts on an unsigned binary)*.
- **Portable cross-platform (`efispad-v*-portable.zip`)**: Works on Windows (`start.bat`), macOS (`start.command`), and Linux (`start.sh`) with Python 3.8+.

### Option B — Clone from Source (or `pip install`)

```powershell
git clone https://github.com/lilrom13/efispad.git
cd efispad
```

You can also install the `efispad` command globally with `pip install .`.

---

## 3. Configure X-Plane 12

1. Launch **X-Plane 12** and open **Settings → Network**.
2. Make sure **"Disable Incoming Traffic"** is **unchecked** (otherwise X-Plane ignores local Web API and UDP `RREF` subscriptions).
3. Load a flight (the Web API becomes active once a flight is loaded, not on the main menu).

> **Note:** X-Plane's Web API (`8086`) and UDP `RREF` (`49000`) only need to listen locally on `127.0.0.1` — `server.py` runs on the same PC as X-Plane and safely relays your panel to the iPad over HTTP.

---

## 4. Allow Through Your Firewall (First Run)

### Windows Defender Firewall
When you first start `server.py`, Windows may prompt you to allow Python network access:
- Check **Private networks** (leave Public networks unchecked) and click **Allow access**.
- If the prompt doesn't appear and your iPad cannot reach the URL, open **Windows Security → Firewall & network protection → Allow an app through firewall** and enable **Python** (or add an inbound TCP rule for port `8000` on Private networks).

### macOS
If macOS Firewall is enabled, click **Allow** when prompted for incoming connections to `python3`.

---

## 5. Launch the Server

From the `efispad` directory:

```powershell
# Interactive Panel Selector (choose 1 or multiple panels & swipe between them)
py server.py

# Launch directly into a specific panel
py server.py --panel panels/glass_avionics.json
py server.py --panel panels/digital_panel.json
py server.py --panel panels/efis_panel.json
py server.py --panel panel.json
```

On macOS / Linux, use `python3 server.py` instead of `py server.py`.  
On Windows, you can also double-click **`start.bat`** (or create a Desktop shortcut to `start.bat --panel panels/glass_avionics.json`).

The terminal will print your local LAN address, for example:

```text
Serving efispad at http://192.168.1.42:8000
```

Open that URL in Safari on your iPad.

---

## 6. Tip: Fullscreen iPad Web App Mode

For the best cockpit experience on iPadOS:
1. Open the server URL in **Safari**.
2. Tap the **Share** button → **Add to Home Screen**.
3. Launch **efispad** from your Home Screen icon to hide Safari's address bar and tabs, giving you a clean edge-to-edge flight deck!

---

## 7. Verify Against Your Aircraft (`--check`)

Before flying (or after creating a custom panel for a third-party aircraft), verify that every dataref and command exists in your currently loaded X-Plane aircraft:

```powershell
py server.py --check
py server.py --check --panel panels/my_aircraft.json
```

It prints every missing or mistyped dataref/command name before you ever take off.

---

## 8. CLI Reference

| Flag | Default | Description |
|---|---|---|
| `--port <int>` | `8000` | HTTP port served on your LAN. |
| `--panel <path>` | *(none)* | Lock server to a single `.json` or `.py` panel. Omit to launch the multi-panel selector. |
| `--xplane-port <int>` | `8086` | X-Plane 12 local Web API port. |
| `--xplane-udp-port <int>` | `49000` | X-Plane local UDP `RREF` port for 45 Hz telemetry. Pass `0` to disable UDP and use WebSocket/REST only. |
| `--check` | `false` | Validate panel schema and check all datarefs/commands against running X-Plane. |
| `--list-components` | `false` | Print every registered `"component"` type available for `panel.json`. |
