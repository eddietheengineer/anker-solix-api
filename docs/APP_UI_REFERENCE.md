# Anker SOLIX App — UI Reference (S5000 / AS510)

Screen-by-screen reference of the Anker app UI for the standalone **S5000 (model AS510)**.
Each UI element is annotated with the **backing** in the `anker_solix_api` library where one
is known, so the app surface can be tied to telemetry / controls / cloud endpoints.

- **Backing legend**
  - `` `field` `` — MQTT telemetry field (device-reported, read).
  - `` `set_x()` `` — library control method (write).
  - `REST <endpoint>` — cloud HTTPS endpoint (read), ECDH-encrypted.
  - `—` — not represented in the library (UI-only or not yet mapped).
- Transport / cloud-overwrite behaviour for each control is in
  [`API_DISCOVERY_FINDINGS.md`](API_DISCOVERY_FINDINGS.md) (Feature Capability Matrix).
- Statuses shown (e.g. "77%", "60F", "Off Peak") are example values at capture time, not fixed.

---

## Main Screen

### Status header

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Battery charge** | State of charge, % (e.g. 77%) | `battery_soc` | R |
| **Battery temperature** | Battery temp with unit (e.g. 60F) | `temperature`; unit from `temp_unit_fahrenheit` | R |
| **Lock icon** | Current **child lock** status — **display only**; child lock is toggled **physically on the device**, not from the app | `—` (not in library telemetry; UI status icon) | R |
| **Time Of Use Mode** selector | Active TOU mode / tariff (e.g. "Off Peak") | `usage_mode`, `active_tariff`; mode via REST `get_ems_mode` (`mode_type`) | R / W¹ |
| **Estimated savings** selector | Estimated cost savings | REST `get_device_income` (cloud) | R |
| **Remaining Usage Time** | Estimated time of usable charge left | `remaining_time_hours` | R |

¹ TOU mode is **cloud-authoritative**: written via REST `set_ems_mode` (mode 5 regular / 4
fast-charge), then pushed to the device as MQTT `005e`. See the matrix — the library
`set_ems_mode` whitelist `[3,5,12]` currently rejects mode 4.

### Input / Output status

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **AC input** | Grid/AC input power + plug state | `ac_input_power` (+ `ac_input_status`, `ac_input_plug_status`) | R |
| **PV input icon — high-voltage** | High-voltage PV input power / active — shown as an **icon** (no "HV" text label) | `pv_2_power` / `pv_2_status` (High Voltage PV) | R |
| **PV input icon — low-voltage** | Low-voltage PV input power / active — shown as an **icon** (no "LV" text label) | `pv_1_power` / `pv_1_status` (Low Voltage PV) | R |
| **Output selected** | Active AC output: 120V AC / 240V AC / none | `ac_output_mode`, `ac_output_status`, `output_voltage` | R |
| **USB output** | Current USB output | `usb_power` / `usb_status` | R |

### Control section

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **120V on / 240V on / both off** | Select AC output voltage (or off) | `set_ac_output` (`ac_output_power_switch` + `ac_output_mode`) | W² |
| **AC output schedule** | Schedule for AC output on/off | `ac_output_schedule`; write via `run_command(pps_output_schedule)` (see AC Output Schedule Page) | W² |
| **Countdown AC Off** | Countdown (Hours + Minutes) to auto-turn-off AC output | `ac_output_timer_seconds` (set) / `ac_output_timer_remaining_seconds` (live); write via `run_command(ac_output_timer)`³ | W² |
| **Screen display power** | Display on/off (screen power button) | `display_switch`; `set_display` | W² |

² App-direct MQTT controls (device-held, not cloud-overwritten) — see matrix.
³ AC-output countdown = `ac_output_timer` (`set_ac_output_timer_seconds`, 0–86400 s, step 300);
live remaining = `ac_output_timer_remaining_seconds`. **No convenience setter** — write via
`run_command`. Distinct from `set_device_timeout` (general device sleep) and from the
Smart-AC-output `ac_output_timeout_minutes` fixed-option timeout.

### Device statistics

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Power Usage History** selector | Historical power/energy usage | REST `energy_statistics` / `get_device_energy` (cloud) | R |
| **Data for this week — Discharged kWh** | Energy discharged this week | REST `energy_statistics` (cloud)⁴ | R |
| **Data for this week — Charged kWh** | Energy charged this week | REST `energy_statistics` (cloud)⁴ | R |

⁴ Weekly roll-ups are cloud-side. MQTT telemetry carries only daily counters
(`grid_charged_today`, `grid_discharged_today`, `pv_yield_today`, …), not weekly totals.

---

## Time Of Use Mode Page

Reached from the main screen's **Time Of Use Mode** selector (its label shows the current
active tariff, e.g. "Off Peak" = `active_tariff`).

### Energy Management — mode selector

Three mutually-exclusive operating modes, all written via REST `set_ems_mode` (`mode_type`)
→ cloud → MQTT `005e`. The library whitelist `[3,5,12]` allows all three.

