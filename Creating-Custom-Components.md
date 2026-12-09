# Creating Custom Components

**efispad** supports two levels of component creation:

1. **Pure Python Subclasses (Zero JS/CSS required)** — ideal for new analog dial gauges, custom buttons, switches, or specialized readouts that reuse existing frontend renderers.
2. **Full Self-Contained Graphical Components (Python + JS + attached CSS)** — ideal for brand-new instruments, glass displays, transponders, audio panels, or custom avionics hardware.

---

## Option A: Pure Python Component (Zero JS Required)

Every subclass of `Component` with a non-empty `component_type` automatically registers itself in `ComponentRegistry` when imported.

### Example 1: Custom Analog Dial Gauge (`DialGauge`)

Create a class subclassing `DialGauge` (in `xpanel/components/gauges.py` or your own module imported from `xpanel/components/__init__.py`):

```python
from xpanel import DialGauge, GaugeArc, LedColor, TickConfig

class OilPressureGauge(DialGauge):
    """Engine oil pressure indicator (0–120 PSI)."""

    component_type = "oil_pressure"
    # Inherits renderer = "dial" -> rendered automatically by ConfigurableDialGauge!

    def __init__(
        self,
        dataref: str = "sim/cockpit2/engine/indicators/oil_pressure_psi[0]",
        **kwargs,
    ):
        super().__init__(
            label="Oil Press",
            dataref=dataref,
            min_value=0,
            max_value=120,
            unit="PSI",
            face_title="OIL PRESS",
            face_subtitle="PSI",
            arcs=[
                GaugeArc(0, 20, LedColor.RED),
                GaugeArc(25, 90, LedColor.GREEN),
                GaugeArc(90, 115, LedColor.YELLOW),
            ],
            redlines=[115],
            ticks=TickConfig(0, 120, minor_step=5, major_step=20),
            **kwargs,
        )
```

Once imported, you can immediately use `{ "component": "oil_pressure" }` in any `panel.json`!

### Example 2: Custom Button / Switch (`Button`)

```python
from xpanel import Button, ButtonBehavior, ButtonStyle, LedColor

class StarterButton(Button):
    """Press-and-hold starter engagement pushbutton."""

    component_type = "starter_button"

    def __init__(self, engine: int = 1, **kwargs):
        super().__init__(
            label=f"START {engine}",
            active_label="CRANK",
            sublabel="HOLD",
            command=f"sim/starters/engage_starter_{engine}",
            release_command=f"sim/starters/shut_down",
            behavior=ButtonBehavior.MOMENTARY,
            style=ButtonStyle.BUTTON,
            led_color=LedColor.RED,
            **kwargs,
        )
```

---

## Option B: Full Self-Contained Graphical Component (Python + JS + CSS)

**Architectural rule:** `xpanel/web/static/index.html` must stay free of component CSS and markup. Every frontend component lives in its own folder under `xpanel/web/static/components/<name>/` with its stylesheet co-located and attached via `static styles`.

Let's walk through building a custom **Transponder** (`transponder`) component from scratch.

### Step 1 — Create the Python Component Class

Create `xpanel/components/transponder.py`:

```python
"""Digital Mode-S transponder component."""
from __future__ import annotations

from typing import Any, ClassVar

from ..core.component import Component
from ..core.protocol import CommandBinding, DatarefBinding, is_number


class Transponder(Component):
    """Digital squawk transponder with IDENT and mode selection."""

    component_type = "transponder"
    renderer = "transponder"
    aliases: ClassVar[tuple[str, ...]] = ("xpdr",)
    default_zoomable: ClassVar[bool] = False

    def __init__(
        self,
        label: str = "Transponder",
        *,
        code_dataref: str = "sim/cockpit2/radios/actuators/transponder_code",
        mode_dataref: str = "sim/cockpit2/radios/actuators/transponder_mode",
        ident_command: str = "sim/transponder/transponder_ident",
        component_id: str | None = None,
    ):
        super().__init__(label=label, component_id=component_id)
        self.dataref_map = {
            "code": code_dataref,
            "mode": mode_dataref,
        }
        self.command_map = {
            "ident": ident_command,
            "mode_up": "sim/transponder/transponder_up",
            "mode_down": "sim/transponder/transponder_dn",
        }

    @property
    def layout_category(self) -> str:
        return "widget"

    def datarefs(self) -> list[DatarefBinding]:
        return [
            DatarefBinding(name=self.dataref_map["code"], role="code", writable=True, min_value=0, max_value=7777),
            DatarefBinding(name=self.dataref_map["mode"], role="mode"),
        ]

    def commands(self) -> list[CommandBinding]:
        return [CommandBinding(name=cmd, role=role) for role, cmd in self.command_map.items()]

    def validate_write(self, dataref: str, value: float) -> float:
        if dataref != self.dataref_map["code"]:
            raise ValueError(f"{self.display_name} cannot write {dataref}")
        if not is_number(value):
            raise ValueError("Squawk must be a number")
        code = int(value)
        if not (0 <= code <= 7777) or any(ch not in "01234567" for ch in f"{code:04d}"):
            raise ValueError("Squawk digits must be octal (0–7)")
        return float(code)

    def _validate_self(self, path: str) -> list[str]:
        return []

    def to_spec(self) -> dict[str, Any]:
        spec = self._base_spec()
        spec.update({"datarefs": dict(self.dataref_map), "commands": dict(self.command_map)})
        return spec

    @classmethod
    def from_dict(cls, data: dict[str, Any]) -> Transponder:
        return cls(label=data.get("label", "Transponder"), component_id=data.get("id"))
```

