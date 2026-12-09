# Designing Your Own Instrument

This guide walks you through designing custom cockpit instruments for **efispad** — from a 10-line JSON dial with zero code, to custom multi-needle analog gauges, all the way to full-digital glass displays with interactive bezels and 45 Hz animations.

---

## 1. Choose the Right Level

| Goal | What You Write | Best For |
|---|---|---|
| **Level 1 — Declarative JSON Dial** | `panel.json` only | Any single-needle round gauge (Manifold Pressure, Oil Temp, Fuel Flow, EGT, Suction, Amps). |
| **Level 2 — Reusable Python `DialGauge`** | 1 Python class (0 JS/CSS) | Sharing a reusable named gauge (`"component": "manifold_pressure"`) across panels with custom defaults & validation. |
| **Level 3 — Custom Analog Instrument** | Python `Gauge` + JS `BaseGauge` | Multi-needle, dual-axis, or specialized analog faces (Radar Altimeter, VOR/CDI, Dual EGT/CHT, Trim/Flaps). |
| **Level 4 — Custom Glass / EFIS Display** | Python `Component` / `EfisInstrumentBase` + JS `BaseEfis` or `GraphicalComponent` + co-located `.css` | Digital displays, AoA indicators, G-meters, Engine Monitors, Transponders, or custom avionics bezels. |

---

## 2. Level 1 — Single-Needle Gauge in Pure JSON (`"component": "dial"`)

Before writing any code, check if `dial` (`ConfigurableDialGauge`) already covers your instrument. You get mounting screws, beveled housing, anti-glare glass, colored range arcs, redline markers, custom tick steps, digital window, `INOP` flag, 45 Hz damped needle motion, and tap-to-magnify automatically:

```json
{
  "component": "dial",
  "label": "Manifold Pressure",
  "face_title": "MAN PRESS",
  "face_subtitle": "IN HG",
  "unit": "inHg",
  "dataref": "sim/cockpit2/engine/indicators/MPR_in_hg[0]",
  "min": 10,
  "max": 35,
  "start_angle": -135,
  "end_angle": 135,
  "digits": 1,
  "arcs": [
    { "start": 15, "end": 25, "color": "green" },
    { "start": 25, "end": 29, "color": "yellow" }
  ],
  "redlines": [29.5],
  "ticks": {
    "start": 10,
    "end": 35,
    "minor_step": 1,
    "major_step": 5,
    "label_step": 5
  }
}
```

> **Non-linear scales:** Pass `"stops": [[0, -135], [100, -40], [200, 135]]` (`[value, degrees]`) instead of uniform `min`/`max` spacing to match real non-linear dial faces like an airspeed indicator.

---

## 3. Level 2 — Reusable Python `DialGauge` Subclass (Zero JS)

Subclass `DialGauge` with a unique `component_type` to package your gauge as a first-class component that works in both Python panels and `panel.json`:

```python
# xpanel/components/custom_gauges.py
from xpanel import DialGauge, GaugeArc, LedColor, TickConfig


class ManifoldPressureGauge(DialGauge):
    """Engine Manifold Pressure indicator (10–35 inHg)."""

    component_type = "manifold_pressure"
    # Inherits renderer = "dial" and default_zoomable = True automatically!

    def __init__(
        self,
        dataref: str = "sim/cockpit2/engine/indicators/MPR_in_hg[0]",
        redline: float = 29.5,
        **kwargs,
    ):
        super().__init__(
            label="Manifold Press",
            dataref=dataref,
            min_value=10,
            max_value=35,
            unit="inHg",
            digits=1,
            face_title="MAN PRESS",
            face_subtitle="IN HG",
            arcs=[
                GaugeArc(15, 25, LedColor.GREEN),
                GaugeArc(25, redline, LedColor.YELLOW),
            ],
            redlines=[redline],
            ticks=TickConfig(10, 35, minor_step=1, major_step=5, label_step=5),
            **kwargs,
        )
```

Import `ManifoldPressureGauge` in `xpanel/components/__init__.py` and it auto-registers for `{ "component": "manifold_pressure" }` in `panel.json`!

---

