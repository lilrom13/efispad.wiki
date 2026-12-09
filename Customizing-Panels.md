# Customizing Panels

You can build your own cockpit panel for any X-Plane 12 aircraft without writing JavaScript or CSS — either by editing a declarative **JSON file** (`panels/my_plane.json`) or by composing objects in **Python** (`panels/my_plane.py`).

---

## 1. Where Panels Live (Auto-Discovery)

When you launch `py server.py` without `--panel`, **efispad** automatically scans:
- `panel.json` in the repository root
- Every `*.json` and `*.py` file inside `panels/`

All discovered panels appear as cards on the **Panel Selector** screen. You can select one panel or check multiple panels and **swipe left/right** between them in flight!

> **Hot-reload workflow:** `server.py` checks file modification times automatically. Edit your `panel.json`, save it, and reload Safari on your iPad — no need to restart the server.

---

## 2. Declarative `panel.json` Structure

A panel is a tree of **`layout.rows` → `sections` → `components`**:

```json
{
  "title": "My Custom Cockpit",
  "description": "Short subtitle displayed on the Panel Selector card.",
  "layout": {
    "max_width": 1240,
    "gap": 14,
    "rows": [
      {
        "columns": [1, 1.55],
        "gap": 14,
        "sections": [
          {
            "title": "Primary Flight · Dual EFIS",
            "layout": { "columns": 1, "gap": 10 },
            "components": [
              {
                "component": "efis_attitude",
                "v_so": 45,
                "v_fe": 95,
                "v_s1": 52,
                "v_no": 140,
                "v_ne": 175,
                "oat_unit": "C"
              },
              { "component": "efis_hsi" }
            ]
          },
          {
            "title": "Avionics Stack",
            "layout": { "columns": 1, "gap": 10 },
            "components": [
              { "component": "navcom_stack", "unit": 1, "model_badge": "XP-250" },
              { "component": "afcs_controller" },
              { "component": "digital_eis", "max_rpm": 3000, "redline": 2700, "temp_unit": "C" },
              { "component": "digital_flaps" }
            ]
          }
        ]
      },
      {
        "columns": 1,
        "sections": [
          {
            "title": "Switch Panel",
            "layout": { "columns": "auto", "min_width": 108, "gap": 10 },
            "components": [
              {
                "component": "master_switch",
                "label": "BAT",
                "command": "sim/electrical/battery_1_toggle",
                "state": "sim/cockpit/electrical/battery_on",
                "led_color": "amber"
              },
              {
                "component": "rocker",
                "label": "BEACON",
                "command": "sim/lights/beacon_lights_toggle",
                "state": "sim/cockpit/electrical/beacon_lights_on",
                "led_color": "red"
              },
              { "component": "spacer" }
            ]
          }
        ]
      }
    ]
  }
}
```

---

## 3. Layout & Grid Options

### Top-level `layout`
- `max_width` *(int, px)*: Maximum width of the flight deck on large screens (default `1220`).
- `gap` *(int, px)*: Vertical spacing between rows (default `14`).
- `rows`: Ordered list of horizontal row containers.

### Row (`layout.rows[i]`)
- `columns`: Controls how sections sit side-by-side in the row:
  - `1` — single full-width bay.
  - `2`, `3`, ... — equal-width columns (automatically stacks to 1 column on narrow screens).
  - `[1, 1.55]` or `[2, 1]` — proportional weighted columns (`1fr 1.55fr`).
- `gap` *(int, px)*: Gap between bays inside this row.
- `sections`: List of section bays in the row.

### Section (`row.sections[j]`)
- `title` *(string)*: Placard heading above the bay (optional).
- `compact` *(bool)*: Tighter padding (ideal for thin autopilot strips).
- `span` *(int)*: Make a bay span multiple columns of its parent row.
- `layout`: Grid inside the section:
  - `columns`: fixed integer (`1`, `4`, `6`), weighted list (`[1, 2]`), or `"auto"` (responsive auto-fill).
  - `min_width` *(int, px)*: Minimum cell width when `columns` is `"auto"`.
  - `gap` *(int, px)*: Gap between components inside the section.

