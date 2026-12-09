# Component Reference

Run `py server.py --list-components` anytime to print the live registry. Every component below can be instantiated directly in `panel.json` using `"component": "<name>"`.

---

## Digital EFIS & Avionics Stack

| Component (`aliases`) | Default Zoomable | Description & Key Options |
|---|---|---|
| **`efis_attitude`** (`efis_pfd`, `digital_attitude`, `digital_pfd`) | `true` | Digital EFIS Attitude Indicator / PFD with horizon, airspeed/altitude/VSI tapes, Flight Director bars, heading strip, CDI, slip ball, baro setting, TAS/GS/OAT, and bottom-right baro rotary knob. Options: `v_so`, `v_fe`, `v_s1`, `v_no`, `v_ne`, `v_r`, `v_x`, `v_y`, `oat_unit` (`"F"` \| `"C"`), `datarefs`, `knob_up`, `knob_down`, `knob_push`. |
| **`efis_hsi`** (`digital_hsi`, `efis_dg`) | `true` | Digital EFIS Electronic HSI with rotating 360° compass rose, CDI needle, GPS/VOR source switching, wind arrow/speed, DME distance, ground track diamond, and interactive HDG BUG knob (`0..359` + Sync). Options: `datarefs`, `knob_up`, `knob_down`, `knob_push`. |
| **`navcom_stack`** (`navcom_radio`, `xp250`, `digital_navcom`) | `false` | **XP-250** integrated digital NAV/COM transceiver (`unit: 1 \| 2`). Features black-glass LCD (`ACT` / `COM` or `NAV` / `STB`), `C/N` band toggle, `↔` flip-flop, dual-concentric coarse/fine `TUNE` knob, clickable standby keypad, `MON` audio, `NAV ID`, and `OBS` / `T/F` / `FUNC` / `CLR` / `ENT` softkeys. Options: `unit`, `model_badge` (default `"XP-250"`), `default_band` (`"com"` \| `"nav"`), `datarefs`, `commands`. |
| **`afcs_controller`** (`ap_controller`, `xp500`, `digital_afcs`) | `false` | **XP-500** 3-zone digital Autopilot (AFCS) Mode Controller: Lateral (`HDG/TRK` push-sync knob + `HDG`, `APR`, `NAV`, `TRK`), Master (`AP`, sky-blue `LVL` straight-and-level key, `FD`, `YD`), Vertical (knurled `DN ↑ / ↓ UP` pitch thumbwheel + `IAS`, `VNAV`, `VS`, `ALT` + `ALT SEL` push-sync knob). Options: `label`, `datarefs`, `commands`. |
| **`digital_eis`** (`efis_eis`, `engine_monitor`, `digital_rpm`) | `true` | Digital Engine & Systems Monitor: RPM bar/readout, Fuel Flow (GPH), Oil Pressure & Temp, Left/Right Fuel tanks, Bus Volts, Battery Amps, Vacuum. Options: `max_rpm`, `green_start`, `green_end`, `redline`, `max_ff_gph`, `max_fuel_gal_per_tank`, `temp_unit` (`"F"` \| `"C"`), `datarefs`. |
| **`digital_flaps`** (`efis_flaps`, `flaps_trim`) | `true` | Digital glass Flaps position scale, Elevator Pitch Trim indicator, and Parking Brake annunciator. Options: `stops` (`[[0, "UP"], [33, "10°"], ...]`), `datarefs`. |

---

## Classic Steam Gauges & Readouts

| Component | Default Zoomable | Description & Key Options |
|---|---|---|
| **`airspeed`** | `true` | Airspeed Indicator (ASI) with white/green/yellow arcs and redline. Options: `v_so`, `v_fe`, `v_s1`, `v_no`, `v_ne`, `max_kts`, `dataref`. |
| **`attitude`** | `true` | Classic artificial horizon driven by `dataref` (pitch) and `secondary` (roll). |
| **`altimeter`** | `true` | Three-needle barometric altimeter (100 / 1,000 / 10,000 ft) with digital window. |
| **`turn`** | `true` | Turn coordinator with tilting aircraft silhouette and inclinometer ball (`dataref`, `secondary`). |
| **`heading`** | `true` | Directional gyro compass card with optional heading bug (`dataref`, `secondary`). |
| **`vsi`** | `true` | Vertical Speed Indicator (`max_fpm`, default `2000`). |
| **`rpm`** | `true` | Engine tachometer (`max_rpm`, `green_start`, `green_end`, `redline`). |
| **`flaps`** | `true` | Analog vertical flap detent indicator (`stops`). |
| **`dial`** | `true` | Generic single-needle dial gauge configurable via `min`, `max`, `unit`, `face_title`, `face_subtitle`, `arcs`, `redlines`, `ticks`, `scale`. |
| **`digital_readout`** | `false` | Crisp amber avionics digital readout box (`label`, `dataref`, `scale`, `digits`, `unit`). |

