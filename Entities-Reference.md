# Entities Reference

Each inverter serial number creates a separate **device** in Home Assistant. All entity IDs follow the pattern:

```
{domain}.{device_name_slug}_{entity_name_slug}
```

Because HA generates the slug from the device alias (set by the inverter or the Sunsynk app), the exact prefix will vary. To find your prefix: go to **Settings → Devices & Services → Sunsynk → your device → any entity** and note the entity ID.

In the tables below, `{prefix}` represents your inverter's entity ID prefix (e.g. `sunsynk` or `my_house_5kw`).

---

## Sensors (read-only)

### PV / Solar

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `sensor.{prefix}_pv_total_power` | PV Total Power | W | Sum of all MPPT strings |
| `sensor.{prefix}_pv_generation_today` | PV Generation Today | kWh | Resets at midnight |
| `sensor.{prefix}_pv_generation_total` | PV Generation Total | kWh | Lifetime total |
| `sensor.{prefix}_pv_grid_tip_power` | PV Grid Tip Power | W | |
| `sensor.{prefix}_pv_mppt_1_power` | PV MPPT 1 Power | W | Dynamic — only created if inverter reports MPPT data |
| `sensor.{prefix}_pv_mppt_1_voltage` | PV MPPT 1 Voltage | V | Dynamic |
| `sensor.{prefix}_pv_mppt_1_current` | PV MPPT 1 Current | A | Dynamic |
| `sensor.{prefix}_pv_mppt_2_power` | PV MPPT 2 Power | W | Dynamic — only if second string exists |
| `sensor.{prefix}_pv_mppt_2_voltage` | PV MPPT 2 Voltage | V | Dynamic |
| `sensor.{prefix}_pv_mppt_2_current` | PV MPPT 2 Current | A | Dynamic |

> **Dynamic sensors** are discovered on the first successful data fetch and registered automatically. If they are missing after first setup, reload the integration.