| UI option | Meaning | Backing (`mode_type`) | R/W |
|---|---|---|---|
| **Standard Mode (UPS)** | Plain backup / UPS behaviour, no tariff schedule | `12` (Standard) | W (REST) |
| **Time Of Use Mode** | Tariff-driven charge / discharge by season & schedule | `5` (Regular TOU) | W (REST) |
| **Custom Mode** | Manual 7-day charge / discharge schedule | `3` (Custom Schedule) | W (REST) |

### Time Of Use Mode (mode 5) — schedule editor

Subsections for **seasons**, **schedules** (weekday / weekend), and **time sections** per
tariff type — each with a **time range** and **cost**. Backed by the seasonal `use_time[]`
schema of `get_ems_mode` / `set_ems_mode` (fully documented in
[`API_DISCOVERY_FINDINGS.md`](API_DISCOVERY_FINDINGS.md)).

The four time-section types (`SolixTariffTypes`, `apitypes.py:1187`; `set_ems_mode` accepts
`type` 1–4) — the app exposes all four:

| App label | Tariff type | Code | Device behaviour |
|---|---|---|---|
| Peak | `PEAK` | 1 | Maximize PV + battery use; no AC charge |
| Mid-peak | `MID_PEAK` | 2 | Maximize PV + battery use; no AC charge |
| Off-peak | `OFF_PEAK` | 3 | Maximize PV + battery; no AC charge; discharge only above 80% SOC; reserve used only for Peak / Mid-peak |
| **Super-off peak** | `VALLEY` | 4 | **AC charge allowed**; charge power depends on SOC and available Valley time |

Costs (per-tariff $/kWh) are saved **cloud-side only** — the device `005e` frame carries
tariff **types**, not prices.

### Custom Mode (mode 3) — Custom Schedule

A **7-day charging / discharging schedule** with **multiple time periods per day**, so the
system runs on your own terms. Each period specifies **charge or discharge** (and power).
**During unscheduled periods the battery stays idle while connected devices remain powered.**

Backing: `set_ems_mode` with `mode_type: 3` and `custom_rate_plan_info.custom_data_list`
(required, non-empty). Per-day structure (shown from the sibling SB2 `custom_rate_plan`
schema — **confirm the exact AS510 `custom_data_list` shape with a live capture**):

```
custom_data_list: [
  {"index": 0, "week": [0, 6],          "ranges": [
      {"start_time": "00:00", "end_time": "24:00", "power": 110, "charging_type": 0}]},
  {"index": 1, "week": [1, 2, 3, 4, 5], "ranges": [
      {"start_time": "00:00", "end_time": "08:00", "power": 100, "charging_type": 0},
      {"start_time": "08:00", "end_time": "22:00", "power": 120, "charging_type": 0},
      {"start_time": "22:00", "end_time": "24:00", "power":  90, "charging_type": 0}]}
]
```

- `week` — day indices (0–6) grouped into one schedule block.
- `ranges` — time periods for those days: `start_time` / `end_time`, `power` (W), and
  `charging_type` — the **charge / discharge** selector for that period.

### Backup Mode — toggles (bottom of page)

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Storm Guard** toggle | Auto storm / disaster preparedness | REST `set_site_device_disaster` (`enable_storm_guard`); capability via `get_support_func` | W (REST) — **enable only**; no reliable disable, no state readback (see matrix) |
| **Set Your Location** (under Storm Guard) | Specify the device address (required before Storm Guard works) | REST `charging_common_svc/location/set` (endpoint defined `apitypes.py:455`, **no library method**); read endpoint `charging_common_svc/location/get` documented but **read method intentionally not shipped** | W (REST) |
| **Fast Charging Plan** toggle | Fast-charge window with **Start Time** / **End Time** | TOU **mode 4** (`set_ems_mode mode_type: 4`) → MQTT `005e a2=04`; window = `backup_start_timestamp` / `backup_end_timestamp` | W (REST) — **library `set_ems_mode` whitelist `[3,5,12]` rejects mode 4**; not settable via the library today |

---

## Estimated Savings Page

Reached from the main screen's **Estimated savings** selector. **Cloud / REST only** — no
MQTT telemetry carries savings figures (they are computed cloud-side from energy + tariff).

| UI element | Shows / does | Backing (cloud) | R/W |
|---|---|---|---|
| **Monthly view** | Estimated savings **per week** of the selected month | REST `get_device_income` (`power_service/v1/app/device/get_device_income`) — endpoint defined, **no library method** | R |
| **Year selector** | Choose the year | query param on the savings/income call | R |
| **Yearly view** | Yearly estimated savings, one bar per month | REST `platform_get_site_savings` (`type: week/month/year`) — **site-scoped**, no method; likely unresolved for a standalone S5000 (0 sites) | R |
| **Total Estimated Savings** (bottom) | Cumulative savings | REST `get_system_running_info` (`saveMoney`) / `get_device_income` | R |