---

## Buttons & Switches

All button components inherit from `Button` and support:
- **`label`**, **`active_label`** (optional text when lit), **`sublabel`**
- **`behavior`**: `"momentary"` (single-click or hold with `release_command` / `duration`), `"latch"` (toggle `command` or split `command_on` + `command_off`), `"selector"` (lights when `state == when`), `"ap_mode"` (`0` off, `1` armed amber, `>=2` engaged green)
- **`style`**: `"button"`, `"rocker"`, `"master"`, `"ap"`, `"lever"`
- **`led_color`**, **`arm_color`**: `"green"`, `"amber"`, `"red"`, `"blue"`, `"cyan"`, `"white"`, `"yellow"`, or any hex `#RRGGBB`

| Component | Defaults |
|---|---|
| **`button`** | Configurable base button. |
| **`momentary_button`** | `behavior: "momentary"`, supports `release_command` and `duration`. |
| **`latch_button`** | `behavior: "latch"`, supports `command` or `command_on` + `command_off`. |
| **`selector_button`** | `behavior: "selector"`, requires `state` and `when`. |
| **`rocker`** | Ivory cockpit rocker switch (`style: "rocker"`, `behavior: "latch"`). |
| **`master_switch`** | Red split master switch (`style: "master"`, `led_color: "amber"`). |
| **`ap_button`** | Compact autopilot key (`style: "ap"`, `behavior: "ap_mode"`). |
| **`lever`** | Tactile lever control (`style: "lever"`). |

---

## Programmable Camera & Stream Deck Controls

| Component (`aliases`) | Description & Key Options |
|---|---|
| **`camera_deck`** (`stream_deck`, `view_deck`) | Programmable Stream Deck-style Camera Controller housing with live active-view status (`sim/graphics/view/view_type`), `MEM SAVE` toggle, and on-device **Key Programmer** (`localStorage` persisted). Options: `label`, `columns` (`1..8`, default `5`), `keys` (list of `preset`, `slot`, or custom key dicts), `programmable` (`true`), `show_mem_toggle` (`true`). |
| **`deck_button`** (`stream_key`, `camera_button`, `icon_button`) | Standalone backlit Stream Deck LCD icon tile. Supports `"preset"` (`cockpit`, `default_view`, `hud`, `forward_clear`, `side_left`, `side_right`, `down`, `chase`, `circle`, `ride_along`, `tower`, `runway`, `spot`, `still_spot`, `free`, `zoom_in`, `zoom_out`) or custom `label`, `sublabel`, `badge`, `icon` (18 built-in aviation SVG icons or emoji), `color`, `command`, `hold_command`, `state`, `when`, `group`. |
| **`quick_look`** (`quick_look_button`, `camera_slot`) | Bound to X-Plane Quick Look slot `0..19`: **tap** recalls `sim/view/quick_look_<slot>`, **long-press (650 ms)** saves current camera via `sim/view/quick_look_<slot>_mem`. Options: `slot`, `label`, `icon`, `color`, `sublabel`, `badge`. |

---

## Knobs, Classic Radios & Layout

| Component | Description & Key Options |
|---|---|
| **`knob`** | Knurled rotary selector with circular drag + tap-to-type keypad + optional Push Sync. Options: `label`, `dataref`, `min`, `max`, `digits`, `unit`, `up`, `down`, `push`, `step_deg`. |
| **`com_radio`** | Classic COM transceiver (`unit: 1 \| 2`, 25 kHz & 8.33 kHz channels). Pair `unit: 1` & `unit: 2` in one section to get an automatic **SWAP COM** button! |
| **`nav_radio`** | Classic NAV transceiver (`unit: 1 \| 2`, 50 kHz channels). Pair `unit: 1` & `unit: 2` for an automatic **SWAP NAV** button. |
| **`radio`** | Base radio component (`radio: "com1" \| "com2" \| "nav1" \| "nav2"`). |
| **`spacer`** | Blank alignment cell (`col_span`, `row_span`). |
