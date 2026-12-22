Follow-up to today's AS510 MQTT updates (`403a63c`, `acfe5ab`) — consolidated verification notes from a 151-frame capture today (fw 1.0.3.9), plus answers to the open questions raised on #384/#385.

### 1. d9 backup/TOU block — full verified byte map

The new absolute-position mapping matches everything measured. Complete reference, including the offsets deliberately left unmapped:

| Byte | Field | Observed | Notes |
|---|---|---|---|
| 00 | `previous_usage_mode` | `5` plan active / `0x0c` idle | Earlier captures read this as `active_tariff`; tariff codes 1/2/3 don't explain the observed `5`, so the rename fits the data at least as well — deferring to the current naming |
| 01 | `usage_mode` | `5` / `0x0c` | Mirrors `005e` `a2` while a plan is active |
| 03–04 | — | always `0` | Charge/discharge SOC placeholders; the real `backup_soc` lives in `a4[30]` |
| 05 | — | slot count (`8`) | Schedule body is not present in the frame — cloud-side only |
| 06 | `backup_status` | `0` | 0 inactive / 1 planned charge / 2 storm guard |
| 07 / 11 | `backup_start/end_timestamp` | `0` when idle | Epoch pair |
| 15 / 19 | `active_backup_*` | mirrors 07 / 11 when running | |
| 23–24 | `active_backup_remaining_minutes` | u16 LE, see §2 | |
| 25–30 | — | zeros | |
| 31–34, 39–42 | — | `0xff` runs | No identifying behavior yet |

Byte-stable across all captures except offset 23–24.

### 2. `active_backup_remaining_minutes` — confirmed, and the "independent of backup end time?" question

- Decodes matching the raw u16 LE bytes at 23:25 on **150/150** d9-bearing frames in today's capture.
- Correlates with `remaining_time_hours × 60` within rounding across 140 frames (13 distinct values, 1019–1291 min); two transition frames show the minutes updating one poll ahead of the hours field.
- Sentinel `0xffff` without an active backup (earlier captures).
- On whether it is independent of the backup end time: **untested** — no capture ever had an active backup window (timestamps all `0`), so minutes-vs-end-time behavior during a real backup has never been observed. In all observed data the minutes track the hours field, not the end timestamp.

### 3. Extraction note: `?`-suffixed names are dropped during consolidation

`update_device_mqtt` merges only non-`?` keys into `mqtt_data`. Harness test on today's frames: all promoted d9 keys present after merge; `tou_mode_schedule?` / `unknown_f0.00?` absent. Naming/descriptors therefore directly gate extraction — relevant to the "missing descriptors" point on #384.

### 4. 0502 kWh conversion sanity check ✓

The `FACTOR: 0.0001` math verifies against live data: window energy raw `296` (0.1 Wh) → `0.0296` kWh × 12 = 355 W ≈ measured `input_power_total_window` `354` W. Per the Dec 19 finding, `c0`/`c1` records are `[TOTAL][AC][DC]` with total = AC + DC exactly; the accumulated totals (`a6`/`b2`) are TOTAL-only.

### 5. Where the cloud reports the accumulated AC/DC breakdown (question from #384)

Probed read-only today against the standalone SN:

- **`device_energy_daily(SN)`** works without a site: per-day `import/export_energy`, `ac_consumed/dc_consumed`, `ac_charged/dc_charged`, `solar_production` (kWh). That is the cloud's AC/DC breakdown — but at **daily granularity only**.
- **`device_energy_analysis(SN)`**: `lifetime_total_import/export` (+ L1/L2/L3) come back as **empty strings** for the standalone AS510 — there is no accumulated/lifetime AC/DC split exposed via the API, only intraday (20-min bucket) or daily trend rows with ac/dc splits.
- Device-side MQTT cumulatives (`a6`/`b2`) are TOTAL-only. The unmapped 0502 counters `b0`/`b1`/`b3` look counter-like (u32-ish LE at payload offset 2; saw `23364` / `103407` / `2500` in one frame) — candidates for a device-side AC/DC split, but they need a multi-frame differential to identify.
**Cloud vs device over a bounded window.** Comparisons are restricted to spans where both sources have reliable data: device cumulative snapshots at Dec 15 08:22 and Dec 22 10:17 (EST), cloud partial-day sums from intraday buckets at both ends, full cloud days in between:

| Window Dec 15 08:22 → Dec 22 10:17 | Device Δ | Cloud Σ | Gap (device − cloud) |
|---|---|---|---|
| Input | 65.319 − 10.560 = **54.759 kWh** | **52.421 kWh** | +2.34 (+4.5%) |
| Output | 52.587 − 5.45 = **47.137 kWh** | **47.589 kWh** | −0.45 (−1.0%) |

Two method notes:

- Intraday (`rangeType="day"`) buckets carry 20-min *average-power* samples (W), not energy — the per-bucket identity `import = ac_charging + dc_charging + pv_input` holds exactly, and daily rows equal Σ(buckets)/3 (verified: Dec 15 → 2.903 ≈ 2.9; Dec 22 → 1.727 ≈ 1.72). Worth documenting, since the field names say `_energy`.
- Earlier device snapshots (Dec 10–13) are deliberately excluded: cloud dailies for Dec 1–14 do not line up with the device-counter progression, and the counter's origin (whether it started at zero at enrollment) is unknown, so any gap there cannot be attributed reliably.

The 20-minute block endpoint is what the app's daily chart plots (discharging Total/AC/USB, charging Total/AC/pV), and the daily rows are derived from the same blocks (Σ/3) — so the cloud's AC/DC breakdown exists at 20-minute and daily granularity, structurally mirroring the device's 300 s `[TOTAL][AC][DC]` window records, but is never accumulated into a lifetime split. A missed block sample reads low and propagates into the daily sum, which matches the device-counts-slightly-more direction observed above.

The ±1–4.5% agreement over the bounded window is consistent with the cloud counting independently from sampled aggregated-value deltas rather than accumulating window energies — the device counted 2.34 kWh more input than the cloud sampled over the same span. The device cumulatives remain the authoritative totals; the cloud exposes no lifetime AC/DC split to compare against.

### 6. Bug: `device_energy_daily` month-boundary crash

In `energy.py` (~line 1513) the month formula `f"{(startDay.month + month) % 12:02d}"` yields month **0** for the second month of any multi-month span (Nov start: `(11+1)%12=0`; December starts fail immediately). Additionally the month count `(endDay.year-startDay.year)*12 + (endDay.month-startDay.month) + 1` goes **negative** across year boundaries (Dec→Jan = −10 → empty `range()` → silently returns `{}`). Only `numDays ≤ 7` (the week branch) avoids the path. Repro:

```python
await api.device_energy_daily(SN, startDay=datetime(2026, 11, 7), numDays=46)
# ValueError: month must be in 1..12, not 0
```

Workaround used for the probes above: call `device_energy_analysis(rangeType="month", startDay, endDay)` directly per month. A fix can be prepared if wanted.

### 7. Unmapped 0502 tag inventory (for chasing the device-side AC/DC split)

From today's capture, payloads stable across frames: `a1` (`0x12`), `a3` (`050301`), `a5/a7/a8/ab/ad` percent-like (lead bytes track solar W / SOC / AC W), `ac/ae/af` zeros, `b0/b1/b3` counter candidates (§5), `c2`. Differential levers available on this unit: AC output on/off, USB/DC load on/off, solar disconnect — happy to run captures if useful.

### Methodology (reproducible)

Capture via the HA integration's `sensor.anker_solix_s5000_last_mqtt_frame` (press `button.*_mqtt_status_request` / `*_realtime_trigger`, poll at 0.5–1 s); decode with `DeviceHexData(model="AS510", hexbytes=...)`; consolidation tested with a bare `AnkerSolixApi.__new__` instance and a stub mqttsession.