Export `Transponder` from `xpanel/components/__init__.py` and `xpanel/__init__.py`. Importing it registers `"transponder"` and `"xpdr"` automatically!

### Step 2 — Create the Co-Located CSS File

Create `xpanel/web/static/components/transponder/transponder.css`:

```css
/* Transponder bezel styles (attached to TransponderUnit) */
.xpdr-unit {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 10px 12px;
  background: linear-gradient(180deg, #252930, #15181d);
  border: 1.5px solid #3c424d;
  border-radius: 10px;
}

button.xpdr-code {
  background: #05070a;
  border: 1px solid #2c3340;
  border-radius: 5px;
  padding: 6px 12px;
  color: #58f088;
  font: 700 26px/1 ui-monospace, Menlo, Consolas, monospace;
  letter-spacing: 0.12em;
  cursor: pointer;
}
```

### Step 3 — Create the Frontend Component Module

Create `xpanel/web/static/components/transponder/transponder.js`:

```js
/** Digital Mode-S Transponder graphical component with attached transponder.css. */

import { GraphicalComponent } from '../../js/core/component.js';
import { el, setText } from '../../js/core/dom.js';

const MODES = ['OFF', 'STBY', 'ON', 'ALT', 'TEST'];

export class TransponderUnit extends GraphicalComponent {
  // Automatically loaded on demand when this component appears in a panel
  static styles = [new URL('./transponder.css', import.meta.url).href];

  render(parent) {
    const refs = this.spec.datarefs || {};
    const cmds = this.spec.commands || {};
    const onError = (shortText, fullText) => this.setError(shortText, fullText);

    this.root = el('div', parent, '', 'xpdr-unit');
    this.modeEl = el('span', this.root, '---', 'xpdr-mode');

    this.codeBtn = el('button', this.root, '----', 'xpdr-code');
    this.codeBtn.type = 'button';
    this.codeBtn.onclick = () => this.ctx.keypad.open({
      title: 'Squawk Code (0000–7777)',
      max: 4,
      canAppend: d => /^[0-7]+$/.test(d),
      complete: d => d.length === 4 && /^[0-7]{4}$/.test(d),
      show: d => d,
      request: d => ['/set', { dataref: refs.code, value: +d }],
      api: this.ctx.api,
      onError,
    });

    const identBtn = el('button', this.root, 'IDENT', 'xpdr-btn');
    identBtn.type = 'button';
    identBtn.onclick = () => this.ctx.api.press(cmds.ident, { onError });

    this.errEl = el('div', this.root, '', 'werr');
  }

  update(values, unknown) {
    const refs = this.spec.datarefs || {};
    if (unknown.has(refs.code)) {
      setText(this.codeBtn, 'ERR');
      return;
    }
    const code = values[refs.code];
    setText(this.codeBtn, code == null ? '----' : String(Math.round(code)).padStart(4, '0'));
    const modeIdx = Math.round(values[refs.mode] ?? -1);
    setText(this.modeEl, MODES[modeIdx] || '---');
  }

  setOffline() {
    setText(this.codeBtn, '----');
    setText(this.modeEl, '---');
  }
}
```

### Step 4 — Register the Frontend Renderer

Add two lines in `xpanel/web/static/components/index.js`:

```js
import { TransponderUnit } from './transponder/transponder.js';
// ...
.register('transponder', TransponderUnit)
```

### Step 5 — Best Practices for Smooth 45 Hz Performance

- **Dirty-only updates work automatically**: `GraphicalComponent.subscribedDatarefs()` reads every dataref in `spec.datarefs` (as well as `dataref`, `secondary`, `state`, `active_dataref`, `standby_dataref`), so `PanelApp` only calls `update()` when one of your component's datarefs actually changed.
- **Avoid redundant DOM writes**: Always use `setText(node, str)` and `setAttr(node, attr, val)` from `js/core/dom.js` inside `update()`.
- **Continuous needles / tapes**: Use `animator.rotator(node, cx, cy)` or `animator.damper(applyFn)` from `js/core/animator.js` for adaptive `dt`-scaled interpolation that matches the live 45 Hz stream rate without adding lag. See **[Designing Your Own Instrument](Designing-Your-Own-Instrument)** for complete SVG & EFIS walkthroughs.
- **Interactive knobs on zoomable components**: If your component sets `default_zoomable = True` AND has custom draggable controls (not `<button>`), add their CSS class to the ignore list in `GraphicalComponent._bindZoom()` inside `xpanel/web/static/js/core/component.js`.
- **Add tests**: Add Python validation/roundtrip tests in `tests/test_components.py` and verify your CSS asset in `tests/test_server.py`, then run:
  ```powershell
  py -m unittest discover -s tests -v
  ```