> Library status: none of these endpoints is wrapped by a method for a standalone device —
> they exist in `apitypes.py` only. The week/month/year breakdown is site-scoped and may not
> resolve for a standalone S5000.

---

## AC Output Schedule Page

Reached from the main screen control section's **AC output schedule** selector. App-direct
MQTT. Each entry (up to **5 slots**) schedules an AC-output on/off action at a time with a
repeat pattern.

| UI field | Options | Backing (slot field) |
|---|---|---|
| **AC Output** | On / Off | `switch` (1 = On, 0 = Off) |
| **Time** | time of day | `time` (`"HH:MM"`, minutes of day) |
| **Repeat** | Once, or specific days (e.g. Tue, Thu) | `weekdays` — list of day names (Mon–Sun); **empty list = Once / no repeat** |
| *(enable)* | slot on/off | `active` (bool) |

Schedule structure: `{"slots": [{active, weekdays, switch, time}, …]}` (max 5 slots).

- **Read:** `ac_output_schedule` telemetry (converter `convert_pps_output_schedule`, `helpers.py:692`).
- **Write:** command `pps_output_schedule` (field `set_ac_output_schedule`) — **no convenience
  setter**; `set_ac_output` only handles on/off + Normal/Smart mode. The schedule is writable
  only via `run_command(cmd=pps_output_schedule, parm_map={"set_ac_output_schedule": {...}})`.

> **120V / 240V per entry** — the app lets each entry pick 120V or 240V, but the library slot
> models only `{active, weekdays, switch, time}` — **no per-entry voltage field**. Needs a live
> capture to confirm how the voltage is encoded (or whether the schedule applies to the
> globally-selected output).

---

## Countdown AC Off Page

Reached from the main screen control section's **Countdown AC Off** selector; available while
AC output is on. App-direct MQTT.

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Set countdown** | Hours + Minutes until AC output turns off; **app max 23 h 55 min** | `ac_output_timer_seconds` (set via `set_ac_output_timer_seconds`, 5-min steps; field max 86400 s but the app caps at **86100 s = 23:55**, 0 = disabled) | W |
| **Live countdown** | Time remaining until AC off (e.g. 4 min 50 s) | `ac_output_timer_remaining_seconds` | R |

- **Write:** command `ac_output_timer` (field `set_ac_output_timer_seconds`) — **no convenience
  setter**; write via `run_command(cmd=SolixMqttCommands.ac_output_timer, value=<seconds>)`.
- **Distinct from:**
  - `set_device_timeout` → `device_timeout_minutes` (general device auto-sleep, not AC output).
  - `ac_output_timeout_minutes` → Smart AC-output mode fixed-option timeout
    (Never / 15m / 30m / 1h / … / 24h).

---

## Power Usage History Page

Reached from the main screen **Device statistics** section's **Power Usage History** selector.
Cloud / REST only.

A plot with panes **Day / Week / Month / Year**. Each pane shows **Total Discharging** and
**Total Charging** (kWh) for the selected period, with a per-source split **Total / AC / USB**.

| Pane | Data granularity |
|---|---|
| **Day** | one point per **20 minutes** (a specific day is selectable) |
| **Week** | one value per day |
| **Month** | one value per day |
| **Year** | one value per month |

Backing:

- REST `get_device_energy` (`power_service/v2/device/energy_analysis`, `type: day/week/month/year`,
  `start_time` / `end_time`) — device-level, works on newer PPS.
- Library: `update_device_energy()` → `poll_device_energy`, but it is gated to the `DEVICE_ENERGY`
  model set (**currently `AS220` only — `AS510` not included**) and fetches only **today / yesterday
  at day granularity**. The Day/Week/Month/Year panes, 20-min points, and Total/AC/USB split are
  **not fetched or modeled** for the AS510.

---

## Settings Page

Reached from the device settings. One subsection per setting; backing is app-direct MQTT
unless noted.

### AC Input Setting

Set the maximum AC charging power; the page also reports the connected AC input.

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Current AC input** | e.g. "120V AC Input" (or "240V AC Input" with the High Speed Charging Cable) | `ac_input_plug_status` / `ac_input_status` (connected) + `ac_input_power`; **no distinct input-voltage field** (120/240 not modeled) | R |
| **Maximum charging** | Max AC charge power; **100–1800 W on 120V, 10 W steps** (app) | `ac_input_limit` (W); set via `set_charge_limit(max_watts)` → `ac_charge_limit` | W |
| *(device ceiling)* | max supported charge limit | `ac_input_limit_max` (depends on `model_variant`) | R |

> **Step granularity (documented disparity)** — the app/device accepts **10 W** steps, but the
> library uses `VALUE_STEP: 100`, so `set_charge_limit` rounds to the nearest 100 W (e.g.
> 815 W → 800 W). **Acceptable** — 100 W granularity is fine; noted only to record the difference.
> **Max** — the library caps at 1200 W but adopts the device's `ac_input_limit_max` (up to 1800 W
> on 120V with the high-speed cable).

