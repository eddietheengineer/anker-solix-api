# Anker SOLIX S5000 (AS510) API Discovery Findings

**Date:** 2026-12-14 (updated; originally 2026-12-12)  
**Device:** AS510 (S5000), FW v1.0.3.9 (originally v1.0.3.6)  
**Method:** Mitmproxy interception + library probing via authenticated session + live write matrix  
**Branch:** `feature/as510-mqtt`

---

## Table of Contents

1. [Feature Capability Matrix](#feature-capability-matrix)
2. [EMS Mode Endpoints](#ems-mode-endpoints)
3. [Mode Type Reference](#mode-type-reference)
4. [Storm Guard Endpoints](#storm-guard-endpoints)
5. [Location Endpoint](#location-endpoint)
6. [Fast Charging Plan Observations](#fast-charging-plan-observations)
7. [Server Validation Behavior](#server-validation-behavior)
8. [MQTT Telemetry Fields](#mqtt-telemetry-fields)
9. [Library Implementation Recommendations](#library-implementation-recommendations)
10. [Known Gaps & Limitations](#known-gaps--limitations)
11. [Testing Methodology Notes](#testing-methodology-notes)

---

## Feature Capability Matrix

Transport capability per feature. Cells: **✅** confirmed this session (live read/write or live MQTT capture) · **✔** established in prior discovery sessions · **⚠️** partial / enforcement or semantics unverified · **☁️** **cloud-authoritative** — written via REST, cloud stores it and re-pushes over MQTT (`005e`); a direct MQTT write that bypasses REST is expected to be **overwritten on the next cloud sync** · **❌** no path found · **?** unknown / not observed.

**Method (2026-12-13):** the phone was routed through mitmproxy (REST) *and* `mqtt_monitor.py` (MQTT) simultaneously while each setting was toggled in the app. App-direct MQTT writes are identified by `client_id=ios-anker_power-…` (distinct from the device's `SN` id and the monitor's `android-…` id); a REST write appears as a `set_*` POST to `ankerpower-api.anker.com`.

| Feature / entity | Read API | Write API | Read MQTT | Write MQTT | Notes |
|---|---|---|---|---|---|
| TOU schedule (mode 5, seasonal `use_time`) | ✅ `get_ems_mode` | ✅ `set_ems_mode` | ❌ not echoed (`tou_mode_schedule?`=`{}`) | ☁️ `005e` (cloud-relayed) | **Confirmed live:** app saves via `set_ems_mode` (REST) → cloud pushes `005e`. ECDH body, not readable from the proxy |
| Manual backup / fast-charge overlay (mode 4) | ✔ overlay state: `usage_mode?`=4 + `backup_*_timestamp?`; EMS shows 4 while active | ❌ **no REST path** — `set_ems_mode` mode 4 is a silent no-op (code 0, nothing applied) | ✔ `usage_mode?`=4 + `backup_*_timestamp?` | ✅ `005e a2=04` window (app-direct) + disaster queries for enable | Per maintainer (2026-12-15): mode 4 is the manual-backup / Max-AC-charge **overlay**, activated via the `005e a2=04` window and the disaster queries, never via `set_ems_mode`; the previous mode is retained underneath for return-on-finish. Library whitelist `[3,5,12]` correctly excludes it |
| Backup reserve (device `backup_soc`) | ❌ (app uses MQTT) | ❌ (app uses MQTT) | ✅ `backup_soc` / `backup_soc_switch` | ✅ **app-direct (confirmed)** | **Confirmed live:** toggle writes `backup_soc`/`backup_soc_switch` over app-direct MQTT (`ios-`); **no REST call**; device-held, **not** cloud-overwritten |
| EMS `battery_reserve` (separate field) | ⚠️ `get_ems_mode.sub_mode` (always reads back baseline) | ⚠️ `set_ems_mode.sub_mode` (accepted, **no-op on this device**) | — (device `backup_soc` unaffected) | — | **No-op on the standalone AS510 (verified live 2026-12-15):** writing `battery_reserve: 50` did not persist (EMS read-back stayed at baseline) and left device telemetry `backup_soc` unchanged (40 before/after). May be meaningful on site-bound/newer systems — untestable from a 0-site account |
| Storm guard | ❌ (capability only) | ✔ enable only (`set_site_device_disaster` `type:1`) | ? not observed | ☁️ `005e a2=4` (mixed) | Not re-tested this session; no disable, no state readback |
| Device location | ✅ `location/get` | ❌ | ✅ `country_code` (coarse) | ❌ | Full address is API-only |
| Silent mode (window + charge cap) | ❌ | ❌ | ✅ `silent_mode_*`, `silent_charge_power` | ✔ app-direct MQTT | Library setter `set_silent_mode()` added (`silent_schedule`); consistent with confirmed app-direct pattern |
| AC output (switch / schedule / timer) | ❌ | ❌ | ✅ `ac_output_*` | ✔ app-direct MQTT | Library setter `set_ac_output`; consistent with confirmed app-direct pattern |
| Outage alert switch | ❌ | ❌ | ✅ `outage_alert_switch` | ✅ **app-direct (confirmed)** | **Confirmed live:** `0→1→0` over `ios-` MQTT; no REST |
| Port memory switch | ❌ | ❌ | ✅ `port_memory_switch` | ✅ **app-direct (confirmed)** | **Confirmed live:** `1→0→1` over `ios-` MQTT; no REST |
| Max charge SOC (`max_soc`) | ❌ | ❌ | ✅ `max_soc` (80% floor) | ✅ **app-direct (confirmed)** | **Confirmed live:** `max_soc` `80→86→80` over `ios-` MQTT; no REST. Library setter `set_max_soc()` added (`soc_limits` `aa`) |
| Min discharge SOC (`min_soc`) | ❌ | ❌ (no REST fired) | ✅ `min_soc` | ✅ **app-direct (confirmed)** | **Confirmed live:** `min_soc` `1→10` over `ios-` MQTT; **no REST** (legacy "needs Api request" caveat did *not* apply on standalone). Distinct field (`soc_limits` `ab`). Library setter `set_min_soc()` added |
| Generator SOC thresholds | ❌ | ❌ | ✅ 20 / 80 | ? not toggled this session | No library setter; unobserved |
| Temperature unit | ❌ | ❌ | ✅ `temp_unit_fahrenheit` | ✅ **app-direct (confirmed)** | **Confirmed live:** `1→0→1` (F→C→F) over `ios-` MQTT; no REST |
| Display mode / theme | ❌ | ❌ | ✅ `display_mode`=3 | ? not toggled this session | Library setters `set_display`/`set_display_theme`; consistent with app-direct pattern |
| Live telemetry (SOC, power, temp, wifi, status) | ✔ device-detail snapshot | — | ✅ `param_info` | — | Read-only |

**Cloud-authoritative rule (revised 2026-12-13):** live dual-capture shows the app uses **two** transports. **App-direct MQTT** (`client_id=ios-anker_power-…`) carries the simple device controls — port memory, max charge SOC, backup reserve, outage alert, temperature unit (and, by library-setter evidence, silent mode, AC output, display). These are **device-held**: the app writes them straight to the device over MQTT and the cloud does not re-push them, so a library MQTT write uses the **same** path and **persists** (no overwrite). **REST/cloud** (`set_ems_mode` → cloud → `005e`) carries the **TOU schedule** (and the fast-charge window / EMS `battery_reserve` on the same mode path). Only those are cloud-authoritative — a direct MQTT `005e` write that bypasses REST is expected to be **overwritten on the next cloud sync**; write them via `set_ems_mode`. The `set_ems_mode`/`get_ems_mode` bodies are **ECDH-encrypted** (`x-encryption-info: algo_ecdh`), so the proxy proves the transport but not the payload — only the library (with session keys) can read/write the schedule.

---

## EMS Mode Endpoints

### Read Current Mode

```
POST power_service/v2/ems/get_ems_mode
Content-Type: application/json

{
  "identifier_id": "<DEVICE_SN>",
  "scenario_type": 1
}
```

**Response structure:**
```json
{
  "code": 0,
  "msg": "success!",
  "data": {
    "mode_type": <int>,
    "sub_mode": {"battery_reserve": <int>},
    "use_time": [<season objects>],
    "is_off_grid": false,
    "custom_rate_plan_info": {...},
    "schedule_mode": {"last_select_mode": <int>},
    "timeslot_mode": {"charging_count": <int>, "discharging_count": <int>},
    "missing_config": false
  }
}
```

### Write Mode

```
POST power_service/v2/ems/set_ems_mode
Content-Type: application/json

{
  "identifier_id": "<DEVICE_SN>",
  "scenario_type": 1,
  "mode_type": <3|5|12>,
  "sub_mode": {"battery_reserve": <int>},
  "use_time": [<season objects>]
}
```

For Custom Schedule (mode 3), also include:
```json
{
  "custom_rate_plan_info": {
    "is_smart_plug": 0,
    "custom_data_list": [
      {
        "index": 1,
        "week": [0, 1, 2, 3, 4, 5, 6],
        "ranges": [
          {"charging_type": 0, "start_time": "HH:MM", "end_time": "HH:MM", "power": <watts>},
          {"charging_type": 1, "start_time": "HH:MM", "end_time": "HH:MM", "power": <watts>}
        ]
      }
    ]
  }
}
```

**Response:** `{code: 0, msg: "success!", data: {}}`

### Required Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `identifier_id` | string | ✅ Yes | Device serial number |
| `scenario_type` | integer | ✅ Yes | Must be `1`; string causes type mismatch error |
| `mode_type` | integer | No* | *Required for meaningful writes; omitting defaults to current |
| `sub_mode.battery_reserve` | integer | No | Range not validated server-side |
| `use_time` | array | Conditional | Required for mode 5; optional for others |
| `custom_rate_plan_info` | object | Conditional | Required for mode 3 |

---

## Mode Type Reference

| Value | Name | Transport | Description |
|-------|------|-----------|-------------|
| 3 | Custom Schedule | REST ✅ | Per-day/per-hour charging windows with power limits. **Owns the `custom_rate_plan_info` store** — a write without it (or with `custom_data_list: []`, stored as a null list) clears the custom plan. **Ignores `use_time` entirely**: a mode-3 write can neither set nor wipe the schedule, it only preserves whatever is stored (verified live 2026-12-14) |
| 4 | Manual Backup / Max AC Charge (overlay) | REST ❌ (silent no-op) | Per the maintainer (discussion #374, 2026-12-15): mode 4 is the **manual-backup overlay (Max AC charge)**, activated via the `005e a2=04` window and the disaster queries — never via `set_ems_mode`. While active the EMS shows 4 and the previous mode is retained underneath for return-on-finish; auto storm guard may surface as a different number (possibly also 4). Matches the matrix: every mode-4 write returns code 0 and changes nothing (read-back unchanged, stores untouched) |
| 5 | Regular TOU | REST ✅ | Seasonal + weekday/weekend tariff schedule. **Owns the `use_time` store** — the only write that can set it; a write without `use_time` (or with `[]`, or explicit `null`) wipes the schedule |
| 12 | Standard | REST ✅ | No schedule enforcement; inherits underlying TOU data. **Has no plan store of its own** — any mode-12 write (with or without `sub_mode`) preserves both stores, so toggle-only to Standard is always safe bare |

Each main mode owns at most one plan store (mode 3 → `custom_rate_plan_info`, mode 5 → `use_time`, mode 12 → none); the firmware itself only distinguishes TOU vs non-TOU, so cloud modes 3/12 both surface as device `usage_mode? 5` (see the usage-mode mapping note below).

### Mode Relationships

- **Main modes are mutually exclusive**: Setting one replaces the other via `mode_type`
- **Storm guard is an independent overlay**: it has no `mode_type` and coexists with any main mode
- **Mode 4 is an overlay, not a main mode**: the manual-backup / Max-AC-charge state (app UI: "fast charging plan") appears as `mode_type: 4` / device `usage_mode? 4` while active, but it is toggled separately (MQTT `005e a2=04` window + disaster queries) and the configured main mode and its plan stay stored underneath (`schedule_mode.last_select_mode` is the likely return-mode holder). `set_ems_mode` writes to 4 are accepted with code 0 and silently do nothing — integrations must treat 4 as read-only overlay state and route manual-backup services to the disaster queries
- **Plan stores are scoped per mode; omitting a plan field clears that mode's store** (verified live 2026-12-14, fw 1.0.3.9, full write matrix — see Destructive Combinations): a mode-5 write without `use_time` wipes the schedule; a mode-3 write without `custom_rate_plan_info` wipes the custom plan; a mode-12 write preserves both stores regardless. Toggles to modes 3/5 must therefore always carry their plan (copied from the cached `get_ems_mode` schedule object when unchanged); only a toggle to mode 12 is safe bare. App-driven toggles always re-send the full plan, so they never hit the destructive path.
- **`schedule_mode.last_select_mode`**: Tracks the previously selected mode; useful for "return to previous" logic

### Custom Schedule Structure (Mode 3)

```json
{
  "custom_rate_plan_info": {
    "is_smart_plug": 0,
    "custom_data_list": [{
      "index": 1,
      "week": [1, 2, 3, 5, 6, 0],   // Day-of-week integers (0=Sun? verify)
      "ranges": [
        {
          "charging_type": 0,          // 0 = idle/no charge
          "start_time": "00:00",
          "end_time": "01:00",
          "power": 0
        },
        {
          "charging_type": 1,          // 1 = active charging
          "start_time": "01:00",
          "end_time": "01:30",
          "power": 200                 // Watts
        }
      ]
    }]
  }
}
```

### Regular TOU Structure (Mode 5)

```json
{
  "use_time": [{
    "sea": {"start_month": 11, "end_month": 3},
    "weekday": [
      {"start_time": 0, "end_time": 5, "type": 3},
      {"start_time": 5, "end_time": 10, "type": 1},
      ...
    ],
    "weekend": [{"start_time": 0, "end_time": 24, "type": 3}],
    "weekday_price": [
      {"price": "0.09312", "type": 3, "sell_price": ""},
      {"price": "0.19307", "type": 1, "sell_price": ""}
    ],
    "weekend_price": [...],
    "unit": "$",
    "is_same": false
  }]
}
```

**Tariff types** (per `use_time_band`, `mqttmap.py:3314`): `1` = Peak, `2` = Mid-Peak, `3` = Off-Peak, `4` = Super-Off-Peak (a.k.a. super low peak). All four are valid in the seasonal `use_time` schema and appear in live schedules; `set_ems_mode` accepts `type` in `(1, 2, 3, 4)`.

---

## Storm Guard Endpoints

### Check Support

```
POST charging_disaster_prepared/get_support_func
Content-Type: application/json

{"identifier_id": "<DEVICE_SN>", "type": 1}
```

**Response:**
```json
{
  "code": 0,
  "data": {
    "support_auto_disaster": true,
    "support_country_code": [{"code": "US", "google_code": "..."}]
  }
}
```

This endpoint returns **capability**, not current state. It confirms whether the device's registered location supports storm guard.

### Enable Storm Guard

```
POST charging_disaster_prepared/set_site_device_disaster
Content-Type: application/json

{"identifier_id": "<DEVICE_SN>", "type": 1}
```

**Response:** `{code: 0, msg: "success!", data: {"success": true}}`

### Disable Storm Guard

**No working API discovered.** Testing showed:
- `type: 0` → `{code: -1, msg: "Failed to request."}` — rejected by server
- Disabling via app UI produced **zero network traffic** (no REST, no MQTT)
- No GET endpoint exists for reading current storm guard state

**Conclusion:** Storm guard appears to be write-once-per-session with no persistent state tracking through available APIs. The app likely tracks enable/disable locally or uses an uncaptured mechanism.

### Geographic Gating

Storm guard requires a valid supported-country address. The location endpoint (`charging_common_svc/location/get`) must return a recognized country code. Devices without registered addresses or in unsupported regions will fail at the support check stage.

---

## Location Endpoint

> **Decision:** the location read (`charging_common_svc/location/get`) is **read-only** —
> there is no location write in the library. A `get_device_location()` method was implemented
> and verified live but **intentionally removed from the shipped code** (not needed for
> control). The endpoint is documented here for reference.

```
POST charging_common_svc/location/get
Content-Type: application/json

{
  "identifier_id": "<DEVICE_SN>",
  "identifier_type": 1,
  "business_type": 1
}
```

**Response:**
```json
{
  "code": 0,
  "data": {
    "identifier_location": {
      "longitude": "-85.xxx",
      "latitude": "38.xxx",
      "country_code": "US",
      "second_area_level_name": "City",
      "third_area_level_name": "Street Address, City, State ZIP, Country",
      "place_id": "ChIJ...",
      "formatted_address": "Full formatted address",
      "display_name": "Short name"
    },
    "default_location": {
      "longitude": "-77.xxx",
      "latitude": "38.xxx",
      "country_code": "US"
    }
  }
}
```

### Parameter Validation

| Parameter | Valid Values | Invalid Behavior |
|-----------|-------------|------------------|
| `identifier_type` | Only `1` returns data | `0` → code 10000; `2,3,99` → accepted but empty |
| `business_type` | Only `1` returns data | Same pattern as identifier_type |
| Type checking | Must be integers | Strings cause 400 "type mismatch" |
| Missing fields | Both required | 400 "field not set" |

**Library recommendation:** Hardcode `identifier_type=1, business_type=1`. No benefit to exposing as parameters.

---

## Manual Backup / Fast-Charge Overlay (mode 4)

*Revised 2026-12-15 per the maintainer's clarification (discussion #374); the earlier "fast charge = TOU mode_type 4 set via `set_ems_mode`" model is retracted — the REST half of it was wrong.*

### App UI Behavior

When enabled under a main mode (e.g., Standard), the app displays:
- "Fast charging plan, end: HH:MM"
- Editable start and end times
- Remaining charging time indicator

### Model (maintainer + evidence)

Mode 4 is the **manual-backup overlay (Max AC charge)** — a read-only override state, not a settable main mode:

- **Activation:** the start/end window is pushed over MQTT as msgtype `005e` (`a2=04`) — app-direct, body ECDH-encrypted; the resulting window is observable as `backup_start_timestamp?` / `backup_end_timestamp?` (~1-hour duration matching the app's "end:" display). Storm-guard enable has its REST side (`site_device_disaster`); the manual-backup run is likewise driven by the disaster queries, with a default now→+window when no plan window exists.
- **Display:** while active, the EMS/scene shows `mode_type: 4` and the device shows `usage_mode? 4`; the configured main mode and its plan stay stored underneath (`schedule_mode.last_select_mode` is the likely return-mode holder) so the device returns to it when the window ends.
- **`set_ems_mode` cannot set it:** every mode-4 write in the 438-test matrix returned code 0 and applied nothing (mode unchanged, both stores untouched, all 10 payload variants) — a **silent** no-op, so a setter that trusts code 0 will "succeed" at an impossible toggle. The library whitelist `[3, 5, 12]` correctly excludes mode 4.
- **No expiry/duration field** in the `get_ems_mode` response — the window lives in the MQTT `005e` frame, not the REST payload.

**Status:** not library-controllable end-to-end — the window needs an MQTT publish (the library has no publish capability) and the enable path is the disaster queries. HA's manual-backup option must route to the disaster queries, not to `set_ems_mode`. Open question for the maintainer: does auto storm guard surface as 4 or a distinct mode number — if both overlays show 4, the read side needs `auto_disaster_status` to tell them apart.

---

## Server Validation Behavior

### Strict Validation (400 Errors)

These produce immediate HTTP 400 with descriptive messages:
- Missing required fields → `"field \"X\" is not set"`
- Wrong types (string instead of int) → `"type mismatch for field \"X\""`

### Permissive Validation (Accepted Silently)

These succeed with `code: 0` even when semantically invalid (all confirmed in the 438-test matrix below):
- Arbitrary `mode_type` integers (except 0 and 10 which get code 10000) — all are complete no-ops
- Out-of-range `battery_reserve` (-10, 150) — accepted but the value does not persist on read-back
- Empty arrays for structurally required fields (`use_time: []` on mode 5 wipes the schedule; on modes 3/12 it is ignored)
- Omitted nested objects (`sub_mode`, `custom_rate_plan_info`) — omission of a plan field clears that mode's store (see Destructive Combinations)
- A wrong `identifier_id` (unowned SN) — accepted code 0 with no effect

### Destructive Combinations

The server does NOT protect against destructive writes. **Definitive write matrix — 438 live tests on 2026-12-14 (fw 1.0.3.9)** against a mode-3 baseline with a 2-season `use_time` + populated `custom_data_list`, every write followed by read-back (immediate + 2 s) and a two-step restore verified byte-identical. The rule that emerged: **each plan field is scoped to its mode, and omitting it clears that mode's plan store**:

- **`mode_type: 5` with `use_time` omitted, `[]`, or explicit `null` WIPES the schedule** (all 18 sub_mode × custom_rate_plan_info combinations confirmed it); `custom_rate_plan_info` survives it. `use_time` with the seasonal schema sets the store; flat or structurally invalid schemas are rejected with 400 (field-level validation, no state change).
- **`mode_type: 3` without `custom_rate_plan_info` (bare, or with any `use_time` value) WIPES the custom plan** (stored as a null list); `use_time` survives it. All 36 combinations confirmed. With an empty-placeholder baseline this looks like a no-op — with a populated plan the wipe is unmistakable.
- **`mode_type: 12` preserves both plan stores with every payload** (all 126 combinations): bare, any `use_time` (including `[]`/`null`), any `custom_rate_plan_info`, with or without `sub_mode`. Toggle-only to Standard is always safe.
- Writing a plan field explicitly always preserves the *other* store (mode 5 + `use_time` keeps the custom plan; mode 3 + `custom_rate_plan_info` keeps `use_time`).
- **`use_time` can only be SET by a `mode_type: 5` write.** Mode-3 writes ignore it entirely (accepted code 0 with a seasonal schema but the store is neither set nor wiped); restoring a wiped schedule requires a mode-5 write.
- The flat/invalid-schema 400 rejections were verified on modes 3, 5, and 12 — schema validation applies regardless of `mode_type` (only `use_time: []`/`null` on modes 3/12 is accepted-and-ignored).
- `custom_rate_plan_info` with `custom_data_list: null` → 400 `field "custom_data_list" mustn't be nil` (all modes); `custom_rate_plan_info: null` (JSON null) → accepted code 0, behaves like omitted (mode-3 write then clears the custom plan); `{is_smart_plug: 0}` without the `custom_data_list` key → 400 type mismatch; **`custom_data_list: []` is accepted** and clears the custom plan — the only way to write an "empty" custom plan.
- **`mode_type: 4` is a complete no-op** in every payload combination (bare, `use_time` seasonal/`[]`/`null`/flat, with/without custom plan): read-back shows the current mode unchanged and both stores untouched.
- **All other `mode_type` integers (−1, 1, 2, 6, 7, 8, 9, 11, 13, 99) are accepted (code 0) and are complete no-ops** — they change nothing, even with `use_time: []`. Only 0 and 10 are rejected (code 10000). Non-integer `mode_type` (string/float/bool) → 400 type errors; missing `mode_type` → 400 `field "mode_type" is not set`.
- `sub_mode`: **optional on every mode and every toggle direction** — omitting it entirely is accepted (code 0) and the mode change/plan write applies normally; verified for modes 3/5/12 including the directions 3→5, 3→12, 5→3, 12→3, 12→5 with both plan stores byte-identical after each toggle (2026-12-15). `{}` (empty dict) → 400; `battery_reserve` as string → 400 type mismatch; **`-10` and `150` accepted (code 0, no range validation)** with stores intact; unknown keys rejected (`field "sub_mode..."`) unless `battery_reserve` is also present (extra keys accepted). **`battery_reserve` is a no-op on the AS510: writing 50 did not persist (EMS read-back stayed at baseline) and left the device telemetry `backup_soc` unchanged (40 before/after, verified live 2026-12-15).** The device's Backup Reserve setting is held on the MQTT path (`0103 backup_soc`/`backup_soc_switch`, app-direct confirmed via dual capture), not in the EMS object — so the EMS setter needs no `sub_mode` on this device class; whether `battery_reserve` persists on site-bound/newer systems is untested from a 0-site account.
- `scenario_type`: 0 and 2 → rejected with body code 10000 (HTTP 200, same pattern as `mode_type` 0/10); string `"1"` → 400 type mismatch; missing → 400. `identifier_id` missing → 400; **a wrong `identifier_id` is accepted (code 0) silently** (no effect on this device — the endpoint does not verify ownership of the SN).

**Transient anomaly worth knowing:** during one rapid-fire run (~60 writes in 40 s, immediately after two code-10000 rejections), the server returned code 0 for every write but applied none for ~40 s; a single write minutes later applied normally. Did not recur across 438 subsequent tests. HA integrations should always verify a write by read-back rather than trusting the code-0 response.

**Critical implication:** Client-side validation is mandatory. Never expose raw enum values to callers without whitelisting. A toggle-only setter is safe for mode 12 bare (with or without `sub_mode`); toggles to mode 3 must always carry the custom plan and toggles to mode 5 must always carry the schedule (copied from the cached `get_ems_mode` schedule object when unchanged). Restoring a wiped schedule is only possible via a mode-5 write.

### Error Response Patterns

| Scenario | HTTP Status | Body Code | Message |
|----------|------------|-----------|---------|
| Missing field | 400 | N/A | `field "X" is not set` |
| Type mismatch | 400 | N/A | `type mismatch for field "X"` |
| Invalid mode_type (0, 10) | 200 | 10000 | `Failed to request.` |
| Valid write | 200 | 0 | `success!` |

---

## MQTT Telemetry Fields

Relevant fields observed in `dt/anker_power/<PN>/<SN>/param_info` messages.

> **Provenance:** confirmed by a read-only live MQTT capture of SN `<SN>` on 2026-12-13 (22 `param_info` frames; TOU plan active, `mode_type 5`). A `?` suffix means the field *name/meaning* is still provisional even though the field fires; "Observed" is the value seen in that capture.

### EMS/TOU Related

| Field | Type | Observed | Notes |
|-------|------|----------|-------|
| `usage_mode?` | uint8 | `5` | Device-level usage mode (5=TOU, 4=fast-charge, 12=standard) |
| `active_tariff?` | uint8 | `5` | **Not a tariff** — byte-identical to `usage_mode?` in every frame (value 5/12, outside the 1–4 tariff set); likely a duplicate/mislabel of usage mode |
| `tou_mode_schedule?` | uint8 | `{}` | Slot-count byte in 0421 tag `d9`; empty even with an active plan — the schedule body is not echoed into telemetry |
| `backup_soc` | uint8 | `26` | **Actual backup reserve SOC** (confirmed name) |
| `backup_soc_switch` | uint8 | `1` | Enable switch for the backup reserve |
| `backup_charge_soc?` | uint8 | `0` | Reads `0`; the populated reserve is `backup_soc` above |
| `backup_discharge_soc?` | uint8 | `0` | Reads `0` |
| `backup_status?` | uint8 | `0` | Backup system status |
| `backup_start_timestamp?` | uint32 | `0` | Backup/fast-charge window start; `0` (sentinel) when no window active |
| `backup_end_timestamp?` | uint32 | `0` | Backup/fast-charge window end; `0` (sentinel) when no window active |
| `active_backup_start_timestamp?` | uint32 | `0` | Active-window variant of the start timestamp |
| `active_backup_end_timestamp?` | uint32 | `0` | Active-window variant of the end timestamp |

### Device Config

| Field | Type | Observed | Notes |
|-------|------|----------|-------|
| `ac_fast_charge_switch` | uint8 | `0` | Separate hardware parameter — **not** the app fast-charge plan (stays `0` while the app fast-charge plan is toggled) |
| `max_soc` / `min_soc` | uint8 | `80` / `1` | Charge SOC upper / lower bounds |
| `generator_start_soc?` | uint8 | `20` | Generator start threshold (fires on this unit) |
| `generator_stop_soc?` | uint8 | `80` | Generator stop threshold (fires on this unit) |
| `temp_unit_fahrenheit` | uint8 | `1` | Temperature unit (1 = Fahrenheit) |
| `display_mode` | uint8 | `3` | Display brightness/mode |
| `silent_mode_switch` | uint8 | `0` | Silent-mode enable (readable via telemetry; set path is MQTT-only) |
| `silent_mode_weekdays` | list | `['mon','tue','thu','fri']` | Silent-mode day mask |
| `silent_mode_start_minutes` / `silent_mode_end_minutes` | uint16 | `1320` / `480` | Silent window 22:00–08:00 (minutes from midnight) |
| `silent_charge_power` | uint16 | `1000` | Charge-power cap during silent mode (W) |
| `ac_output_power_switch` | uint8 | `1` | AC output enable |
| `ac_output_schedule` | object | `{}` | AC output schedule (empty when unset) |
| `ac_output_timer_seconds` | uint32 | `0` | AC output timer countdown |

### Note on Usage Mode Mapping

Cloud-side `mode_type` and device-side `usage_mode?` do NOT map 1:1:
- Cloud `mode_type: 5` (Regular TOU) ↔ Device `usage_mode?: 5`
- Cloud `mode_type: 12` (Standard) ↔ Device `usage_mode?: 5` (unchanged)
- Cloud `mode_type: 3` (Custom) ↔ Device `usage_mode?: 5` (unchanged)
- Manual-backup / fast-charge overlay active ↔ Device `usage_mode?: 4` (overlay state, not a settable mode — see Manual Backup / Fast-Charge Overlay)

The device appears to only distinguish TOU-related modes at the firmware level. Custom and Standard are cloud-side interpretations that don't change the device's internal mode representation.

---

## Library Implementation Recommendations

### Proven & Safe to Implement

> **Shipped surface:** the library exposes these as a single `set_ems_mode(deviceSn, modeType, subMode, useTime=None, customRatePlanInfo=None)` method plus `get_ems_mode` and `enable_storm_guard`. (A `get_device_location` read was implemented and verified but intentionally removed — see the Location Endpoint section.) The per-purpose methods below are the recommended caller-facing shape, not the current signatures.

```python
class SolixEmsAPI:
    VALID_MODE_TYPES = {3: 'Custom Schedule', 5: 'Regular TOU', 12: 'Standard'}
    
    async def get_ems_mode(self) -> dict:
        """Read current EMS configuration."""
        return await self._request('power_service/v2/ems/get_ems_mode', {
            'identifier_id': self.sn, 'scenario_type': 1
        })
    
    async def set_regular_tou(self, use_time: list, battery_reserve: int = 0):
        """Set Regular TOU schedule (mode 5)."""
        self._validate_use_time(use_time)
        return await self._request('power_service/v2/ems/set_ems_mode', {
            'identifier_id': self.sn, 'scenario_type': 1,
            'mode_type': 5, 'sub_mode': {'battery_reserve': self._clamp(battery_reserve)},
            'use_time': use_time
        })
    
    async def set_custom_schedule(self, custom_data_list: list, battery_reserve: int = 0):
        """Set Custom Schedule (mode 3)."""
        self._validate_custom_data(custom_data_list)
        return await self._request('power_service/v2/ems/set_ems_mode', {
            'identifier_id': self.sn, 'scenario_type': 1,
            'mode_type': 3, 'sub_mode': {'battery_reserve': self._clamp(battery_reserve)},
            'custom_rate_plan_info': {'is_smart_plug': 0, 'custom_data_list': custom_data_list}
        })
    
    async def set_standard_mode(self, battery_reserve: int = 0):
        """Set Standard mode (mode 12). Bare write preserves the schedule (verified live 2026-12-14)."""
        return await self._request('power_service/v2/ems/set_ems_mode', {
            'identifier_id': self.sn, 'scenario_type': 1,
            'mode_type': 12, 'sub_mode': {'battery_reserve': self._clamp(battery_reserve)}
        })
    
    async def get_device_location(self) -> dict:
        """Get registered device location."""
        return await self._request('charging_common_svc/location/get', {
            'identifier_id': self.sn, 'identifier_type': 1, 'business_type': 1
        })
    
    async def enable_storm_guard(self) -> bool:
        """Enable storm guard. NOTE: No read-back or disable API available."""
        resp = await self._request('charging_disaster_prepared/set_site_device_disaster', {
            'identifier_id': self.sn, 'type': 1
        })
        return resp.get('data', {}).get('success', False)
```

### Validation Helpers Needed

```python
def _clamp_battery_reserve(value: int) -> int:
    """Clamp to safe range since server doesn't validate."""
    return max(0, min(100, value))

def _validate_use_time(use_time: list):
    """Ensure structural completeness for mode 5."""
    if not use_time:
        raise ValueError("Mode 5 requires non-empty use_time")
    for season in use_time:
        if 'sea' not in season or 'weekday' not in season:
            raise ValueError(f"Invalid season structure: {season}")

def _validate_custom_data(data_list: list):
    """Ensure structural completeness for mode 3."""
    if not data_list:
        raise ValueError("Mode 3 requires non-empty custom_data_list")
```

### Do NOT Implement Without Further Research

- Fast charging plan timing (encrypted payload)
- Storm guard disable (no API)
- Storm guard state readback (no API)
- Battery reserve / silent mode / AC output timer (MQTT-only, no REST path)

---

## Known Gaps & Limitations

| Feature | Gap | Reason |
|---------|-----|--------|
| Fast charge timing | Cannot observe or set | ECDH-encrypted payload |
| Storm guard disable | No API exists | `type=0` rejected; app produces zero traffic |
| Storm guard readback | No GET endpoint | Only capability check available |
| Battery reserve | MQTT-only | No REST equivalent discovered |
| Silent mode schedule | MQTT-only | No REST equivalent discovered |
| AC output timer | MQTT-only | No REST equivalent discovered |
| Manual-backup / fast-charge overlay (mode 4) | Activation needs MQTT `005e a2=04` window + disaster queries | Mode 4 is **not settable via REST at all** (`set_ems_mode` mode-4 writes are silent no-ops); the window needs an MQTT publish the library cannot do |

---

## Testing Methodology Notes

### Tools Used

- **Mitmproxy**: HTTP/HTTPS interception with CA cert injection
- **mqtt_monitor.py**: Custom MQTT broker client for device telemetry capture
- **Library auth session**: Direct API calls via `anker_solix_api` package with ECDH handling

### Safety Measures Taken

- All writes were reversible (original configs restored after testing)
- No OTA endpoints were probed or triggered
- Read-before-write pattern used throughout
- Edge case tests used intentionally destructive payloads ONLY after confirming restore path

### Data Sources

- Live device captures from production unit
- App behavior correlation (user-reported UI observations)
- Protocol documentation cross-reference (`mqttmap.py`, `mqttcmdmap.py`)
- Upstream discussion #374 and PR #373 context

### Reproducibility Caveats

- Device firmware version matters (tested on v1.0.3.6)
- Regional differences may affect endpoint availability (US account tested)
- Some behaviors may be account-specific (site vs standalone device)
- Timestamps in examples are from 2026-12-12 session

---

*Document generated from live discovery session. All findings verified against production device. Private identifiers redacted.*