### Per-Component Placement & Zoom
Any component accepts these optional fields directly on its JSON object (or inside `"placement": { ... }`):
- `col_span`, `row_span` — stretch a component across multiple grid cells.
- `col`, `row` — pin a component to a specific 1-based grid track.
- `zoomable` *(bool)* — override click-to-magnify behavior (defaults to `true` for all EFIS/digital/steam gauges and `false` for buttons/knobs/radios).
- `{ "component": "spacer" }` — insert an empty alignment cell (supports `col_span` / `row_span`).

---

## 4. Customizing Aircraft Speeds, Arcs & Datarefs

Most components work out-of-the-box for default GA aircraft, and every dataref or command can be overridden for payware/third-party planes:

### Override V-speeds on `airspeed` or `efis_attitude`
```json
{
  "component": "efis_attitude",
  "v_so": 56,
  "v_fe": 119,
  "v_s1": 64,
  "v_no": 175,
  "v_ne": 205,
  "v_r": 70,
  "v_x": 80,
  "v_y": 96,
  "oat_unit": "C"
}
```

### Override individual datarefs or commands
Any multi-dataref component (`efis_attitude`, `efis_hsi`, `digital_eis`, `digital_flaps`, `navcom_stack`, `afcs_controller`) merges your `"datarefs"` and `"commands"` objects on top of its defaults. Set a role to `null` to disable an optional binding:

```json
{
  "component": "afcs_controller",
  "label": "Custom AFCS",
  "datarefs": {
    "yd": "my_aircraft/autopilot/yaw_damper_lit"
  },
  "commands": {
    "yd": "my_aircraft/autopilot/yaw_damper_toggle"
  }
}
```

### Custom analog gauge directly in JSON (`"component": "dial"`)
```json
{
  "component": "dial",
  "label": "Manifold Press",
  "face_title": "MAN PRESS",
  "face_subtitle": "IN HG",
  "unit": "inHg",
  "dataref": "sim/cockpit2/engine/indicators/MPR_in_hg[0]",
  "min": 10,
  "max": 35,
  "arcs": [
    { "start": 15, "end": 25, "color": "green" },
    { "start": 25, "end": 29, "color": "yellow" }
  ],
  "redlines": [29.5],
  "ticks": { "start": 10, "end": 35, "minor_step": 1, "major_step": 5 }
}
```

---

## 5. Authoring Panels in Python

If you prefer programmatic composition, create a `.py` file inside `panels/` that exposes a `panel` variable or `build_panel()` function (see `panels/cessna172.py` for a full example):

```python
from xpanel import (
    AfcsController,
    DigitalEngineMonitor,
    EfisAttitude,
    EfisHsi,
    GridLayout,
    NavComStack,
    Panel,
    Section,
)

def build_panel() -> Panel:
    p = Panel(title="My Python Glass Panel", description="Built with the xpanel OOP API.")
    p.add_row(
        Section("EFIS", [EfisAttitude(oat_unit="C"), EfisHsi()], layout=GridLayout(columns=1, gap=10)),
        Section("Stack", [NavComStack(unit=1), AfcsController(), DigitalEngineMonitor(temp_unit="C")], layout=GridLayout(columns=1, gap=10)),
        columns=[1, 1.55],
    )
    return p
```

You can also export a Python-authored panel to JSON anytime with `panel.save_json("panels/exported.json")`.

---

## 6. Finding X-Plane Dataref & Command Names

- Check X-Plane's bundled `Resources/plugins/DataRefs.txt` and `Commands.txt`.
- Or query X-Plane 12's running Web API directly from your browser or PowerShell:
  - `http://127.0.0.1:8086/api/v3/datarefs?filter[name]=heading`
  - `http://127.0.0.1:8086/api/v3/commands?filter[name]=flaps`
- Always validate your finished panel before flying:
  ```powershell
  py server.py --check --panel panels/my_plane.json
  ```