### Silent Charging

Turn silent (quiet-hours) charging on/off with one repeating schedule. App-direct MQTT.

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **On / Off** | Enable silent charging | `silent_mode_switch`; `set_silent_mode(enabled=…)` | W |
| **Repeating days** | Which days (Sun–Sat) the window applies to | `silent_mode_weekdays` (day list / bitmask) | W |
| **Start / End time** | One window (start + end) applied to **all** selected days | `silent_mode_start_minutes` / `silent_mode_end_minutes` (minutes of day) | W |

- **One window for all selected days** — matches the command: a single `silent_schedule`
  (`CMD_PPS_SILENT_SCHEDULE_V2`) carries one switch, one weekday set, and one start/end pair.
- **Setter:** `set_silent_mode(enabled, weekdays, start_minutes, end_minutes)` → command
  `silent_schedule`.
- Related telemetry: `silent_charge_power` (charge cap during silent hours) — separate from the
  day/time schedule.

### SOC Settings

Charge / discharge / backup limits, all in percent.

| UI element | App range | Backing | R/W |
|---|---|---|---|
| **Max limit (Charge Limit)** | 80–100%, **1% steps** | `max_soc`; `set_max_soc()` (`soc_limits` `aa`) | W |
| **Min limit (Discharge Limit)** | 1–20%, **1% steps** | `min_soc` (state `power_cutoff`); `set_min_soc()` (`soc_limits` `ab`) | W |
| **Backup Reserve** toggle | on / off | `backup_soc_switch`; `set_backup_soc(enabled=…)` (`backup_soc` `ae`) | W |
| **Backup Reserve %** (when on) | any value between the Discharge and Charge limits, **1% steps** | `backup_soc`; `set_backup_soc(backup_soc=…)` (`backup_soc` `ad`) | W |

> **App vs library-interface disparity (documented — acceptable)** — the **app UI** allows **1%**
> steps, but the **library interface** (`set_max_soc` / `set_min_soc`) accepts only the discrete 5%
> options below and rejects the rest; fine by decision, recorded for awareness.
> - `max_soc` uses discrete `VALUE_OPTIONS [80, 85, 90, 95, 100]` — `set_max_soc` **rejects** any
>   other value (e.g. 86), though the app/device accepts 80–100 in 1% steps.
> - `min_soc` uses `VALUE_OPTIONS [1, 5, 10, 15, 20]` — `set_min_soc` **rejects** e.g. 7, though
>   the app/device accepts 1–20 in 1% steps.
> - `backup_soc` now uses **5% steps** (`VALUE_STEP: 5`, rounds e.g. 27→25) to match max/min, and
>   enforces **min_soc ≤ backup ≤ max_soc** (`VALUE_MIN_STATE: power_cutoff` /
>   `VALUE_MAX_STATE: max_soc`) — matching the app.

### Smart AC Output Mode

Auto-off AC output after a period of no load, chosen from a fixed list. (Distinct from the free
**Countdown AC Off** timer and the general **device sleep** timeout — see Notes.)

| UI element | App options | Backing | R/W |
|---|---|---|---|
| **Timeout** | Never, 15 min, 30 min, 1 h, 2 h, 4 h, 6 h, 8 h, 12 h, 24 h | `ac_output_timeout_minutes`; `set_ac_output_timeout_minutes` (`ac_output_timeout_minutes` `aa`) | R/W |

- **No convenience method** — write via `run_command(ac_output_timeout_minutes)`.
- **Option list (minutes)** — `VALUE_OPTIONS [0, 15, 30, 60, 120, 240, 360, 480, 600, 720, 1440]`:
  0 = Never, 60 = 1 h, 120/240/360/480/600/720/1440 = 2/4/6/8/10/12/24 h.

> **App vs library option list** — the library includes **600 (10 h)**, which the app does **not**
> offer; otherwise the lists match.

> **Readback** — `ac_output_timeout_minutes` is decoded from telemetry (`0421`/`0900` tag `a4` byte
> `28`, inherited by `_AS510_0421` from `_AS220_0421`), so the current value is reported.

### Output Port Memory

Remember the AC output port on/off state (so it stays as left after the unit wakes or restarts).
On/off toggle.

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **On / Off** | Remember last AC output port state | `port_memory_switch`; `set_port_memory(enabled=…)` (`port_memory_switch` `a8`) | R/W |

- **Setter:** `set_port_memory(enabled)` → command `port_memory_switch` (field `a8`, Off 0 / On 1).

> **Readback** — `port_memory_switch` is decoded from telemetry (`0421`/`0900` tag `a4` byte `22`,
> inherited by `_AS510_0421` from `_AS220_0421`), so the current value is reported.

### Device Timeout

Auto-off the whole unit after a period of inactivity. Fixed option list. (Distinct from **Smart AC
Output Mode** — AC-output-only no-load timeout — and the free **Countdown AC Off** timer.)

