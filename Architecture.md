# Architecture

Developer reference for the integration's code structure, API details and data flow.

---

## Directory structure

```
custom_components/sunsynk/
├── __init__.py          — Entry setup/teardown, services and their permission checks, migrations, dashboard registration
├── manifest.json        — Integration metadata (version, dependencies)
├── config_flow.py       — Config Flow UI (initial setup + options)
├── coordinator.py       — SunsynkCoordinator + SolarForecastCoordinator
├── const.py             — Constants, sensor entity descriptions
├── sensor.py            — Sensor platform (static + dynamic + forecast sensors)
├── number.py            — Number platform (writable numeric settings)
├── switch.py            — Switch platform (writable boolean settings)
├── text.py              — Text platform (writable time slot times)
├── tariff.py            — TariffChargingManager (Tariff Manager)
├── virtual_slots.py     — VirtualSlotScheduler (Virtual Slot Scheduler)
├── current_limits.py    — Inverter Max A and BMS limits, shared in a parallel group
├── write_validation.py  — Validation of every value written to an inverter
├── calibration.py       — Self-calibrating monthly solar performance ratio
├── diagnostics.py       — Diagnostics download (redacted)
├── repairs.py           — Repair flows
├── helpers.py           — build_device_info() and shared helpers
├── dashboard.py         — build_dashboard() — generates Lovelace config dict (opt-in)
├── select.py            — *2.1:* System Work Mode and Energy Mode selects
├── price_plan.py        — *2.1:* reading prices ahead and picking the slots to buy and sell in
├── battery_helpers.py   — *2.1:* Battery Energy, Max Charge / Discharge Power, Time to Full / Reserve
├── backup.py            — *2.1:* settings backup and restore
├── services.yaml        — Action (service) definitions
├── strings.json         — UI strings (used by HA at dev time)
├── translations/
│   └── *.json           — UI strings: en, pl, de, fr, af, ru, es, cs, zh-Hans
├── api/
│   ├── __init__.py
│   ├── auth.py          — RSA login + OAuth2 token management
│   └── client.py        — All API endpoint calls
├── deyecloud/           — *2.1:* Deye Cloud client, coordinator and the mapping of its data onto Sunsynk's
└── www/
    └── sunsynk-power-flow-card.js   — Bundled frontend card
```

---

## Data flow

```
HA startup
  └── async_setup_entry()
        ├── Create SunsynkAuth (credentials only, no network call yet)
        ├── Create SunsynkCoordinator
        ├── coordinator.async_config_entry_first_refresh()
        │     └── _async_update_data()
        │           ├── auth.async_get_token()      — RSA login → OAuth2 token
        │           └── client.async_fetch_all()    — 8 parallel GET requests
        ├── (optional) Create SolarForecastCoordinator
        │     └── _async_update_data()
        │           └── GET api.open-meteo.com/v1/forecast
        ├── async_forward_entry_setups() — sensor / number / switch / text
        │     └── each platform's async_setup_entry()
        │           └── async_add_entities()
        ├── Tariff Manager and one Virtual Slot Scheduler per write target
        └── async_create_task(_async_setup_dashboard())   — only if the dashboard option is on
              └── build_dashboard() + Lovelace storage write

Every {refresh_interval} seconds:
  └── SunsynkCoordinator._async_update_data()
        ├── auth.async_get_token()    — cached; re-fetched only on expiry
        └── client.async_fetch_all() — 8 parallel API calls
              → coordinator.data updated
              → all CoordinatorEntity sensors/numbers/switches notified
              → _add_dynamic_sensors() callback fires
                    → registers any newly-discovered MPPT/phase/battery sensors

Every 30 minutes:
  └── SolarForecastCoordinator._async_update_data()
        └── GET api.open-meteo.com/v1/forecast
              → _parse() calculates kWh totals and current-hour values
              → SolarForecastSensor entities updated
```

---

## Authentication (`api/auth.py`)

The Sunsynk API uses a two-step authentication flow:

1. **RSA login:**
   - The client fetches the server's RSA public key from `/api/v1/auth/authenticate` (GET)
   - The password is encrypted with this public key using RSA-OAEP/SHA-256
   - The encrypted payload is POSTed back to the same endpoint
   - Response contains an OAuth2 `access_token` and `expires_in`