### Battery

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `sensor.{prefix}_battery_soc` | Battery SOC | % | State of charge |
| `sensor.{prefix}_battery_bms_soc` | Battery BMS SOC | % | SOC reported by BMS |
| `sensor.{prefix}_battery_power` | Battery Power | W | Positive = discharging, negative = charging |
| `sensor.{prefix}_battery_voltage` | Battery Voltage | V | |
| `sensor.{prefix}_battery_current` | Battery Current | A | |
| `sensor.{prefix}_battery_temperature` | Battery Temperature | °C | |
| `sensor.{prefix}_battery_bms_voltage` | Battery BMS Voltage | V | |
| `sensor.{prefix}_battery_bms_current` | Battery BMS Current | A | |
| `sensor.{prefix}_battery_bms_temperature` | Battery BMS Temperature | °C | |
| `sensor.{prefix}_battery_charge_today` | Battery Charge Today | kWh | |
| `sensor.{prefix}_battery_discharge_today` | Battery Discharge Today | kWh | |
| `sensor.{prefix}_battery_charge_this_month` | Battery Charge This Month | kWh | |
| `sensor.{prefix}_battery_discharge_this_month` | Battery Discharge This Month | kWh | |
| `sensor.{prefix}_battery_charge_this_year` | Battery Charge This Year | kWh | |
| `sensor.{prefix}_battery_discharge_this_year` | Battery Discharge This Year | kWh | |
| `sensor.{prefix}_battery_charge_total` | Battery Charge Total | kWh | Lifetime |
| `sensor.{prefix}_battery_discharge_total` | Battery Discharge Total | kWh | Lifetime |
| `sensor.{prefix}_battery_capacity` | Battery Capacity | Ah | |
| `sensor.{prefix}_battery_type` | Battery Type | — | As the API reports it. Diagnostic |
| `sensor.{prefix}_battery_status` | Battery Status | — | As the API reports it. Diagnostic |
| `sensor.{prefix}_battery_soh` | Battery SOH Estimate | % | ⚠️ **Best-effort estimate**, not a true capacity-based SOH. Computed as `100 - (etotalChg - etotalDischg) / etotalDischg * 100`, clamped to 0–100%. History: this exact formula shipped first, was dropped after a real dump gave 139% (unclamped) since those counters can drift for reasons unrelated to battery health; replaced with `correctCap / capacity` — which then read a flat 100% on two real accounts, including one with genuine measurable wear, so it never actually showed degradation. Reverted to this formula per [issue #14](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/14), where it correctly read 95% on that same aged battery. Output is capped to 0–100% so a diverged-counter account shows a plausible number rather than a meaningless one |
| `sensor.{prefix}_battery_charge_voltage` | Battery Charge Voltage | V | |
| `sensor.{prefix}_battery_discharge_voltage` | Battery Discharge Voltage | V | |
| `sensor.{prefix}_battery_charge_current_limit` | Battery Charge Current Limit | A | |
| `sensor.{prefix}_battery_discharge_current_limit` | Battery Discharge Current Limit | A | |
| `sensor.{prefix}_battery_max_charge_current_limit` | Battery Max Charge Current Limit | A | |
| `sensor.{prefix}_battery_max_discharge_current_limit` | Battery Max Discharge Current Limit | A | |
| `sensor.{prefix}_battery_energy` | Battery Energy | kWh | *2.1 beta.* Energy in the battery now |
| `sensor.{prefix}_battery_max_charge_power` / `…_max_discharge_power` | Battery Max Charge / Discharge Power | W | *2.1 beta.* The current limits in force × battery voltage; also handy for Predbat |
| `sensor.{prefix}_battery_time_to_full` / `…_time_to_reserve` | Battery Time to Full / to Reserve | h | *2.1 beta.* While charging / discharging |
| `sensor.{prefix}_battery_pack_{n}_soc`, `…_soh`, `…_voltage`, `…_current`, `…_power`, `…_temperature`, `…_cycles`, `…_cell_voltage_max`, `…_cell_voltage_min`, `…_cell_voltage_difference`, `…_bms_warning_1`, `…_bms_warning_2`, `…_bms_fault_1`, `…_bms_fault_2` | Battery Pack N … | %, V, A, W, °C, code | *2.1 beta.* Dynamic: each Sunsynk battery bank (pack 1) and pack the cloud lists — see [Battery Pack sensors](Whats-New-in-2.1#battery-pack-sensors) |
| `sensor.{prefix}_battery_warning` | Battery Warning | code | *2.1 beta.* Diagnostic, when the cloud reports it: the inverter's own battery warning code. `0` is clear — see [Battery Pack sensors](Whats-New-in-2.1#battery-pack-sensors) |
| `sensor.{prefix}_battery_1_soc` | Battery 1 SOC | % | Dynamic: only when the cloud reports a non-zero `batteryVolt1` — see [Battery 1 / Battery 2 sensors](Whats-New-in-2.1#battery-1--battery-2-sensors) |
| `sensor.{prefix}_battery_1_voltage` | Battery 1 Voltage | V | Dynamic |
| `sensor.{prefix}_battery_1_current` | Battery 1 Current | A | Dynamic |
| `sensor.{prefix}_battery_1_power` | Battery 1 Power | W | Dynamic |
| `sensor.{prefix}_battery_1_temperature` | Battery 1 Temperature | °C | Dynamic |
| `sensor.{prefix}_battery_2_*` | Battery 2 … | various | Dynamic: only when the cloud reports a non-zero `batteryVolt2` |

### Grid

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `sensor.{prefix}_grid_power` | Grid Power | W | Positive = import, negative = export |
| `sensor.{prefix}_grid_reactive_power` | Grid Reactive Power | W | |
| `sensor.{prefix}_grid_frequency` | Grid Frequency | Hz | |
| `sensor.{prefix}_grid_power_factor` | Grid Power Factor | — | |
| `sensor.{prefix}_grid_import_today` | Grid Import Today | kWh | |
| `sensor.{prefix}_grid_export_today` | Grid Export Today | kWh | |
| `sensor.{prefix}_grid_import_total` | Grid Import Total | kWh | Lifetime |
| `sensor.{prefix}_grid_export_total` | Grid Export Total | kWh | Lifetime |
| `sensor.{prefix}_grid_limiter_total_power` | Grid Limiter Total Power | W | |
| `sensor.{prefix}_grid_status` | Grid Status | — | As the API reports it. Diagnostic |
| `sensor.{prefix}_grid_ac_relay_status` | Grid AC Relay Status | — | As the API reports it (`acRealyStatus`). Diagnostic |
| `sensor.{prefix}_grid_phase_1_voltage` | Grid Phase 1 Voltage | V | Dynamic — 3-phase inverters only |
| `sensor.{prefix}_grid_phase_1_current` | Grid Phase 1 Current | A | Dynamic |
| `sensor.{prefix}_grid_phase_1_power` | Grid Phase 1 Power | W | Dynamic |
| `sensor.{prefix}_grid_phase_2_*` | Grid Phase 2 … | various | Dynamic |
| `sensor.{prefix}_grid_phase_3_*` | Grid Phase 3 … | various | Dynamic |

### Load / Consumption

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `sensor.{prefix}_load_total_power` | Load Total Power | W | |
| `sensor.{prefix}_load_energy_used_today` | Load Energy Used Today | kWh | |
| `sensor.{prefix}_load_total_energy_used` | Load Total Energy Used | kWh | Lifetime |
| `sensor.{prefix}_load_frequency` | Load Frequency | Hz | |
| `sensor.{prefix}_load_ups_power_l1` | Load UPS Power L1 | W | |
| `sensor.{prefix}_load_ups_power_l2` | Load UPS Power L2 | W | |
| `sensor.{prefix}_load_ups_power_l3` | Load UPS Power L3 | W | |
| `sensor.{prefix}_load_ups_total_power` | Load UPS Total Power | W | |
| `sensor.{prefix}_smart_load_status` | Smart Load Status | — | As the API reports it. Diagnostic |
| `sensor.{prefix}_load_phase_1_voltage` | Load Phase 1 Voltage | V | Dynamic — 3-phase inverters only |
| `sensor.{prefix}_load_phase_1_current` | Load Phase 1 Current | A | Dynamic |
| `sensor.{prefix}_load_phase_1_power` | Load Phase 1 Power | W | Dynamic |

### Generator

*Since 1.9.0.* Confirmed against a real SolarEdge-as-microinverter setup wired into the generator port — tracked the vendor app's own reading correctly ([#17](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/17)).

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `sensor.{prefix}_generator_power` | Generator Power | W | Dynamic — only created if the inverter reports a generator wired into its generator port |
| `sensor.{prefix}_micro_inverter_power` | Micro Inverter Power | W | Dynamic — only created if the inverter reports a micro-inverter wired into its generator port |

Both come from the `/flow` endpoint (same data behind the flow diagram in
the Sunsynk Connect app), gated on that endpoint's `existsGen`/`existsMin`
flags respectively. If you've wired a micro-inverter (e.g. SolarEdge) into
the generator port to keep it working in Island mode ([#17](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/17)),
Sunsynk may classify it under either flag depending on your setup — both
sensors are exposed independently so whichever one applies will show up,
rather than guessing which one to expose.

### Inverter Output

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `sensor.{prefix}_inverter_input_power` | Inverter Input Power | W | DC input |
| `sensor.{prefix}_inverter_output_power` | Inverter Output Power | W | AC output |
| `sensor.{prefix}_inverter_output_frequency` | Inverter Output Frequency | Hz | |
| `sensor.{prefix}_inverter_dc_temperature` | Inverter DC Temperature | °C | |
| `sensor.{prefix}_inverter_ac_igbt_temperature` | Inverter AC (IGBT) Temperature | °C | |
| `sensor.{prefix}_inverter_phase_1_voltage` | Inverter Phase 1 Voltage | V | Dynamic — 3-phase only |
| `sensor.{prefix}_inverter_phase_1_current` | Inverter Phase 1 Current | A | Dynamic |
| `sensor.{prefix}_inverter_phase_1_power` | Inverter Phase 1 Power | W | Dynamic |
| `sensor.{prefix}_internal_power` | Internal Power | W | Computed: `pv + grid + battery - load`. Approximates inverter conversion loss — not reported directly by the API. Diagnostic entity |

### Inverter Info (Diagnostic)

These entities are in the **Diagnostic** category and hidden by default in the entity list. They are visible on the device page.

| Entity ID | Friendly Name | Notes |
|---|---|---|
| `sensor.{prefix}_ac_power` | AC Power | |
| `sensor.{prefix}_rated_power` | Rated Power | |
| `sensor.{prefix}_status` | Status | |
| `sensor.{prefix}_run_status` | Run Status | |
| `sensor.{prefix}_serial_number` | Serial Number | |
| `sensor.{prefix}_gsn` | GSN | The dongle's serial number |
| `sensor.{prefix}_type` | Type | As the API reports it |
| `sensor.{prefix}_equipment_type` | Equipment Type | As the API reports it |
| `sensor.{prefix}_communication_type` | Communication Type | As the API reports it |
| `sensor.{prefix}_address` | Address | As the API reports it |
| `sensor.{prefix}_opened` | Opened | As the API reports it |
| `sensor.{prefix}_alias` | Alias | Name set in Sunsynk app |
| `sensor.{prefix}_brand` | Brand | |
| `sensor.{prefix}_model` | Model | |
| `sensor.{prefix}_last_cloud_update` | Last Cloud Update | Timestamp of last inverter upload to cloud |
| `sensor.{prefix}_firmware_master_version` | Firmware Master Version | |
| `sensor.{prefix}_firmware_soft_version` | Firmware Soft Version | |
| `sensor.{prefix}_firmware_hard_version` | Firmware Hard Version | |
| `sensor.{prefix}_firmware_hmi_version` | Firmware HMI Version | |
| `sensor.{prefix}_firmware_bms_version` | Firmware BMS Version | |
| `sensor.{prefix}_firmware_comm_version` | Firmware Comm Version | |
| `sensor.{prefix}_plant_name` | Plant Name | |
| `sensor.{prefix}_generation_today` | Generation Today | kWh — inverter's own counter |
| `sensor.{prefix}_generation_this_month` | Generation This Month | kWh |
| `sensor.{prefix}_generation_this_year` | Generation This Year | kWh |
| `sensor.{prefix}_generation_total` | Generation Total | kWh |
| `sensor.{prefix}_number_of_batteries` | Number of Batteries | |

### Solar Forecast (optional)

See [Solar Forecast](Solar-Forecast) for full details.

| Entity ID | Friendly Name | Unit |
|---|---|---|
| `sensor.solar_forecast_today` | Solar Forecast Today | kWh |
| `sensor.solar_forecast_tomorrow` | Solar Forecast Tomorrow | kWh |
| `sensor.solar_forecast_cloud_cover` | Solar Forecast Cloud Cover | % |
| `sensor.solar_forecast_precipitation` | Solar Forecast Precipitation | mm |
| `sensor.solar_forecast_ghi` | Solar Forecast GHI | W/m² |
| `sensor.solar_forecast_dni` | Solar Forecast DNI | W/m² |
| `sensor.solar_forecast_performance_ratio_calibrated` | Solar Forecast Performance Ratio (Calibrated) | — |

---

## Numbers (writable settings)

Number entities allow you to change inverter settings directly from HA. They appear on the device page under **Controls**.

Changes are written to the inverter via the Sunsynk API. After writing, the integration requests a data refresh to confirm the new value.

### Power / Grid

| Entity ID | Friendly Name | Unit | Range |
|---|---|---|---|
| `number.{prefix}_setting_zero_export_power` | Zero Export Power | W | 0–inverter max |
| `number.{prefix}_setting_solar_max_sell_power` | Solar Max Sell Power | W | 0–inverter max |
| `number.{prefix}_setting_pv_max_limit` | PV Max Limit | W | 0–inverter max — fixed from % in 1.8.3, see [#19](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/19) |
| `number.{prefix}_setting_sell_time_1_power` … `_6_power` | Slot 1–6 Power | W | Per time slot |

### Battery

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `number.{prefix}_setting_battery_shutdown_cap` | Battery Shutdown Capacity | % | SOC at which inverter stops discharging |
| `number.{prefix}_setting_battery_restart_cap` | Battery Restart Capacity | % | SOC at which inverter resumes after shutdown |
| `number.{prefix}_setting_battery_low_cap` | Battery Low Capacity | % | Low battery warning threshold |
| `number.{prefix}_setting_battery_max_current_charge` | Battery Max Charge Current | A | Hard maximum |
| `number.{prefix}_setting_battery_max_current_discharge` | Battery Max Discharge Current | A | Hard maximum |
| `number.{prefix}_setting_charge_current` | Charge Current | A | Active setpoint |
| `number.{prefix}_setting_discharge_current` | Discharge Current | A | Active setpoint |
| `number.{prefix}_setting_grid_charge_current` | Grid Charge Current | A | Maps to `sdBatteryCurrent` — the Sunsynk portal's "Grid Amps" setting, i.e. the current limit specifically for charging from the grid (distinct from `chargeCurrent`/Battery Max Charge Current). **Confirmed against a live portal** (issue #15) |

### System Mode

| Entity ID | Friendly Name | Notes |
|---|---|---|
| `number.{prefix}_setting_sys_work_mode` | System Work Mode | 0=Selling First, 1=Zero Export + Limit to Load Only, 2=Limited to Home. The entity accepts 0–4, but only 0–2 are modes the Sunsynk portal offers — see below |
| `number.{prefix}_setting_batt_mode` | Battery Mode | The battery mode set on the inverter's battery page. What each value means isn't confirmed; some inverters with a lithium BMS report -1 |
| `number.{prefix}_setting_energy_mode` | Energy Mode | 0=Battery priority, 1=Load priority |
| `select.{prefix}_system_work_mode` | System Work Mode | *2.1 beta.* Selling First, Zero Export + Limit to Load Only, Limited to Home. The number above is kept for existing automations, but disabled on new installs, and accepts 0–2 only |
| `select.{prefix}_energy_mode` | Energy Mode | *2.1 beta.* Battery First or Load First. The number above is kept for existing automations, but disabled on new installs |

> **Work modes 3 and 4 don't exist.** Selling First (0), Zero Export + Limit to Load Only (1) and Limited to Home (2) are the three modes the Sunsynk portal offers, and 2 = Limited to Home is confirmed on real hardware. The entity and `sunsynk.set_work_mode` still accept 3 ("Self Use") and 4 ("Time of Use"), which were inferred from another project and never seen on a Sunsynk or Deye inverter: don't use them. ([#14](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/14))

### Time Slots (1–6)

Each of the 6 time slots has:

| Entity ID | Friendly Name | Unit |
|---|---|---|
| `number.{prefix}_setting_cap{N}` | Time Slot N Limit | % |
| `number.{prefix}_setting_sell_time{N}_pac` | Slot N Power | W |

### Generator

| Entity ID | Friendly Name | Unit |
|---|---|---|
| `number.{prefix}_setting_generator_start_cap` | Generator Start Capacity | % |
| `number.{prefix}_setting_gen_on_cap` | Generator On Capacity | % |
| `number.{prefix}_setting_gen_off_cap` | Generator Off Capacity | % |

---

## Switches (on/off settings)

### System

| Entity ID | Friendly Name |
|---|---|
| `switch.{prefix}_setting_solar_sell` | Solar Sell |
| `switch.{prefix}_setting_battery_on` | Battery On |
| `switch.{prefix}_setting_grid_always_on` | Grid Always On |
| `switch.{prefix}_setting_allow_remote_control` | Allow Remote Control |
| `switch.{prefix}_setting_peak_and_valley` | Peak and Valley |

### Time Slots (1–6)

| Entity ID | Friendly Name | Notes |
|---|---|---|
| `switch.{prefix}_setting_time{N}on` | Grid Charge Slot N | |
| `switch.{prefix}_setting_sell_time{N}_en` | Sell Time N Enabled | Sunsynk's per-slot "Sell" permission — required (alongside Solar Export) for battery discharge to actually reach the grid while System Work Mode is Zero-Export/Limited to Home. Writes whichever field the inverter reports: `sellTime{N}on` on Sunsynk models, `sellTime{N}En` on Deye-built ones *(both handled since 1.9.11 / 2.0.0-beta.8; before that only `sellTime{N}on` worked)*. The entity's own name/ID keeps the `_en` suffix for compatibility. While the [Virtual Slot Scheduler](Virtual-Slot-Scheduler) drives the timer it sets this on all six slots itself (*since 2.0.0-beta.16*; slots 1 and 6 before); otherwise it's yours to set. |

### Active Days

| Entity ID | Friendly Name |
|---|---|
| `switch.{prefix}_setting_monday_on` | Monday Active |
| `switch.{prefix}_setting_tuesday_on` | Tuesday Active |
| `switch.{prefix}_setting_wednesday_on` | Wednesday Active |
| `switch.{prefix}_setting_thursday_on` | Thursday Active |
| `switch.{prefix}_setting_friday_on` | Friday Active |
| `switch.{prefix}_setting_saturday_on` | Saturday Active |
| `switch.{prefix}_setting_sunday_on` | Sunday Active |

### Generator

| Entity ID | Friendly Name |
|---|---|
| `switch.{prefix}_setting_gen_charge_on` | Generator Charge On |
| `switch.{prefix}_setting_sd_charge_on` | SD Charge On |
| `switch.{prefix}_setting_gen_time{N}on` | Generator Charge Slot N |

---

## Text entities

Time slot start times are writable text entities (format: `HH:MM`).

| Entity ID | Friendly Name |
|---|---|
| `text.{prefix}_setting_sell_time{N}` | Sell Time N Start |

---

## Solar Forecast entities

Created only when Solar Forecast is configured (panel kWp set in options). All entities belong to the **Solar Forecast** device.

| Entity ID | Friendly Name | Unit |
|---|---|---|
| `sensor.solar_forecast_today` | Today | kWh |
| `sensor.solar_forecast_tomorrow` | Tomorrow | kWh |
| `sensor.solar_forecast_cloud_cover` | Cloud Cover | % |
| `sensor.solar_forecast_precipitation` | Precipitation | mm |
| `sensor.solar_forecast_ghi` | GHI | W/m² |
| `sensor.solar_forecast_dni` | DNI | W/m² |
| `sensor.solar_forecast_performance_ratio_calibrated` | Performance Ratio (Calibrated) | — |

---

## Tariff Manager entities

Created only when a price sensor is configured in options. Entities are attached to the first inverter's device.

### Switch

| Entity ID | Friendly Name | Notes |
|---|---|---|
| `switch.{prefix}_tariff_manager` | Tariff Manager | Starts OFF — must be enabled manually |

### Sensors

| Entity ID | Friendly Name | States | Notes |
|---|---|---|---|
| `sensor.{prefix}_tariff_mode` | Tariff Mode | `disabled` · `idle` · `charging` · `discharging` | Updates in real time |
| `sensor.{prefix}_tariff_price_quality` | Tariff Price Quality | `ok` · `stale` · `unavailable` · `invalid` · `not_found` | Diagnostic entity |

### Number entities (Config)

All Tariff Manager thresholds and currents are exposed as writable Number entities in the **Config** entity category. Changes apply immediately without restarting the integration.

| Entity ID | Friendly Name | Unit | Range | Notes |
|---|---|---|---|---|
| `number.{prefix}_tariff_cheap_threshold` | Tariff Cheap Threshold | currency | −1 – 10 | Price at or below which charging activates |
| `number.{prefix}_tariff_cheap_charge_current` | Tariff Cheap Charge Current | A | 0 – 300 | Charge current during cheap rate |
| `number.{prefix}_tariff_normal_charge_current` | Tariff Normal Charge Current | A | 0 – 300 | Charge current restored when cheap rate ends |
| `number.{prefix}_tariff_charge_target_soc` | Tariff Charge Target SOC | % | 0 – 100 | Stop charging at this SOC |
| `number.{prefix}_tariff_expensive_threshold` | Tariff Expensive Threshold | currency | −1 – 10 | Price at or above which discharging activates |
| `number.{prefix}_tariff_peak_discharge_current` | Tariff Peak Discharge Current | A | 0 – 300 | Discharge current during expensive rate |
| `number.{prefix}_tariff_normal_discharge_current` | Tariff Normal Discharge Current | A | 0 – 300 | Discharge current restored when expensive rate ends |
| `number.{prefix}_tariff_discharge_min_soc` | Tariff Discharge Min SOC | % | 0 – 100 | Stop discharging at this SOC |
| `number.{prefix}_tariff_plan_kwh_to_buy` / `…_to_sell` | Tariff Plan kWh to Buy / to Sell | kWh | 0 – 1000 | *2.1 beta.* Only with the [price plan](Whats-New-in-2.1#tariff-manager-planning-by-the-prices-ahead); 0 turns that side off |

*2.1 beta:* `switch.{prefix}_tariff_price_plan` (**Tariff Price Plan**) pauses the price plan while off.

> Config entities are hidden by default in the entity list. They are visible on the device page and in the auto-generated dashboard's **Settings** view.

See [Tariff Manager](Tariff-Manager) for full documentation.

---

## Virtual Slot Scheduler entities

Always created (works standalone without a price sensor configured). *Since 2.0* there is one scheduler per independent inverter or parallel group, with its entities on that inverter's (or the group master's) device.

### Switch

| Entity ID | Friendly Name | Notes |
|---|---|---|
| `switch.{prefix}_virtual_slot_scheduler` | Virtual Slot Scheduler | One per independent inverter or parallel group (on the master's device) since 2.0. Starts OFF — must be enabled manually. Once there is a window or a Tariff Manager decision to drive, it takes over all six timer slots; with nothing to do, your own timer stays (*since 2.0.0-beta.14*) |

### Sensor (diagnostic)

| Entity ID | Friendly Name | States | Notes |
|---|---|---|---|
| `sensor.{prefix}_export_power_limit` | Export Power Limit | W | *Since 2.0.0-beta.14.* Your Maximum export power; attributes per inverter and added up across the group, including Max Sell Power — see [Virtual Slot Scheduler](Virtual-Slot-Scheduler#export-power-limit-sensor-diagnostic) |
| `sensor.{prefix}_virtual_slot_scheduler` | Virtual Slot Scheduler | `disabled` · `none` · `price_override` · `virtual_slot:<id>` | Attributes: `current_physical_slot` (1 or 6), `next_boundary` (ISO timestamp), `virtual_slots` (full list of defined slots) |

Virtual slots themselves are not exposed as Number/Text entities — there can be up to 10 of them, so they're managed through the `sunsynk.set_virtual_slot` / `sunsynk.clear_virtual_slot` services instead (both render full forms in Developer Tools → Actions).

See [Virtual Slot Scheduler](Virtual-Slot-Scheduler) for full documentation.

---

## Plant pricing entities

> ⚠️ **Unverified against a live account with real pricing configured** — added from a diagnostics dump that didn't have pricing set up, and from cross-referencing a sibling project's SDK. If your entity comes back `unavailable` or the value looks wrong, please report it in [issue #14](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/14).

Unlike every other entity in this integration, these read from and write to a **plant-level** API endpoint (`/api/v1/plant/{plantId}`), not the inverter-level `common/setting` endpoint. The plant ID is read from the inverter info response (the same place the diagnostic **Plant Name** sensor gets its value) — if it can't be found, both entities below report unavailable.

### Sensor

| Entity ID | Friendly Name | Unit | Notes |
|---|---|---|---|
| `sensor.{prefix}_current_energy_price` | Current Energy Price | `{currency}/kWh` | Currently-active pricing slot from the plant's tariff config. Attributes: `plant_id`, `type` (`constant`/`time_of_use`/`live_price`), `start_range`, `end_range`. Reports nothing for Live Price (type 3) plants — there's no single number to show |

### Number

| Entity ID | Friendly Name | Range | Notes |
|---|---|---|---|
| `number.{prefix}_plant_manual_energy_price` | Manual Energy Price | 0–10, step 0.0001 | *Since 2.0* it only changes the price of a plant that already has a single Constant Price entry. A Time-of-Use, Live Price or multi-entry configuration is refused and left unchanged (on 1.9.x writing it replaced the whole configuration). Currency, investment and the other plant details are read fresh and kept. Only shows a value when the plant is in Constant Price mode. *Fixed in 1.9.1:* writing this used to fail outright with "Cannot read plant info" — the plant-info call was missing a required `lan` parameter ([#20](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/20)) |

---

## State classes and long-term statistics

Entities with `state_class: total_increasing` (energy counters) are automatically included in HA's **Long-Term Statistics** and visible in the **Energy Dashboard**. *In the 2.1 betas*, an impossible reading from the Sunsynk cloud (e.g. a total with its halves swapped) is kept out of them: see [What's new in 2.1](Whats-New-in-2.1#fixes). You can use them in:
- **Settings → Energy** — configure your solar and grid entities for the energy dashboard
- **History** — view historical data for any entity
- **Statistics cards** in Lovelace — bar charts of daily/monthly totals