| UI element | App options | Backing | R/W |
|---|---|---|---|
| **Timeout** | Never, 30 min, 1, 2, 4, 6, 12, 24 h | `device_timeout_minutes`; `set_device_timeout(timeout_minutes=…)` (`device_timeout_minutes` `a6`) | R/W |

- **Option list (minutes)** — `VALUE_OPTIONS [0, 30, 60, 120, 240, 360, 720, 1440]`: 0 = Never,
  30, 60/120/240/360/720/1440 = 1/2/4/6/12/24 h. **Matches the app exactly** (no 8 h option).

> **Readback** — `device_timeout_minutes` is decoded from telemetry (`0421`/`0900` tag `a4` byte
> `13`, inherited by `_AS510_0421` from `_AS220_0421`), so the current value is reported.

> **Library docstring bug** — `set_device_timeout`'s docstring says "30–1440" and its example uses
> `480` (8 h), but `VALUE_OPTIONS` is the discrete list above and **rejects 480**. Use a listed
> value; `0` = Never.

### Grid Outage Alert

Notify on grid outage. On/off toggle.

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **On / Off** | Grid outage alert | `outage_alert_switch`; `set_outage_alert(enabled=…)` (`outage_alert_switch` `b0`) | R/W |

- **Setter:** `set_outage_alert(enabled)` → command `outage_alert_switch` (field `b0`, Off 0 / On 1).
- **Readback** — `outage_alert_switch` decoded from telemetry (`0421`/`0900` tag `a4` byte `31` **bit1**, MASK `0x02`, added by `_AS510_0421`).

### Screen Brightness

Display brightness.

| UI element | App options | Backing | R/W |
|---|---|---|---|
| **Brightness** | Low, Mid, High | `display_mode`; `set_display(mode=…)` (`display_mode_select`) | R/W |

- **Setter:** `set_display(mode=…)` → command `display_mode_select`; accepts `1/2/3` or
  `"low"/"medium"/"high"`.
- **Readback** — `display_mode` from telemetry (`a4` byte `17`).

> **App vs library option list** — library `VALUE_OPTIONS {off:0, low:1, medium:2, high:3}` includes
> **off (0)**; the app brightness selector shows only Low/Mid/High (display off is the separate
> `display_switch`). App "Mid" = library "medium".

### Screen Timeout

Time before the display turns off.

| UI element | App options | Backing | R/W |
|---|---|---|---|
| **Timeout** | 10 s, 20 s, 30 s, 1 min, 5 min, 30 min | `display_timeout_seconds`; `set_display(timeout_seconds=…)` (`display_timeout_seconds`) | R/W |

- **Setter:** `set_display(timeout_seconds=…)` → command `display_timeout_seconds`.
- **Readback** — `display_timeout_seconds` from telemetry (`a4` byte `15`).

> **App vs library option list** — the app offers **10 s** but the command `VALUE_OPTIONS
> [20, 30, 60, 300, 1800]` **omits 10** (rejects it). The telemetry comment lists yet another set
> (`0, 10, 30, 60, 300, 1800`). The command list is likely missing 10 s — reconcile against a live
> capture.

### Smart Generator

> **Placeholder** — the app exposes Smart Generator controls, but the S5000/AS510 has **no generator
> input** and there is none to test. No AS510 command/telemetry is modeled. The library `generator_*`
> fields (`apibase.py`, `energy.py`) are for hybrid / generator-capable models only. Needs a
> generator-capable device to document.

### Grid Code Parameter — Region Selection

Selects the grid-code region (Country → State, e.g. United States → Kentucky).

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Region (Country / State)** | Grid-code region | `country_code` (`a4` byte `26`, 2-char string) | R |

> **No setter in the library** — `country_code` is read-only telemetry (2-char country code). No
> command or method sets the grid-code region / state, and the Country→State hierarchy and the actual
> grid-code parameter set are **not modeled**. Needs a capture of a region change to map the command.

### Device Name

Rename the device (free text).

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Device name** | Free-text name | cloud `device_name` / `alias_name` | R |

> **No working setter** — read from the cloud device list (`device_name` / `alias_name`). The rename
> endpoint `app/devicerelation/up_alias_name` is defined in `apitypes.py` but **fails with 10003**
> ("Failed to request"); there is no library method. Not an MQTT control.

### Temperature Unit

| UI element | App options | Backing | R/W |
|---|---|---|---|
| **Unit** | Celsius / Fahrenheit | `temp_unit_fahrenheit`; `set_temp_unit(unit=…)` (`temp_unit_switch`) | R/W |

- **Setter:** `set_temp_unit(unit="celsius"|"fahrenheit")` → command `temp_unit_switch`.
- **Readback** — `temp_unit_fahrenheit` from telemetry (`a4` byte `19`, 0 = C / 1 = F).

### Serial Number

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Serial number (SN)** | Device serial, read-only | `device_sn` (device identifier / MQTT topic) | R |

