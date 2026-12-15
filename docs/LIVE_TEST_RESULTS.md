# Live Control Verification — AS510 (S5000)

Device `<SN>`, firmware `1.0.3.9`, verified **2026-12-13** through the
library's own implemented features against the real device.

Every control below was exercised **write → read-back → restore** against the live
device. The "Evidence" line in each record is the actual observed telemetry read-back.

## Method

- **Transport rule:** API-write features tested over REST only; MQTT-only features
  tested over the cloud MQTT broker only. No cross-transport.
- **Path:** the library reaches the device through Anker's cloud
  (`ankerpower-api.anker.com` REST + `aiot-mqtt-us.anker.com:8883` MQTT). The device is
  not LAN-reachable from the test host; this is irrelevant — it connects out to the cloud.
- **Read-back source:** live MQTT telemetry into the factory `SolixMqttDevicePps`
  (`md.get_status()`).
- **Discipline:** read baseline → write a *different* valid value → wait for the device to
  echo it → assert → **restore baseline** → confirm. Restore in `finally`.
- **Critical operational fact:** the device has **no periodic telemetry push**
  (`mqtt_status_interval: 0`). Telemetry only flows while the device is in realtime mode,
  which is started with `realtime_trigger(timeout=N)`. **Every read-back loop must call
  `realtime_trigger`** or `get_status()` stays empty. `realtime_trigger` returns `{}` (the
  ack is not parsed) but the device does push.

## Summary

| # | Control | Setter / method | Transport | Result |
|---|---|---|---|---|
| 1 | Temperature unit | `set_temp_unit` | MQTT | PASS |
| 2 | Output port memory | `set_port_memory` | MQTT | PASS |
| 3 | Grid outage alert | `set_outage_alert` | MQTT | PASS |
| 4 | Backup reserve toggle | `set_backup_soc(enabled=)` | MQTT | PASS |
| 5 | Backup reserve level | `set_backup_soc(backup_soc=)` | MQTT | PASS |
| 6 | SOC max | `set_max_soc` | MQTT | PASS |
| 7 | SOC min | `set_min_soc` | MQTT | PASS |
| 8 | Device timeout | `set_device_timeout` | MQTT | PASS |
| 9 | Display brightness | `set_display(mode=)` | MQTT | PASS |
| 10 | Display timeout | `set_display(timeout_seconds=)` | MQTT | PASS |
| 11 | Display power | `set_display(enabled=)` | MQTT | PASS |
| 12 | Smart AC output timeout | `run_command(ac_output_timeout_minutes)` | MQTT | PASS |
| 13 | AC output on/off | `set_ac_output` | MQTT | PASS |
| 14 | Silent charging | `set_silent_mode` | MQTT | PASS |
| 15 | AC charge limit | `set_charge_limit` | MQTT | PASS |
| 16 | AC output countdown | `run_command(ac_output_timer)` | MQTT | PASS |
| 17 | AC output schedule | `set_output_schedule` *(new)* | MQTT | PASS |
| 18 | TOU mode cycle | `set_ems_mode` | API | PASS |
| 19 | Device location | `get_device_location` *(verified; read-only — method intentionally not shipped)* | API | PASS |
| 20 | Storm-guard support | `get_disaster_support` | API | PASS |
| 21 | Storm-guard toggle | `set_auto_disaster` | API | PASS |
| 22 | Storm-guard status | `get_device_disaster_status` | API | PASS |

## Per-feature test records

### 1. Temperature unit — PASS
- Write `set_temp_unit(unit="celsius")`; read-back `temp_unit_fahrenheit`.
- Baseline `1` → set → **Evidence: `temp_unit_fahrenheit = 0`** → restore
  `set_temp_unit(unit="fahrenheit")` → `1`.

### 2. Output port memory — PASS
- Write `set_port_memory(enabled=False)`; read-back `port_memory_switch`.
- Baseline `1` → set → **Evidence: `port_memory_switch = 0`** → restore `enabled=True` → `1`.

### 3. Grid outage alert — PASS
- Write `set_outage_alert(enabled=True)`; read-back `outage_alert_switch`.
- Baseline `0` → set → **Evidence: `outage_alert_switch = 1`** → restore `enabled=False` → `0`.

### 4. Backup reserve toggle — PASS
- Write `set_backup_soc(enabled=False)`; read-back `backup_soc_switch`.
- Baseline `1` → set → **Evidence: `backup_soc_switch = 0`** → restore `enabled=True` → `1`.

### 5. Backup reserve level — PASS
- Write `set_backup_soc(backup_soc=50)`; read-back `backup_soc`.
- Baseline `40` → set → **Evidence: `backup_soc = 50`** → restore `backup_soc=40` → `40`.