2. **Token caching:**
   - The token and expiry time are stored in `SunsynkAuth._token` and `_token_expiry`
   - On each coordinator refresh, `async_get_token()` checks if the token has expired (with a 60-second buffer) and re-fetches only when needed
   - A fresh `aiohttp.ClientSession` is created once per coordinator instance and reused

`SunsynkAuth` is shared between the main coordinator and the write operations in `coordinator.async_write_setting()`.

---

## API client (`api/client.py`)

`SunsynkClient` wraps all API calls. `async_fetch_all()` fires all 9 endpoint calls concurrently using `asyncio.gather()`:

| Method | Endpoint | Key in `coordinator.data[serial]` |
|---|---|---|
| `async_get_inverter` | `GET /api/v1/inverter/{sn}` | `inverter` |
| `async_get_pv` | `GET /api/v1/inverter/{sn}/realtime/input` | `pv` |
| `async_get_grid` | `GET /api/v1/inverter/grid/{sn}/realtime` | `grid` |
| `async_get_battery` | `GET /api/v1/inverter/battery/{sn}/realtime` | `battery` |
| `async_get_load` | `GET /api/v1/inverter/load/{sn}/realtime` | `load` |
| `async_get_output` | `GET /api/v1/inverter/{sn}/realtime/output` | `output` |
| `async_get_temp` | `GET /api/v1/inverter/{sn}/output/day` | `temp` |
| `async_get_settings` | `GET /api/v1/common/setting/{sn}/read` | `settings` |
| `async_get_flow_data` | `GET /api/v1/inverter/{sn}/flow` | `flow` |

`async_get_plant_info` (`GET /api/v1/plant/{plantId}`, requires a `lan` query param the API otherwise rejects with a 400) is fetched separately, once `inverter.plant.id` is known — see `_async_update_data()` below.

*2.1:* the Sunsynk batteries the cloud lists, for the Battery Pack sensors, are read separately too, into `coordinator.data[serial]["packs"]`: `GET /api/v1/batteries?invSn={sn}` (the banks, read again every hour), `GET /api/v1/batteries/{id}/slave` (each bank's packs, by the bank's numeric `id`) and `GET /api/v1/battery/{sn}/realtime` (each bank's and pack's readings, on every update). A failed read keeps the last readings.

Writing a setting: `POST /api/v1/common/setting/{sn}/set` with the full settings-group payload — Sunsynk requires certain related keys to be written together or it treats the ones left out as blanked. See "Settings-group payload scoping" below for exactly which keys travel together: since 2.0.0-beta.6, the whole portal page, as the portal sends it.

---

## Coordinator (`coordinator.py`)

### SunsynkCoordinator

Extends `DataUpdateCoordinator[dict[str, dict[str, Any]]]`. The data dict is:

```python
{
  "SN123456": {
    "inverter": { ... },   # from async_get_inverter
    "pv":       { ... },   # from async_get_pv
    "grid":     { ... },   # from async_get_grid
    "battery":  { ... },   # from async_get_battery
    "load":     { ... },   # from async_get_load
    "output":   { ... },   # from async_get_output
    "temp":     { ... },   # from async_get_temp
    "settings": { ... },   # from async_get_settings
    "flow":     { ... },   # from async_get_flow_data
    "plant":    { ... },   # from async_get_plant_info, {} if no plant linked
  },
  "SN789012": { ... },
}
```

If a single serial's fetch fails, the coordinator keeps the previous data for that serial and logs an error — other serials continue updating normally.

`async_write_setting(serial, key, value)` / `async_write_settings(serial, settings)`:
1. Validates the whole batch (`write_validation.py`) before anything is queued, so one bad value can't let its siblings through.
2. Resolves the write target via `resolve_write_target()` — see "Parallel/multi-inverter write redirect" below.
3. Queues the batch per target. Calls made in the same event-loop turn are coalesced, and a per-target lock serialises services, entities, Tariff Manager and Virtual Slot Scheduler writes.
4. Reads the inverter's settings fresh (read-modify-write) and builds each settings group's payload from them, plus the values written but not yet confirmed — see "Settings-group payload scoping" below. *Since 2.0.0-rc.1*, if that fresh read fails or comes back empty, a group is never rebuilt from the poll cache: the write fails and is retried, so a change made in the Sunsynk app isn't undone. A setting written on its own (no group) still goes out.
5. Writes each group's payload to the API and updates `coordinator.data` immediately (not waiting on the debounced refresh — see the regression test docstring at the top of `tests/test_coordinator.py`).
6. Confirms the write in the background — see "Write verification and resending" below.

