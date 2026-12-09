# Architecture & Troubleshooting

## Low-Latency Telemetry Pipeline

**efispad** is engineered to deliver cockpit-smooth glass instruments on an iPad over Wi-Fi without requiring any X-Plane plugin:

```text
X-Plane 12 (local PC)
  ├── Primary:   UDP RREF (127.0.0.1:49000) — tiered rates (45 Hz flight, 15 Hz nav/engine, 4 Hz switches)
  ├── Fallback1: WebSocket v2 (127.0.0.1:8086/api/v2) — push dataref deltas
  └── Fallback2: Parallel REST v3 reads (127.0.0.1:8086/api/v3)
        │
        ▼
Python server (ThreadedHTTPServer + TCP_NODELAY)
  └── SSE stream (/stream) — compact numeric-indexed deltas with precision quantization
        │
        ▼
iPad / Browser (ES Modules)
  └── requestAnimationFrame coalescing → dirty-only component dispatch → adaptive dt animator → guarded SVG/DOM updates
```

### Tiered UDP `RREF` Rates
- **45 Hz**: Pitch, roll, airspeed, altitude, VSI, heading, slip/skid, turn rate, flight director, track, CDI deflection, RPM.
- **15 Hz**: Heading/altitude bugs, OBS, DME, wind, flaps, pitch trim, baro, groundspeed, engine temps/pressures/fuel flow.
- **4 Hz**: Radio frequencies, autopilot mode annunciators, switch states, electrical/fuel quantities, OAT.

Only datarefs that change beyond display precision are emitted over `/stream`, and only the specific frontend components subscribed to those changed datarefs execute `update()`.

---

## Security Model

- **Trusted LAN only**: There is no login screen or authentication. Run **efispad** only on your private home Wi-Fi.
- **CSRF protection**: Every `POST` route (`/press`, `/set`, `/tune`, `/swap`) requires `Content-Type: application/json`.
- **Command allowlist**: `POST /press` refuses any command not explicitly declared by a component in the target panel (`403 Forbidden`).
- **Writable dataref bounds**: `POST /set` only writes datarefs explicitly marked writable by a component (knobs, EFIS HSI bug, OBS, HDG/TRK, ALT SEL) and enforces `min`/`max` bounds (`400 Bad Request` / `403 Forbidden`).
- **Path traversal protection**: Static asset serving resolves paths strictly inside `xpanel/web/static/`.

---

## Troubleshooting

### iPad cannot connect to `http://<PC-IP>:8000`
1. Verify PC and iPad are on the **same Wi-Fi subnet** (no guest Wi-Fi client isolation).
2. On Windows, ensure Python is allowed through **Windows Defender Firewall** on **Private networks** (check that your Wi-Fi profile is set to **Private**, not Public).
3. Try a different port if `8000` is busy: `py server.py --port 8080`.

### Panel loads, but status shows **"Offline"** or **"No data from X-Plane"**
1. Confirm **X-Plane 12.1.1+** is running **with a flight loaded** (the local Web API is inactive on the main menu).
2. In X-Plane **Settings → Network**, verify **"Disable Incoming Traffic"** is **unchecked**.
3. If you changed X-Plane's Web API or UDP port, pass `--xplane-port` / `--xplane-udp-port` to `server.py`.

### An instrument shows a red **INOP** flag or **"Unknown dataref"**
- Run `py server.py --check` while your aircraft is loaded in X-Plane.
- Some third-party / payware aircraft use custom datarefs for engine sensors, yaw damper, or switches. Override those specific dataref names in your `panel.json` (see **[Customizing Panels](Customizing-Panels)**).

### Latency feels sluggish (updating ~5–10 Hz instead of smooth 45 Hz)
- Confirm UDP `RREF` is active: X-Plane must have **"Disable Incoming Traffic"** unticked and default UDP receive port `49000` free (not blocked or reassigned by another local tool).
- If another local tool already binds or intercepts UDP `49000`, `efispad` automatically falls back to X-Plane's WebSocket v2 push stream. You can test explicitly with `--xplane-udp-port 0`.

### Running the Test Suite
```powershell
py -m unittest discover -s tests -v
```