- The SN is the device identifier (used in the MQTT topic); **read-only**, no setter.

### Firmware Update

Shows the installed firmware version; updates are pushed by the app / cloud.

| UI element | Shows / does | Backing | R/W |
|---|---|---|---|
| **Firmware version** | Installed version (e.g. 1.0.3.6) | `sw_version` (telemetry `a2`, string) | R |

> **No OTA method** — the version is read from telemetry (`a2`) and cloud `device_sw_version`. The OTA
> trigger endpoints (`/app/ota/{SN}/…`) are **not implemented as library methods**; updates are done
> from the app / cloud.

### Factory Reset

> **No library support** — the app offers Factory Reset, but there is **no `factory_reset` command or
> method** in the library (no MQTT command, no cloud endpoint modeled). Needs a capture of a reset to
> map it; likely a device-local / physical action.

## Calls, transport & test status

Consolidated per-item view: the read call, the write call, the transport, and test status.
Transport: **MQTT** = device telemetry / `run_command` publish; **API** = cloud HTTPS (ECDH).
Tested:

- **Live** — confirmed against the real AS510 (live capture or REST round-trip), per the Feature
  Capability Matrix in [`API_DISCOVERY_FINDINGS.md`](API_DISCOVERY_FINDINGS.md).
- **Live ✔** — the *library setter* was run against the device: write → read-back → restore
  confirmed (2026-12-13, see [`LIVE_TEST_RESULTS.md`](LIVE_TEST_RESULTS.md)).
- **Live-app** — the *app's* write path is live-confirmed (app-direct MQTT capture), but the
  *library setter* has not been run against the device.
- **Offline** — library setter verified only by an offline `toFile` smoke test (this session).
- **Untested** — defined in the library; no AS510 test evidence.
- **Fails** — endpoint exists but errors (10003).
- **N/A** — no library call (UI-only / not modeled).
- *(assumed)* on a Read cell = decoded via the inherited `_AS220_0421` `a4` layout, not individually
  confirmed firing on the AS510.