## 4. Level 3 — Custom Analog Instrument (`BaseGauge` + SVG)

When your instrument needs custom graphics — such as a Radar Altimeter with a Decision Height (DH) bug, a dual-needle gauge, or a specialized moving card — subclass `Gauge` in Python and `BaseGauge` in JavaScript.

### `BaseGauge` Coordinate System & Built-In Helpers

`BaseGauge` (`xpanel/web/static/components/gauge/base_gauge.js`) automatically builds:
- A `200 × 200` SVG centered at `(100, 100)` with 4 corner screws, outer metallic bezel (`r = 94`), dark face (`r = 84`), top glass reflection, and a red `INOP` flag.
- `this.layer`: the `<g>` container where you draw your dial face (sits below the glass glare and `INOP` flag).
- `this.svgId`: unique prefix for `<defs>` clip paths and gradients (prevents ID collisions when multiple gauges are mounted!).
- `this.makeNeedle(len, tail, width, color)`: builds a classic tapered aviation needle pivoting at `(100, 100)`.
- `this.addCenterCap(r)`: draws the center hub cap over needle pivots.
- `this.addDigitalWindow(y, width)`: creates a recessed digital LCD readout box and returns its `<text>` node.

### Full Example: Radar Altimeter with Decision Height (`radar_alt`)

#### Step 1 — Python Component (`xpanel/components/gauges.py`)

```python
class RadarAltimeterGauge(Gauge):
    """Radio/Radar Altimeter (0–2500 ft AGL) with Decision Height (DH) bug."""

    component_type = "radar_alt"
    renderer = "radar_alt"
    default_dataref = "sim/cockpit2/gauges/indicators/radio_altimeter_height_ft_pilot"
    default_secondary = "sim/cockpit2/gauges/actuators/radio_altimeter_bug_ft_pilot"

    def __init__(
        self,
        label: str = "Radar Alt",
        dataref: str = default_dataref,
        secondary: str | None = default_secondary,
        **kwargs,
    ):
        super().__init__(label=label, dataref=dataref, secondary=secondary, unit="ft", **kwargs)
```

#### Step 2 — Frontend Instrument (`xpanel/web/static/components/gauge/radar_alt_gauge.js`)