#### Write verification and resending

- **Background reads** at `_VERIFY_WRITE_OFFSETS` = 5, 10, 15, 30 and 60 s after the write, stopping at the first that matches (*since 2.0.0-beta.2*; it used to be one read after 2 s). The write endpoint acknowledges before a command has necessarily reached the inverter, and a single Deye inverter (#31) still reported the previous value 2 s after every write but had applied it minutes later. Comparison (`_values_match()`) tolerates the API's own quirks: booleans echoed as `"true"`/`"false"` against the `1`/`0` sent, numbers with inconsistent string formatting.
- **Lost writes are sent again** (*since 2.0.0-beta.18*). A value still not applied after the last read, while the inverter still reports the value from before the write, was lost rather than refused: two writes close together can cross. It is resent up to `_MAX_RESENDS` = 3 times. A different value by then means something else changed it (e.g. the Sunsynk app) and it's left alone.
- **Only then a Repair:** `setting_write_mismatch_{serial}_{key}` via `homeassistant.helpers.issue_registry`, cleared by the next confirmed write of that setting.
- **Unconfirmed values are held** over polls until confirmed, so a later write to the same page never sends an old value back.

#### Settings-group payload scoping

*Since 2.0.0-beta.6.* The Sunsynk cloud API is unofficial and undocumented. The groups below follow what the Sunsynk portal itself sends, cross-checked against two independent open-source clients: the openHAB Sunsynk binding (`SettingsCommand.java`) and the solarsynkv3 add-on (`settingsmanager.py`). Both build each write from the inverter's current settings and send the whole page.

| Group | Constant (`const.py`) | Fields | Sent when you change |
|---|---|---|---|
| **System Mode page** | `SYSTEM_MODE_PAYLOAD_KEYS` | Everything on the portal's System Mode page, 52 fields plus `sellTime{n}on` where the inverter reports it: `safetyType`, `battMode`, `solarSell`, `pvMaxLimit`, `energyMode`, `peakAndVallery`, `sysWorkMode`, `zeroExportPower`, `solarMaxSellPower`, the seven weekday flags, and for each of the six slots `time{n}on`, `genTime{n}on`, `sellTime{n}`, `cap{n}`, `sellTime{n}Pac`, `sellTime{n}Volt` | any of those fields |
| **Battery page** | `BATTERY_SETTING_KEYS` | battery and generator-charge settings, plus `chargeCurrent`, `dischargeCurrent`, `chargeVolt`, `dischargeVolt` | any of those fields |
| (none) | — | `allowRemoteControl`, `gridAlwaysOn`, `genOnCap`, `genOffCap` | that field alone |

Rules (the first three confirmed on a live inverter by [Predbat](https://github.com/springfall2008/batpred), `apps/predbat/sunsynk_const.py`):
- **Send exactly the System Mode group.** Posting the full ~350-field settings object is accepted and silently ignored.
- **Every slot's sell flag must be in the request.** If it's missing, the API drops `time{n}on` and keeps the rest. The flag is `sellTime{n}En` (`"0"`/`"1"`) on Deye inverters and `sellTime{n}on` on some Sunsynk models; send only the one the inverter reports. (1.9.4 renamed it to `sellTime{n}on`, which broke Grid Charge switches on Deye: #26, #31, #32, #33.)
- **Send each value in the form the inverter reports it.** A flag sent as `1` or a bare JSON boolean when the read-back says `"true"` is silently dropped. Deye reports everything as text (`"true"`, `"10"`, `"17:00"`); some Sunsynk models report real booleans and numbers. `SunsynkCoordinator._as_reported()` encodes changed values to match.
- **Never write `time{n}On`** (capital O). It's derived by the server.
- **Read the settings immediately before writing** (read-modify-write), as Predbat and ha_sunsynk do, then change only the requested fields. Building on the poll cache would send back, and undo, anything changed in the Sunsynk app since the last poll. Values written but not yet confirmed are kept over the fresh read.
- **The cloud acknowledges a write before the dongle collects it.** Predbat only warns after about 45 minutes of disagreement; we confirm for up to 60 s and raise a Repair after that, so a very slow dongle can still show a false warning that clears on the next confirmed write.
- **Never mix the two pages in one request.** The solarsynkv3 documentation states it explicitly, and the coordinator splits a coalesced batch per group.
- **Fields you didn't change are sent exactly as the inverter last reported them** (e.g. `"true"`, `"17:00"`), after a safety check. Only the changed fields are normalised.
- **Unconfirmed writes are held** over polls until the inverter confirms them (up to 60 s), so the full page never sends back an old value of a field you just changed.

History:
- **1.9.5** narrowed a slot change to that slot's own fields, because on a parallel system a full page kept resending a stale start time from another slot, and the extra writes visibly desynced master and slave ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21)).
- Several single Deye inverters then acknowledged Grid Charge slot changes but never applied them ([#26](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/26), [#31](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/31), [#32](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/32)). Adding just the slot's `genTime{n}on` (beta.5) didn't help.
- **2.0.0-beta.6** went back to the full page. Both #21 causes are now fixed at the source: unconfirmed values are held, so stale siblings are never resent, and parallel groups are recognised, so only the master is written. The Virtual Slot Scheduler also sends its changes to all six slots as one request (*since 2.0.0-beta.16*; before, slots 1 and 6 and slot 2's start).

Open questions: we have no reference for which page `chargeCurrent`/`dischargeCurrent`/`chargeVolt`/`dischargeVolt` and the four ungrouped fields belong to. Neither reference client writes them. A debug log (`custom_components.sunsynk: debug`) shows exactly which fields each write sent.

#### Parallel/multi-inverter write redirect

Two cooperating mechanisms, both keyed off `parallel` / `equipMode` (0 = slave, 1 = master). *Since 1.9.11 / 2.0.0-beta.8* these are read from the **settings** payload, where the Sunsynk API actually reports them; the inverter info the code used to read never had them, so parallel groups weren't recognised before. *Since 2.0.0-beta.12* a slave is only routed to a master on its own plant (`inverter.plant.id`), and not redirected at all if more than one master qualifies. *Since 2.0.0-rc.1* the last confirmed role of each inverter is kept in `_known_roles`, so a failed settings read doesn't make a slave a write target of its own for one refresh.

- **`resolve_write_target(serial)`** (wrapped by `_resolve_parallel_write_target`) — called unconditionally at the top of every `async_write_setting()`. If `serial` is a parallel slave, returns its group's master's serial instead; otherwise returns `serial` unchanged. This is the actual redirect — it's what makes it safe to write to *any* serial, including one the user picked directly (e.g. toggling a manual switch/number entity exposed for the slave's own device).
- **`coordinator.write_target_serials`** (property) — `coordinator.serials` with any parallel slave that has a master to cover it collapsed into that master. Every write *loop* in this codebase (Tariff Manager, Virtual Slot Scheduler) iterates this instead of `serials` directly. Without it, a loop iterating both a slave and its master would call `async_write_setting()` twice for the same setting — once via the slave (silently redirected to the master by the mechanism above) and once via the master directly — landing two writes on the master in quick succession, which was itself enough to make it intermittently reject/revert one of them (fixed in 1.9.3).

These aren't redundant: `write_target_serials` is what write *loops* should iterate (so the master is never asked twice), while `_resolve_parallel_write_target` is the unconditional safety net inside the single-setting write path itself, catching every caller — including ones that don't go through a loop at all.

Both exist because a parallel slave doesn't independently retain *any* setting — the master periodically re-syncs it — confirmed by a reporter writing directly on the Sunsynk portal (bypassing this integration) and watching a slave's value silently revert to the master's within 10-15 seconds.

### SolarForecastCoordinator

Extends `DataUpdateCoordinator[dict[str, Any]]`. Fetches a single Open-Meteo URL and returns:

```python
{
  "today_kwh":    12.4,   # estimated kWh for today
  "tomorrow_kwh": 8.7,    # estimated kWh for tomorrow
  "cloud_cover":  35.0,   # % for current hour
  "precipitation": 0.0,   # mm for current hour
  "ghi":          520.0,  # W/m² for current hour
  "dni":          680.0,  # W/m² for current hour
}
```

The kWh calculation iterates over all hourly time slots, filters by date (today / tomorrow), and sums `GHI_wh_m2 / 1000 * panel_kwp * performance_ratio`. The current-hour values are found by matching the local wall-clock hour to the ISO timestamp list from the API.

---

## Sensor platform (`sensor.py`)

### Static sensors

`ALL_STATIC_SENSORS` is a tuple of `SunsynkSensorEntityDescription` instances defined in `const.py`. Each description has:
- `key` — unique identifier, used as part of `unique_id`
- `endpoint` — which key in `coordinator.data[serial]` to read from
- `data_key` — dot-notation path within that endpoint dict (e.g. `"pvIV.0.ppv"`)

`SunsynkSensor.native_value` resolves the dot-notation path via `_resolve_value()`.

### Dynamic sensors

`_build_dynamic_descriptions()` is called after each coordinator update via a listener callback. It inspects the live data to determine how many MPPT strings, phases, battery slots and (*2.1*) Battery Packs exist, then creates and registers new `SunsynkSensor` entities for any that haven't been seen before.

### Forecast sensors

`SolarForecastSensor` is a separate `CoordinatorEntity` backed by `SolarForecastCoordinator`. The `forecast_key` field in `ForecastSensorDescription` maps directly to a key in the coordinator's data dict.

---

## Virtual Slot Scheduler (`virtual_slots.py`)

Full user-facing explanation: [Virtual-Slot-Scheduler](Virtual-Slot-Scheduler). This section is the code-level map.

- **`VirtualSlot`** (frozen dataclass) — one user-defined window (`slot_id` 1-10, `start`/`end` `HH:MM`, `mode`, `weekdays`, `current`, `target_soc`, `sell_power`, `priority`, `enabled`). `window_containing(now)` and `next_start_after(after)` do the actual calendar math (weekday-aware, midnight-wrap-aware via `_duration_minutes`).
- **`Resolution`** — what should be in force on a physical slot: `mode`, `current`, `target_soc`, `sell_power`, `source` (`"price_override"` / `"virtual_slot:<id>"` / `"none"`).
- **`VirtualSlotScheduler._resolve_virtual(at)`** — picks the highest-priority `VirtualSlot` whose window contains `at` (ties: shorter duration, then lowest `slot_id`), and separately computes `next_boundary` (earliest point the answer could change) by taking the min of the chosen slot's own window end and every *other* enabled slot's next start.
- **`_resolve_override()`** — reads `TariffChargingManager.is_charging_active` / `is_discharging_active`, if a manager is configured. Takes priority over `_resolve_virtual()` when active.
- **`_plan(now)`** builds a `_TickPlan`: calls both resolvers above, then assigns (active, upcoming) to (slot 1, slot 6) by comparing their `HH:MM` strings — the smaller one is always slot 1's `start`, per the module docstring's chronological-ordering rationale. Slots 2–5 get slot 6's resolution and start. Returns `slot1`/`slot1_start`/`slot6`/`slot6_start`/`active_resolution`/`active_physical`/`next_boundary`.
- **`_async_tick()`** — returns early while `TariffChargingManager.is_busy` (part-way through a change, e.g. idle between stopping a charge and starting a discharge in the same second; *since 2.0.0-beta.18*). With nothing to do (`_has_work()` false) it stands by: your own timer is in place and the capture follows it. Otherwise it takes over (`_async_take_over()`) and:
  - `_write_window_if_changed(1, plan.slot1, plan.slot1_start)` and `_write_window_if_changed(n, plan.slot6, plan.slot6_start)` for n = 2…6 — writes `on` (Grid Charge, ticked only for a charge window) / `cap` / `pac` / `start` / sell flag (via `_PHYSICAL_KEYS[n]`) only if the tuple differs from `_last_written[n]`. Started together, they go out as one System Mode request. Once a write is confirmed, a slot the inverter reports differently is written again, at most `_MAX_REWRITES` = 3 times for the same window (`_rewrites`).
  - `_apply_current_if_changed(plan.active_resolution)` — writes `chargeCurrent`/`dischargeCurrent` (or restores the normal currents on idle) only if `(key, value)` differs from `_last_current_key`. Skipped entirely while a price override is active — `TariffChargingManager` owns those registers then. The directions it still has to put back are tracked in `_currents_to_restore` (*since 2.0.0-rc.1*).
- **`_async_bootstrap()`** (on enable or after a restart) — captures your timer if there is no capture; if the scheduler was standing by when saved, takes the timer the inverter has now rather than the saved copy (*since 2.0.0-rc.1*); with a capture from while it owned the timer, puts yours back first. Then ticks.
- **`_async_shutdown()`** (on disable) — writes back the captured timer (all six slots) and the normal currents, unless it was standing by; checks the inverter then reports your timer (`_async_check_restore()`), retrying up to `_MAX_REWRITES` times and notifying if it can't.

Persistence: stored via `homeassistant.helpers.storage.Store`, one per write target, saved in `_async_persist()`: the slot definitions, the switch state, the capture of your timer (`original_settings`), a pending current restore, `written_layout` (what it last wrote, used to check a put-back), `currents_to_restore` and `owns_timer` (whether it had taken the slots over). The "last written" caches aren't persisted — a restart just means one extra write cycle on the next tick.

---

## Dashboard generation (`dashboard.py`)

`build_dashboard(prefix, eid, forecast_eid)` returns a pure Python dict representing a complete Lovelace dashboard configuration. No YAML parsing — it produces the dict directly so it can be serialised by HA's Lovelace storage system.

- `prefix` — slugified device alias, used as fallback when entity registry lookup fails
- `eid(key)` — looks up the actual `entity_id` from HA's entity registry by `unique_id` suffix; returns `None` for optional entities that aren't registered
- `forecast_eid(key)` — same lookup for forecast entities; `None` if forecast is not configured

The `has_forecast` flag controls whether forecast cards are included. This prevents dead/unavailable entity references in the dashboard when forecast is not set up.

`__init__.py`'s `_async_setup_dashboard()` is called as a background task after platform setup completes, ensuring all entities are already registered in the entity registry before the dashboard is generated.

---

## hass.data layout

```python
hass.data[DOMAIN] = {
    "{entry_id}":           SunsynkCoordinator,
    "{entry_id}_forecast":  SolarForecastCoordinator,      # only if configured
    "{entry_id}_tariff":    TariffChargingManager,         # only if a price sensor is set
    "{entry_id}_vslots":    {serial: VirtualSlotScheduler}, # one per write target
}
```

---

## Adding a new sensor

1. Add a `SunsynkSensorEntityDescription` entry to the appropriate tuple in `const.py` (e.g. `BATTERY_SENSORS`)
2. Set `endpoint` to the API response key and `data_key` to the dot-notation path within that response
3. If the value comes from a nested list, use dot-notation like `"pvIV.0.ppv"` — `_resolve_value()` handles list indexing automatically

No other changes are needed. The sensor is automatically picked up by `ALL_STATIC_SENSORS` and registered on next startup.

## Adding a new writable setting

1. Add a `NumberEntityDescription` or `SwitchEntityDescription` to `number.py` or `switch.py`
2. Set the `setting_key` to match the exact Sunsynk API setting field name — **verify it against a real settings dump if at all possible**, not just naming convention. `sellTime{n}En` looked like a reasonable guess and doesn't exist; the real field, `sellTime{n}on`, only surfaced from a reporter's own raw API dump (#21/1.9.4).
3. If the setting belongs to a portal page, add its key to that page's group in `const.py`: `BATTERY_SETTING_KEYS`, or for the System Mode page `SYSTEM_MODE_SETTING_KEYS` (global) or `SLOT_SETTING_KEY_GROUPS` (a new per-slot field). Both System Mode constants end up in the one `SYSTEM_MODE_PAYLOAD_KEYS` set that's written as a whole. See "Settings-group payload scoping" above.
4. If unsure whether grouping is even needed, don't guess — a key with no group (the fallback in `async_write_setting()`) is written alone, which is exactly what caused the #21 sell-permission bug when it turned out grouping *was* required. When in doubt, test against real hardware or ask a reporter with the relevant setup to confirm.