| Screen | Item | Read | Write | Transport | Tested |
|---|---|---|---|---|---|
| Main | Battery charge | `battery_soc` | — | MQTT | Live |
| Main | Battery temp | `temperature` + `temp_unit_fahrenheit` | — | MQTT | Live |
| Main | Child lock icon | — | — (device-physical) | — | N/A |
| Main | TOU mode selector | `usage_mode`/`active_tariff` (MQTT) + `get_ems_mode` (API) | `set_ems_mode` (API) → MQTT `005e` | API→MQTT | Live |
| Main | Estimated savings | `get_device_income` (API) | — | API | Untested |
| Main | Remaining usage time | `remaining_time_hours` | — | MQTT | Live |
| Main | AC input | `ac_input_power`/`_status`/`_plug_status` | — | MQTT | Live |
| Main | PV high-voltage | `pv_2_power`/`pv_2_status` | — | MQTT | Live |
| Main | PV low-voltage | `pv_1_power`/`pv_1_status` | — | MQTT | Live |
| Main | Output selected | `ac_output_mode`/`ac_output_status`/`output_voltage` | — | MQTT | Live |
| Main | USB output | `usb_power`/`usb_status` | — | MQTT | Live |
| Main | 120V/240V on/off | `ac_output_power_switch`/`ac_output_mode` | `set_ac_output` (`ac_output_switch`+`ac_output_mode_select`) | MQTT | Live ✔ |
| Main | AC output schedule | `ac_output_schedule` | `set_output_schedule` / `run_command(pps_output_schedule)` | MQTT | Live ✔ |
| Main | Countdown AC Off | `ac_output_timer_seconds`/`_remaining_seconds` | `run_command(ac_output_timer)` | MQTT | Live ✔ (step 300 s) |
| Main | Screen display power | `display_switch` | `set_display(enabled=…)` | MQTT | Live ✔ |
| Main | Power Usage History | `get_device_energy` (API) | — | API | Untested |
| Main | Weekly kWh | `energy_statistics` (API) | — | API | Untested |
| TOU | Mode selector (12/5/3) | `get_ems_mode` (API) + `usage_mode` (MQTT) | `set_ems_mode` (API) | API→MQTT | Live ✔ (5→12→5 round-trip) |
| TOU | TOU schedule (mode 5) | `get_ems_mode` (API) | `set_ems_mode` (API) | API→MQTT | Live ✔ (2 seasons restored) |
| TOU | Custom schedule (mode 3) | `get_ems_mode` (API) | `set_ems_mode` (API) | API→MQTT | Live (mode; `custom_data_list` shape unconfirmed) |
| TOU | Storm Guard | `get_device_disaster.auto_disaster_switch` (API) | `set_auto_disaster(enable=)` (API) | API | Live ✔ (reversible + read-back) |
| TOU | Set Your Location | `location/get` (API; read method not shipped) | `location/set` (API, no method) | API | Read verified Live ✔; neither read nor write shipped (read-only, deemed unnecessary) |
| TOU | Fast Charging Plan | `usage_mode` (MQTT) | `set_ems_mode` mode 4 (API; lib rejects) | API→MQTT | Partial (mode accepted; window needs MQTT publish) |
| Savings | Monthly / Year / Total | `get_device_income` / `platform_get_site_savings` / `get_system_running_info` (API) | — | API | Untested |
| AC Sched | Schedule slots | `ac_output_schedule` | `set_output_schedule` / `run_command(pps_output_schedule)` | MQTT | Live ✔ |
| Countdown | Set countdown | — | `run_command(ac_output_timer)` | MQTT | Live-app |
| Countdown | Live countdown | `ac_output_timer_remaining_seconds` | — | MQTT | Live |
| Usage Hist | Day/Week/Month/Year | `get_device_energy` (API) | — | API | Untested (AS510 not in `DEVICE_ENERGY`) |
| Settings | AC input — current | `ac_input_power`/`_plug_status`/`ac_input_limit_max` | — | MQTT | Live |
| Settings | AC input — max charge | `ac_input_limit` | `set_charge_limit` (`ac_charge_limit`) | MQTT | Live ✔ (step 100 W; 1170 via raw) |
| Settings | Silent Charging | `silent_mode_switch`/`_weekdays`/`_start_minutes`/`_end_minutes`/`silent_charge_power` | `set_silent_mode` (`silent_schedule`) | MQTT | Live ✔ |
| Settings | SOC — Max limit | `max_soc` (`a4` b23) | `set_max_soc` (`soc_limits`) | MQTT | Live ✔ |
| Settings | SOC — Min limit | `min_soc`/`power_cutoff` (`a4` b24) | `set_min_soc` (`soc_limits`) | MQTT | Live ✔ (read-back `power_cutoff`) |
| Settings | SOC — Backup % | `backup_soc` (`a4` b30) | `set_backup_soc` (`backup_soc`) | MQTT | Live ✔ |
| Settings | SOC — Backup toggle | `backup_soc_switch` (`a4` b31 bit0) | `set_backup_soc(enabled=…)` | MQTT | Live ✔ |
| Settings | Smart AC Output Mode | `ac_output_timeout_minutes` (`a4` b28) | `run_command(ac_output_timeout_minutes)` | MQTT | Live ✔ |
| Settings | Output Port Memory | `port_memory_switch` (`a4` b22) | `set_port_memory` | MQTT | Live ✔ |
| Settings | Device Timeout | `device_timeout_minutes` (`a4` b13) | `set_device_timeout` | MQTT | Live ✔ |
| Settings | Grid Outage Alert | `outage_alert_switch` (`a4` b31 bit1) | `set_outage_alert` | MQTT | Live ✔ |
| Settings | Screen Brightness | `display_mode` (`a4` b17) | `set_display(mode=…)` | MQTT | Live ✔ |
| Settings | Screen Timeout | `display_timeout_seconds` (`a4` b15) | `set_display(timeout_seconds=…)` | MQTT | Live ✔ |
| Settings | Smart Generator | — | — | — | N/A (no device) |
| Settings | Grid Code / Region | `country_code` (`a4` b26, assumed) | — (no setter) | MQTT (read) | Read assumed; write N/A |
| Settings | Device Name | `device_name`/`alias_name` (API) | `up_alias_name` (API) | API | Fails (10003) |
| Settings | Temperature Unit | `temp_unit_fahrenheit` (`a4` b19) | `set_temp_unit` | MQTT | Live ✔ |
| Settings | Serial Number | `device_sn` | — | MQTT (read) | Live |
| Settings | Firmware Update | `sw_version` (`a2`, MQTT) + `device_sw_version` (API) | OTA `/app/ota/…` (API, no method) | read MQTT+API; write API | Read Live; OTA observed, no method |
| Settings | Factory Reset | — | — | — | N/A (no command) |

> **Library-setter note** — the five setters added this session (`set_max_soc`, `set_min_soc`,
> `set_backup_soc`, `set_outage_alert`, `set_silent_mode`) build the same app-direct MQTT frame the
> app was captured sending; only `set_backup_soc` was exercised (offline `toFile`). The pre-existing
> setters (`set_ac_output`, `set_charge_limit`, `set_device_timeout`, `set_port_memory`,
> `set_display`, `set_temp_unit`) have no AS510 test (the repo's `set_display`/`set_temp_unit` tests
> target the C1000X). None of the MQTT setters has been run live against the AS510.

---

## Notes / open items

- **Child lock** — **display-only** in the app (the lock icon reflects state); it is toggled
  **physically on the device**, not from the app. The library does not model it (no telemetry
  field, no command). Needs a live capture to map the status field.
- **PV inputs** — the app shows the two PV inputs as **icons**, not "HV"/"LV" text. Library
  labels: `pv_1_*` = **Low** Voltage PV, `pv_2_*` = **High** Voltage PV (per `mqttmap.py`
  comments). Confirm which icon corresponds to which input on the actual device.