```js
/** Radar Altimeter (0–2500 ft AGL) with non-linear scale and amber DH bug. */

import { animator } from '../../js/core/animator.js';
import { clamp, evalPiecewise, polar, setAttr, setText, svgEl } from '../../js/core/dom.js';
import { BaseGauge } from './base_gauge.js';

// Non-linear scale: 0–500 ft gets half the dial for precision landings, 500–2500 ft gets the rest
const STOPS = [
  [0, 0],
  [100, 36],
  [200, 72],
  [500, 180],
  [1000, 240],
  [2500, 330],
];

export class RadarAltimeterIndicator extends BaseGauge {
  buildFace() {
    const g = this.layer;

    // Tick marks & numerals around the 84px dial face
    for (const val of [0, 50, 100, 150, 200, 300, 400, 500, 1000, 1500, 2000, 2500]) {
      const deg = evalPiecewise(val, STOPS);
      const major = val % 100 === 0;
      const [x1, y1] = polar(deg, major ? 69 : 74);
      const [x2, y2] = polar(deg, 80);
      svgEl('line', g, { x1, y1, x2, y2, stroke: '#edf1f6', 'stroke-width': major ? 2 : 1.2 });

      if ([0, 100, 200, 500, 1000, 2000, 2500].includes(val)) {
        const [tx, ty] = polar(deg, 57);
        const text = val >= 1000 ? `${val / 1000}K` : String(val);
        svgEl('text', g, {
          x: tx.toFixed(1), y: ty.toFixed(1),
          'text-anchor': 'middle', 'dominant-baseline': 'central',
          fill: '#e8edf2', 'font-size': 10, 'font-weight': 700,
        }, text);
      }
    }

    svgEl('text', g, {
      x: 100, y: 66, 'text-anchor': 'middle',
      fill: '#9aa4b4', 'font-size': 8.5, 'font-weight': 800, 'letter-spacing': 1.4,
    }, 'RADAR ALT');

    // Amber DH alert annunciator lamp
    this._dhLamp = svgEl('circle', g, { cx: 148, cy: 146, r: 6, fill: '#2a1d08', stroke: '#55401a', 'stroke-width': 1.2 });
    svgEl('text', g, { x: 148, y: 159, 'text-anchor': 'middle', fill: '#a8b0be', 'font-size': 7.5, 'font-weight': 800 }, 'DH');

    // Movable amber DH bug triangle on outer rim
    this._bug = svgEl('g', g, { visibility: 'hidden' });
    svgEl('polygon', this._bug, { points: '100,20 95,11 105,11', fill: '#ff9e2c', stroke: '#000', 'stroke-width': 0.8 });

    this._readout = this.addDigitalWindow(128, 54);
    this._needle = this.makeNeedle(66, 18, 5.2, '#f5f8fc');
    this.addCenterCap(8.5);

    // Smooth 45 Hz adaptive damping
    this._moveNeedle = animator.rotator(this._needle, 100, 100);
    this._moveBug = animator.rotator(this._bug, 100, 100);
  }

  onReading(agl, dh, missing) {
    if (missing || agl == null) {
      setText(this._readout, '---');
      setAttr(this._dhLamp, 'fill', '#2a1d08');
      return;
    }
    const clamped = clamp(agl, 0, 2500);
    this._moveNeedle(evalPiecewise(clamped, STOPS));
    setText(this._readout, agl > 2500 ? '2500+' : String(Math.round(clamped)));

    if (dh != null && dh > 0) {
      setAttr(this._bug, 'visibility', 'visible');
      this._moveBug(evalPiecewise(clamp(dh, 0, 2500), STOPS));
      setAttr(this._dhLamp, 'fill', agl <= dh ? '#ffb338' : '#2a1d08');
    } else {
      setAttr(this._bug, 'visibility', 'hidden');
      setAttr(this._dhLamp, 'fill', '#2a1d08');
    }
  }
}
```

#### Step 3 — Register the Renderer (`xpanel/web/static/components/index.js`)

```js
import { RadarAltimeterIndicator } from './gauge/radar_alt_gauge.js';
// ...
.register('radar_alt', RadarAltimeterIndicator)
```

---

## 5. Level 4 — Custom Digital Glass / EFIS Instrument

For modern digital displays, choose between two clean base classes:

### Option 4A: EFIS Hardware Housing (`EfisInstrumentBase` + `BaseEfis`)
Inherit from `EfisInstrumentBase` (Python, `xpanel/components/efis.py`) and `BaseEfis` (JS, `xpanel/web/static/components/efis/base_efis.js`) to get:
- A `320 × 260` crisp black-glass SVG screen inside a dark anodized bezel.
- Built-in bottom chin bar with power button, ambient light sensors, and an **interactive rotary bezel knob** (circular drag for `up`/`down` commands, tap for keypad or `push` sync).
- Automatic red-X `INOP` overlay when any `core_roles` dataref is missing.
- Helper `this.readRole(values, unknown, 'role_name')` for safe dataref reads.

### Option 4B: Custom Self-Contained Component (`Component` + `GraphicalComponent`)
For displays with their own bespoke shape or CSS layout (like `digital_eis` or `digital_flaps`), create a dedicated folder:

```text
xpanel/web/static/components/aoa_meter/
├── aoa_meter.css
└── aoa_meter.js
```

Attach your CSS directly on the class — **never edit `index.html`**:

```js
import { GraphicalComponent } from '../../js/core/component.js';
import { clamp, el, setText } from '../../js/core/dom.js';

export class AoaMeterUnit extends GraphicalComponent {
  static styles = [new URL('./aoa_meter.css', import.meta.url).href];

  render(parent) {
    this.root = el('div', parent, '', 'aoa-unit');
    this.bars = [];
    const stack = el('div', this.root, '', 'aoa-stack');
    for (let i = 0; i < 8; i++) {
      this.bars.push(el('div', stack, '', 'aoa-bar'));
    }
    this.valEl = el('div', this.root, '--.-°', 'aoa-readout');
    this.errEl = el('div', this.root, '', 'werr');
  }

  update(values, unknown) {
    const ref = this.spec.datarefs?.aoa;
    if (!ref || unknown.has(ref)) {
      setText(this.valEl, 'INOP');
      return;
    }
    const alpha = values[ref];
    if (alpha == null) return;
    setText(this.valEl, `${alpha.toFixed(1)}°`);
    const litCount = Math.round(clamp(alpha / 16, 0, 1) * this.bars.length);
    this.bars.forEach((bar, idx) => {
      // Light from bottom up: green -> amber -> red
      const on = idx >= this.bars.length - litCount;
      bar.classList.toggle('on', on);
      bar.classList.toggle('red', on && idx < 2);
      bar.classList.toggle('amber', on && idx >= 2 && idx < 4);
    });
  }

  setOffline() {
    setText(this.valEl, '--.-°');
    this.bars.forEach(b => b.classList.remove('on', 'red', 'amber'));
  }
}
```

---

## 6. Design & Performance Guidelines

### Aviation Color Palette
Stick to high-contrast cockpit colors that stay readable on an iPad in both dim rooms and daylight:

| Meaning | Hex | Typical Use |
|---|---|---|
| Normal / Engaged | `#52e878` | Green operating arcs, engaged autopilot modes, healthy engine bars |
| Caution / Armed | `#ffb338` / `#ff9e2c` | Amber armed modes, caution arcs, classic radio LEDs |
| Warning / Redline | `#ff4f4f` / `#cc2929` | Redline ticks, `INOP` flags, stall / overspeed warnings |
| Selected Bug / Cyan | `#3ee3ee` | Heading bug, altitude preselect, interactive readouts |
| GPS / Flight Director | `#e548e8` | Magenta GPS CDI course needle, flight director command bars |
| Horizon Sky / Ground | `#1d3e7a → #3e78c4` / `#8a5522 → #55300d` | EFIS & artificial horizon gradients |

### Geometry & Animation Utilities (`xpanel/web/static/js/core/`)
- `polar(deg, r, cx = 100, cy = 100)` — converts compass degrees (`0°` = 12 o'clock, clockwise) into `[x, y]`.
- `arcPath(a1, a2, r, cx = 100, cy = 100)` — returns an SVG `d` arc path between two compass angles.
- `unwrap(prevDeg, nextDeg)` — shortest-path unwrapping across the `359° → 0°` boundary (essential for compass cards and heading bugs so needles never spin backwards 359°!).
- `evalPiecewise(val, stops)` — maps non-linear scales cleanly.
- `animator.rotator(svgGroup, cx, cy)` & `animator.damper(applyFn)` — adaptive `dt`-scaled 60/120 fps smoothing tuned automatically to the 45 Hz UDP `RREF` rate.
- `setText(node, value)` & `setAttr(node, name, value)` — skip redundant DOM mutations when values haven't changed (keeps Safari silky smooth at 45 Hz!).

### Tap-to-Magnify & Interactive Controls
- Set `default_zoomable: ClassVar[bool] = True` on your Python instrument class so tapping the instrument magnifies it proportionally in the center of the screen.
- Any `<button>`, `<input>`, or `.efis-knob` inside your instrument automatically ignores zoom taps. If you add a custom draggable control (like a custom knob or wheel) inside a zoomable instrument, add its CSS selector to `GraphicalComponent._bindZoom()` in `xpanel/web/static/js/core/component.js`.

---

## 7. Test & Validate Your Instrument

1. **Confirm registration**:
   ```powershell
   py server.py --list-components
   ```
2. **Verify datarefs & commands against running X-Plane 12**:
   ```powershell
   py server.py --check --panel panels/my_custom_panel.json
   ```
3. **Add unit tests** in `tests/test_components.py` (testing `validate()`, `to_spec()`, `registry.from_dict()` roundtrip, and `validate_write()` bounds if writable) and add your CSS URL to `tests/test_server.py`:
   ```powershell
   py -m unittest discover -s tests -v
   ```
4. **Syntax-check your ES module**:
   ```powershell
   node --check xpanel/web/static/components/aoa_meter/aoa_meter.js
   ```