### 6. SOC max — PASS
- Write `set_max_soc(max_soc=85)`; read-back `max_soc` (string-typed).
- Baseline `80` → set → **Evidence: `max_soc = 85`** → restore `80` → `80`.

### 7. SOC min — PASS
- Write `set_min_soc(min_soc=5)`; read-back `power_cutoff` (the telemetry key for min SOC).
- Baseline `20` → set → **Evidence: `power_cutoff = 5`** → restore `20` → `20`.

### 8. Device timeout — PASS
- Write `set_device_timeout(timeout_minutes=30)`; read-back `device_timeout_minutes`.
- Baseline `0` → set → **Evidence: `device_timeout_minutes = 30`** → restore `0` → `0`.

### 9. Display brightness — PASS
- Write `set_display(mode=1)`; read-back `display_mode`.
- Baseline `3` → set → **Evidence: `display_mode = 1`** → restore `3` → `3`.

### 10. Display timeout — PASS
- Write `set_display(timeout_seconds=60)`; read-back `display_timeout_seconds`.
- Baseline `30` → set → **Evidence: `display_timeout_seconds = 60`** → restore `30` → `30`.

### 11. Display power — PASS
- Write `set_display(enabled=True)`; read-back `display_switch`.
- Baseline `0` → set → **Evidence: `display_switch = 1`** → restore `enabled=False` → `0`.

### 12. Smart AC output timeout — PASS
- Write `run_command(ac_output_timeout_minutes, value=15)`; read-back `ac_output_timeout_minutes`.
- Baseline `0` → set → **Evidence: `ac_output_timeout_minutes = 15`** → restore `0` → `0`.

### 13. AC output on/off — PASS
- Write `set_ac_output(enabled=False)`; read-back `ac_output_power_switch`.
- Baseline `1` → set → **Evidence: `ac_output_power_switch = 0`** → restore `enabled=True` → `1`.

### 14. Silent charging — PASS
- Write `set_silent_mode(enabled=True, weekdays=[all], start_minutes=0, end_minutes=1439)`;
  read-back `silent_mode_switch`.
- Baseline `0` → set → **Evidence: `silent_mode_switch = 1`** → restore `enabled=False` → `0`.

### 15. AC charge limit — PASS
- Write `set_charge_limit(max_watts=1000)`; read-back `ac_input_limit` (string-typed).
- Baseline `1170` → set → **Evidence: `ac_input_limit = 1000`** → restore via
  `run_command(ac_charge_limit, value=1170)` → `1170`.