- **Custom Mode payload** — the per-day `week`/`ranges`/`charging_type` shape above is the
  sibling SB2 `custom_rate_plan` layout; the AS510 `set_ems_mode` mode-3 field is
  `custom_rate_plan_info.custom_data_list`. Capture a real Custom-Mode save to confirm the
  AS510 field names and the `charging_type` charge/discharge encoding.
- **Storm Guard location** — `charging_common_svc/location/set` is defined in `apitypes.py`
  but has **no library method**. The read endpoint (`charging_common_svc/location/get`) was
  implemented and verified but **intentionally not shipped** (read-only, not needed for
  control), so "Set Your Location" has **no library method** either way.
- **Estimated Savings page** — cloud/REST only; `get_device_income`,
  `platform_get_site_savings`, and `get_system_running_info` are defined but have **no library
  method** for a standalone device. Capture the page to confirm which endpoint/params serve
  the weekly, monthly, yearly, and total figures.
- **AC Output Schedule** — no convenience setter (write via `run_command(pps_output_schedule)`);
  the per-entry **120V/240V** selection is **not** in the library slot structure — capture to
  confirm how it encodes.
- **Countdown AC Off** — no convenience setter (write via `run_command(ac_output_timer)`); do
  not confuse with `set_device_timeout` (device sleep) or `ac_output_timeout_minutes`
  (Smart-mode fixed options).
- **Power Usage History** — `get_device_energy` is the right endpoint, but `update_device_energy`
  is gated to `DEVICE_ENERGY` (AS220 only) and fetches only daily today/yesterday. Add `AS510`
  to that set and capture the response to model the panes / 20-min points / Total-AC-USB split.
- **AC Input Setting** — the app/device accepts **10 W** steps but the library uses **100 W**
  granularity (`ac_charge_limit` `VALUE_STEP: 100`); **acceptable**, recorded as a disparity. The
  120V/240V input voltage has **no distinct field**.
- **SOC Settings** — `set_max_soc` / `set_min_soc` accept only the discrete `VALUE_OPTIONS`
  ([80,85,90,95,100] / [1,5,10,15,20]) and **reject** the other 1% values the device allows
  (acceptable by decision). `set_backup_soc` now uses **5% steps** (`VALUE_STEP: 5`, rounds) and
  enforces **min_soc ≤ backup ≤ max_soc** (state-derived bounds).
- **Smart AC Output Mode** — `set_ac_output_timeout_minutes` (field `aa`); readback via
  `ac_output_timeout_minutes` (`a4` byte `28`). Library option list adds **10 h (600)** which the app
  omits. No convenience method — write via `run_command(ac_output_timeout_minutes)`.
- **Output Port Memory** — `set_port_memory(enabled)` (field `a8`); readback via `port_memory_switch`
  (`a4` byte `22`).
- **Device Timeout** — `set_device_timeout(timeout_minutes)` (field `a6`), `VALUE_OPTIONS
  [0,30,60,120,240,360,720,1440]` matches the app; readback via `device_timeout_minutes` (`a4` byte
  `13`). The method's docstring/example wrongly imply a 30–1440 range and use 480 (8 h), which
  `VALUE_OPTIONS` rejects — docstring should be corrected.
- **Grid Outage Alert** — `set_outage_alert(enabled)` (field `b0`); readback via `outage_alert_switch`
  (`a4` byte `31` bit1).
- **Screen Brightness** — `set_display(mode=…)` (`display_mode_select`), readback `display_mode`
  (`a4` byte 17). Library adds `off(0)` the app selector omits.
- **Screen Timeout** — `set_display(timeout_seconds=…)` (`display_timeout_seconds`), readback `a4`
  byte 15. Command `VALUE_OPTIONS [20,30,60,300,1800]` **omits 10 s** the app offers — reconcile.
- **Smart Generator** — placeholder; no generator on S5000/AS510, not modeled.
- **Grid Code Parameter / Region** — `country_code` (`a4` byte 26) is read-only; **no setter** for the
  Country→State grid-code region. Capture a region change.
- **Device Name** — cloud `device_name`/`alias_name`; rename endpoint `app/devicerelation/up_alias_name`
  fails (10003), no method.
- **Temperature Unit** — `set_temp_unit(unit=…)` (`temp_unit_switch`), readback `temp_unit_fahrenheit`
  (`a4` byte 19).
- **Serial Number** — `device_sn`, read-only identifier.
- **Firmware Update** — `sw_version` (`a2`) read-only; OTA endpoints not implemented as methods.
- **Factory Reset** — no library command/method; needs capture.
- **Calls / transport / test status** — see the **Calls, transport & test status** table above. No
  MQTT *setter* has been run live against the AS510 (app write paths are live-confirmed; library
  setters are offline- or un-tested); the `a4` read bytes marked *(assumed)* are inherited from the
  AS220 layout and not individually confirmed firing on the AS510.
- More screens to be appended as described.
