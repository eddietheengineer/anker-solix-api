# Add MQTT support for the Anker SOLIX S5000 (AS510)

## Summary

Adds first-class support for the SOLIX S5000 portable power station (model code
`AS510`): MQTT telemetry decoding, command mapping, convenience control setters,
and REST endpoints for Time-of-Use/EMS mode, device location, and storm guard.

All changes are **additive** — no existing method signatures change. Device-scoped
(no site required) for a standalone S5000.

## What's new

### 1. Model registration — `src/anker_solix_api/mqttmap.py`

The core change: the library now recognizes `AS510` and can map its MQTT topics.

- New `"AS510"` device entry.
- `_AS510_0421` telemetry layout — inherits the C1000X (`_AS220`) `0421`/`0900`
  field map and extends it with S5000-specific fields; used for both the `0421`
  (status) and `0900` (command-response) message types.
- Command mapping for the AS510:
  - `0057` — realtime trigger (pulls a status push; the S5000 has no periodic push).
  - `0100` — status request, with per-command field maps for: AC output switch /
    timer / timeout-minutes, AC charge limit, AC fast-charge switch, display
    switch / mode / timeout, temperature unit, device timeout, port memory,
    SOC limits, backup SOC, outage alert, and the output / custom / silent
    schedules.
  - `0421` / `0900` — telemetry (`_AS510_0421`).

### 2. MQTT control setters — `src/anker_solix_api/mqtt_pps.py`

New convenience methods (each wraps the mapped command and reads back via
telemetry):

| Method | Function |
|---|---|
| `set_max_soc` / `set_min_soc` | charge/discharge SOC bounds (`soc_limits`) |
| `set_backup_soc` | backup reserve level + enable switch |
| `set_outage_alert` | grid-outage alert toggle |
| `set_silent_mode` | silent charging toggle |
| `set_output_schedule` | AC output schedule (≤ 5 slots; dict schema → `convert_pps_output_schedule`) |

Existing PPS setters (display, AC output, charge limit, temperature unit, port
memory, device timeout, …) now drive the AS510 through the new mapping. One import
line is consolidated (`convert_pps_output_schedule`, `next_occurrence`).

### 3. REST endpoints — `src/anker_solix_api/api.py`

New methods:

| Method | Function |
|---|---|
| `get_ems_mode` / `set_ems_mode` | read/write the Time-of-Use / EMS schedule for a standalone PPS (seasonal `use_time` schema) |
| `enable_storm_guard` | storm-guard (auto disaster-preparedness) toggle |

### 4. Endpoint registry — `src/anker_solix_api/apitypes.py`

- New endpoints: `get_ems_mode`, `set_ems_mode` (`power_service/v2/ems/*`).
- Matching `fromFile` cache file-prefix entries for the new endpoints.

## Scope notes

- Purely additive; the only edit to existing code is one consolidated import.
- Covers the standalone S5000; site-coupled / hybrid features are out of scope.
- **Device location read** (`charging_common_svc/location/get`) was implemented and
  verified live but **intentionally left out** — it is read-only (no location write
  exists) and not needed for control. Endpoint details remain in
  `docs/API_DISCOVERY_FINDINGS.md`.