- Note: setter step is 100 W; the device's 1170 baseline is only reproducible via the raw
  command (see Findings #5).

### 16. AC output countdown — PASS
- Write `run_command(ac_output_timer, value=300)`; read-back `ac_output_timer_seconds`.
- Baseline `0` → set → **Evidence: `ac_output_timer_seconds = 300`** → restore `0` → `0`.
- Note: step is 300 s; `value=120` was rejected/clamped to 0 (see Findings #6).

### 17. AC output schedule — PASS *(newly implemented setter)*
- Write `set_output_schedule({"slots":[{"active":True,"weekdays":["all"],"switch":1,"time":"07:30"}]})`;
  read-back `ac_output_schedule` (telemetry tag `de`).
- Baseline `{}` (no schedule) → set → **Evidence:
  `{'slots': [{'active': True, 'weekdays': ['mon','tue','wed','thu','fri','sat','sun'], 'switch': 1, 'time': '07:30'}]}`**
  → restore `{"slots": []}` → `{}`.
- The `weekdays: ["all"]` input normalizes to all seven days on read-back.

### 18. TOU mode cycle — PASS
- Write `set_ems_mode(modeType=12, subMode={battery_reserve:0})`; read-back
  `get_ems_mode().mode_type`.
- Baseline `mode_type=5`, 2 seasons → set 12 → **Evidence: `mode_type = 12`** → restore
  `set_ems_mode(modeType=5, useTime=<baseline>)` → **Evidence: `mode_type = 5`, 2 seasons**.
- Re-verified 2026-12-14 with explicit plan-survival check: bare mode-12 write
  (`mode_type` + `sub_mode` only, no `use_time`/`custom_rate_plan_info`) → read-back
  **`use_time` = 2 seasons, `custom_rate_plan_info` present** → restore byte-identical
  to baseline. Bare mode-12 toggle preserves both plan stores (see
  API_DISCOVERY_FINDINGS.md, Mode Relationships / Destructive Combinations).

### 19. Device location — PASS
- Read `get_device_location()`.
- **Evidence: returns a populated `identifier_location` (country `US`) plus a
  `default_location`; address/coordinate values intentionally redacted.**
- **Decision:** this endpoint is **read-only** (no location write exists in the library).
  The method was verified working but **intentionally not shipped** — it is not needed for
  device control. Endpoint details remain in `docs/API_DISCOVERY_FINDINGS.md`.

### 20. Storm-guard support — PASS
- Read `get_disaster_support(id_type=1)`.
- **Evidence: `support_auto_disaster = True`.**

### 21. Storm-guard toggle — PASS
- Write `set_auto_disaster(id_type=1, enable=True)`; read-back
  `get_device_disaster().auto_disaster_switch`.
- Baseline `False` → set → **Evidence: `auto_disaster_switch = True`** → restore
  `enable=False` → **Evidence: `auto_disaster_switch = False`**.

### 22. Storm-guard status — PASS
- Read `get_device_disaster_status(id_type=1)`.
- **Evidence: `auto_disaster_status = 2` (inactive), `manual_disaster_status = 2`.**

### 23. EMS mode toggles without `sub_mode` — PASS *(2026-12-15)*
- Raw `set_ems_mode` payloads omitting `sub_mode` entirely, exercising every toggle
  direction: 3→5 (with `use_time`), 3→12 (bare), 5→3 (with `custom_rate_plan_info`),
  12→3 (with custom plan), 12→5 (with `use_time`).
- **Evidence: every write code 0; mode changed as requested; `use_time` and
  `custom_rate_plan_info` both read back byte-identical after each toggle.**
  `sub_mode` is optional on every mode and every direction.

### 24. EMS `battery_reserve` is a no-op on the AS510 — PASS *(2026-12-15)*
- Baseline: `get_ems_mode.sub_mode.battery_reserve = 0`, MQTT telemetry `backup_soc = 40`.
- Write `mode_type: 3` + plans + `sub_mode.battery_reserve = 50` → code 0 →
  **Evidence: EMS read-back `battery_reserve = 0` (not persisted) and telemetry
  `backup_soc = 40` (untouched).** The device's Backup Reserve lives on the MQTT path
  (`0103 backup_soc`/`backup_soc_switch`); the EMS field is inert on this device class.

## Findings

1. **`realtime_trigger` is mandatory for read-back.** No periodic push; without it
   `get_status()` is empty and any set/restore silently "fails" to confirm.
2. **Several telemetry fields are string-typed** (`max_soc`, `backup_soc`, `power_cutoff`,
   `ac_input_limit`, `ac_output_timer_seconds`). Compare with `str(value) == str(target)`.
3. **`soc_limits` (0101) carries both `max_soc` and `min_soc`.** `set_max_soc` auto-fills
   `min_soc` from the cached `power_cutoff` (and vice-versa). If the counterpart is not yet
   cached (fresh session, no telemetry) the command raises. Wait for telemetry first.
4. **`min_soc` read-back lands under `power_cutoff`**, not `min_soc`. Read both keys.
5. **`set_charge_limit` step is 100 W**, but the device uses 10 W steps (baseline 1170).
   Restore 1170 with `run_command(ac_charge_limit, value=1170)` directly.
6. **`ac_output_timer` step is 300 s** (range 0–86400). A non-multiple (e.g. 120) is
   rejected/clamped to 0. The configured value reads back as `ac_output_timer_seconds`.
7. **Storm guard is reversible with read-back.** `set_auto_disaster(enable=bool)` toggles
   `auto_disaster_switch`, confirmed via `get_device_disaster`. Corrects the earlier
   "enable-only, no disable/read-back" note (that was the `type`-based payload).
8. **`set_output_schedule` (new).** The AC output schedule command (`pps_output_schedule`,
   telemetry tag `de`) previously had no convenience setter. Added `set_output_schedule()`
   taking `{"slots":[{active, weekdays, switch, time}]}` (≤5 slots); the existing
   `convert_pps_output_schedule` encodes it. Verified live (record 17).
9. **`set_ems_mode` full write matrix (438 writes, 2026-12-14/15).** Only two destructive
   families (mode 5 without `use_time`; mode 3 without `custom_rate_plan_info`); mode 12
   safe bare in all combos; `sub_mode` optional everywhere; mode 4 and all other accepted
   mode integers are silent no-ops. Full matrix + rules:
   `API_DISCOVERY_FINDINGS.md § Destructive Combinations`.
10. **Code 0 is not proof a write applied.** One rapid-fire run (~60 writes in 40 s after
    two code-10000 rejections) saw every write accepted but none applied for ~40 s.
    Always verify EMS writes by read-back.

## Not live-tested

- OTA (`/app/ota/…`), factory reset, device rename (`up_alias_name`) — no library method.

## Final device state (restored)

`max_soc=80`, `backup_soc=40`, `power_cutoff=20`, `ac_input_limit=1170`, EMS mode 3 with
the original 2-season `use_time` + populated custom plan, storm guard off, output schedule
empty, display/timeout/units/countdown all at baseline.
