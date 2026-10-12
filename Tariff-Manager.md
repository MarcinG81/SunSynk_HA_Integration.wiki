# Tariff Manager

The Tariff Manager watches any Home Assistant electricity price sensor and automatically controls your battery's charge and discharge current based on configurable price thresholds. No automations needed — everything is configured through the HA UI.

---

## How it works

> **Important: on its own, Tariff Manager only changes the charge and discharge *current*.** It doesn't switch grid charging on or off. Whether the inverter may charge from the grid at all is decided by the **Grid Charge** tick on whichever System Mode timer slot is active at that moment. If that slot has Grid Charge off, Tariff Manager raises the current but the battery still won't charge from the grid. Either tick Grid Charge on the timer slots covering your cheap hours, or also turn on the [Virtual Slot Scheduler](Virtual-Slot-Scheduler), which puts a grid-charging slot in place for you when Tariff Manager decides it's cheap. ([#30](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/30))

Two independent modes can be enabled separately or together:

### Cheap-rate charging

| Condition | Action |
|---|---|
| price ≤ threshold **and** SOC < target | Raises `chargeCurrent` to cheap-rate value |
| price rises above threshold | Restores normal charge current |
| SOC reaches target | Restores normal charge current |

### Expensive-rate discharging

| Condition | Action |
|---|---|
| price ≥ threshold **and** SOC > minimum | Raises `dischargeCurrent` to peak value (sells to grid) |
| price drops below threshold | Restores normal discharge current |
| SOC reaches minimum | Restores normal discharge current |

Both modes can be active simultaneously on the same inverter.

### Import vs export price

*Since 1.9.0.*

By default both modes read the same **Import/Buy Price Sensor**. If you
also set an **Export/Sell Price Sensor**, charging decisions keep using
the import price while discharging decisions switch to the export price
instead — for tariffs like Octopus Intelligent Go (import) + Outgoing
(export) where the two rates aren't linked. Leave the export field blank
to keep the original single-price behaviour; nothing changes for
single-price setups. ([#16](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/16))

Price data quality (availability/staleness) is tracked separately per
entity: a problem with the import sensor pauses charging only, a problem
with the export sensor pauses discharging only — the healthy side keeps
running.

*Since 2.0.0-beta.2:* a separate export price sensor is only checked for
being available and numeric, not for its age. Export rates are often fixed
for months (e.g. Octopus Outgoing), so the sensor rarely updates and used to
be marked `stale`, which silently blocked every discharge. A single sensor
used for both sides is still age-checked.

---

## Supported price sensors

Any HA entity with a numeric state works:

| Provider | Integration |
|---|---|
| Octopus Agile / Flux / Go | [octopus_energy](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy) |
| NordPool | [nordpool](https://github.com/custom-components/nordpool) |
| Tibber | Built-in HA integration |
| Energi Data Service (DK) | [energidataservice](https://github.com/MTrab/energidataservice) |
| ENTSO-E | [entsoe](https://github.com/JaccoR/hass-entso-e) |
| Fixed / manual price | `input_number` helper |
| Any other | Any `sensor` with numeric state |

---

## Setup

1. Go to **Settings → Devices & Services → Sunsynk → Configure**
2. Scroll to the **Tariff** section
3. Fill in the fields (see reference below)
4. Click **Submit** — the integration reloads
5. Find the **Tariff Manager** switch entity and turn it **ON**

> The manager always starts **OFF** after setup or reload. You must enable it manually.

---

## Configuration reference

### Shared

| Field | Description |
|---|---|
| **Import/Buy Price Sensor** | Pick any HA sensor or input_number. Leave blank to disable the Tariff Manager entirely. Drives cheap-rate charging. |
| **Export/Sell Price Sensor** *(optional, since 1.9.0)* | Drives expensive-rate discharging instead of the import price above. Leave blank to use the import price for both — see [Import vs export price](#import-vs-export-price). |
| **Stop when price data looks out of date** | *Since 2.0.0-beta.7, off by default.* When ticked, any active mode stops if the import price sensor hasn't reported within *Price data max age*. Leave it off if your price stays the same for long periods or is set by a helper. An unavailable or non-numeric price always stops Tariff Manager. |
| **Price data max age (minutes)** | Used only when the option above is ticked (on 1.9.x it always applies). A separate export price sensor isn't age-checked since 2.0.0-beta.2; on 1.9.x it is, so with a fixed export rate set this high (e.g. 1440). Default 90. |

### Cheap-rate charging

All three fields are required together; leave all blank to disable charging mode.

| Field | Description |
|---|---|
| **Charge below price** | Threshold value. When price ≤ this, charging starts (if SOC < target). |
| **Charge current at cheap rate (A)** | Charge current to use during cheap period. |
| **Normal charge current to restore (A)** | Charge current restored when cheap period ends. |
| **Stop charging when SOC reaches (%)** | Charging stops automatically at this SOC. Default 100. |

### Expensive-rate discharging

All three fields are required together; leave all blank to disable discharging mode.

| Field | Description |
|---|---|
| **Discharge above price** | Threshold value. When price ≥ this, discharging starts (if SOC > minimum). |
| **Discharge current at expensive rate (A)** | Discharge current to use during expensive period. |
| **Normal discharge current to restore (A)** | Discharge current restored when expensive period ends. |
| **Stop discharging when SOC drops below (%)** | Discharging stops automatically at this SOC. Default 10. |

### Active schedule

Both fields must be filled together; leave both blank for always-on.

| Field | Description |
|---|---|
| **Active schedule — start hour (0–23)** | Hour when the manager becomes active. |
| **Active schedule — end hour (0–23)** | Hour when the manager deactivates. Supports midnight wrap — e.g. start 22, end 6 = 22:00–06:00. |

> **This narrows *when price gets checked at all* — it does not force a charge or discharge on its own.** Outside the window, Tariff Manager does nothing regardless of price; inside it, charging/discharging still only happens if the price crosses your threshold. If you set a schedule and then test by nudging your price sensor at a time outside that window, Mode will correctly stay `idle` no matter what the price says — that's the schedule working as configured, not a bug. ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21))

---

## Adjusting thresholds from the UI

All Tariff Manager thresholds, currents and SOC limits are exposed as **Number entities** in the **Config** entity category. You can change them directly from:

- The auto-generated **Settings** dashboard view — a dedicated "Tariff Manager Configuration" card shows all eight number entities
- **Settings → Devices & Services → Sunsynk → your device** — scroll to Config entities
- Any Lovelace card using those entity IDs

Changes take effect immediately — no restart or re-configure needed. The manager re-evaluates the current price and SOC as soon as a value is changed.

Config entity IDs follow the pattern `number.{prefix}_tariff_{key}`. See [Entities Reference](Entities-Reference#number-entities-config) for the full list.

---

## Entities

### Tariff Manager `switch`

- **Unique ID:** `{entry_id}_tariff_enabled`
- **Default state:** OFF
- Turning **OFF** immediately restores normal charge and discharge currents on all configured inverters
- Turning **ON** immediately re-evaluates the current price and SOC

### Tariff Mode `sensor`

- **Unique ID:** `{entry_id}_tariff_mode`
- **States:** `disabled` · `idle` · `charging` · `discharging`
- Updates in real time whenever the mode changes
- **Attributes:**
  - `price_entity` — entity ID of the configured import price sensor
  - `export_price_entity` — entity ID of the export price sensor, only present if it differs from `price_entity`
  - `cheap_threshold` — configured cheap threshold (if set)
  - `expensive_threshold` — configured expensive threshold (if set)
  - `active_hours` — configured schedule window (if set)

### Tariff Price Quality `sensor` (diagnostic)

- **Unique ID:** `{entry_id}_tariff_price_quality`
- **States:**

| State | Meaning |
|---|---|
| `ok` | Sensor exists, state is numeric, data is fresh |
| `unavailable` | Sensor state is `unavailable` or `unknown` |
| `not_found` | Entity does not exist in HA state machine |
| `invalid` | Sensor state is not a number |
| `stale` | Sensor has not updated within the configured max age |

- **State** reflects the import price sensor's quality; icon and value turn to alert if *either* sensor has a problem when both are configured
- Icon: `mdi:check-circle` when both are `ok`, `mdi:alert-circle` otherwise
- **Attributes:**
  - `price_entity` — entity ID being monitored (import)
  - `max_age_minutes` — configured staleness threshold
  - `last_updated` — ISO timestamp of last import sensor update
  - `current_state` — raw state value of the import price sensor
  - `export_price_entity`, `export_price_quality`, `export_last_updated`, `export_current_state` — same, for the export sensor, only present if it differs from `price_entity`

---

## Price quality safety check

Every time the coordinator refreshes (default every 5 minutes) and on every price state change, quality is re-assessed independently for the import and export sensors. If either drops from `ok` to anything else **while its side is active**:

1. That side is stopped immediately (charging for import, discharging for export) — the other side, if active, is unaffected
2. Normal current is restored on all inverters for the stopped side
3. An HA persistent notification is fired describing the reason
4. The Tariff Mode sensor updates (`idle` if nothing else is active)

This protects against a scenario where your price feed goes down while the battery is charging or discharging at a non-standard current. With a single price sensor (the default, export unset), import and export quality are always identical, so this behaves exactly as before.

---

## HA Notifications

A persistent notification is created in HA on every state transition:

| Event | Notification title |
|---|---|
| Cheap charging starts | Tariff: Charging started |
| Cheap charging stops | Tariff: Charging stopped |
| Expensive discharging starts | Tariff: Discharging started |
| Expensive discharging stops | Tariff: Discharging stopped |
| Manager disabled | Tariff Manager disabled |
| Bad price quality stops a mode | Tariff: stopped — price data quality issue |

All notifications use the ID `sunsynk_tariff` so they replace each other rather than stacking.

---

## Dashboard

*Since v1.6.6, always visible since v1.6.8.* The auto-generated dashboard has a dedicated **Tariff** view (tab) with the enable switch, current mode, price quality, all thresholds/currents as editable Number entities, and a 24-hour history graph of mode + battery SOC. If no price sensor is configured yet, this tab shows a prompt linking to the integration settings instead of empty cards.

A compact **Tariff Manager** card (enable switch + mode) also appears in the **Overview** view when a price sensor is configured. See [Dashboard](Dashboard#tariff) for details.

---

## Interaction with Sunsynk time slots

Neither the Tariff Manager nor the inverter's Sunsynk time slots strictly takes precedence. They control different settings and work together.

The Tariff Manager only changes the inverter's global `chargeCurrent` and `dischargeCurrent` limits according to the electricity price, battery SOC and the Tariff Manager's active schedule. It does **not** modify or disable the Sunsynk time slots, their SOC targets, grid-charge settings or sell-power limits.

When their active periods overlap, the inverter continues to apply the configured Sunsynk time-slot rules using the current limits selected by the Tariff Manager. The resulting behaviour therefore depends on both configurations. For example, increasing `chargeCurrent` through the Tariff Manager does not override a time slot that does not permit grid charging.

### Important limitation: tariff-only charging

The current Tariff Manager cannot guarantee that grid charging occurs **only** while the tariff is cheap. If a 24-hour Sunsynk time slot has grid charging enabled, the inverter can continue charging outside the cheap-price period using the configured **Normal charge current**. The Tariff Manager changes the current limit, but it does not turn the time slot's grid-charge permission on or off.

Conversely, when the tariff is cheap but the active Sunsynk time slot does not permit grid charging, the Tariff Manager cannot start grid charging by itself. Setting the cheap-rate current only changes the global current limit.

Setting the normal charge current to `0 A` is not currently supported by the Tariff Manager configuration and is not recommended as a workaround, because `chargeCurrent` is a global limit and may also prevent the battery from charging from solar.

Until native time-slot switching is added to the Tariff Manager, tariff-only grid charging requires a Home Assistant automation that turns `switch.{prefix}_setting_time1on` on when the price is cheap and off when the cheap period ends. Configure the corresponding Sunsynk time slot, SOC target and days of the week as required.

> **Since 1.7.0 (slot ownership corrected to 1 & 6 in 1.7.1):** the [Virtual Slot Scheduler](Virtual-Slot-Scheduler) gives the Tariff Manager native ownership of time slots 1 & 6, so tariff-only grid charging no longer requires the automation workaround above. It's a separate switch you enable explicitly — see that page for setup.

---

## Example: Octopus Agile

Octopus Agile prices are typically cheapest between 00:00–06:00 and most expensive between 16:00–19:00. A typical configuration:

| Setting | Value |
|---|---|
| Price sensor | `sensor.octopus_energy_electricity_current_rate` |
| Charge below price | `0.10` (10p/kWh) |
| Charge current | `100` A |
| Normal charge current | `50` A |
| Target SOC | `95` % |
| Discharge above price | `0.35` (35p/kWh) |
| Discharge current | `100` A |
| Normal discharge current | `50` A |
| Min SOC | `15` % |
| Schedule start | `22` |
| Schedule end | `20` |
| Price max age | `90` min |

---

## Troubleshooting

**The Tariff Manager switch is missing**
The switch is only created when a price entity is configured. Go to **Configure** and pick a price sensor.

**Mode never activates even though price is correct**
Check the **Tariff Price Quality** sensor. If it shows `unavailable`, the price data is not being received by HA — fix the price integration first. If it shows `stale`, update to 2.0.0-beta.7 or later, where the age check is off unless you turn it on, or raise *Price data max age* (e.g. to 1440).

**Tariff Manager kicks in but the battery doesn't charge from the grid**
Tariff Manager only changes the current. The active timer slot must also have **Grid Charge** ticked, or use the Virtual Slot Scheduler. See the note at the top of this page.

**Settings reset after a restart**
On 1.9.x the thresholds and currents changed on the device page, and the Tariff Manager switch, were kept in memory only. Set them in **Configure** instead, which is saved permanently. Since 2.0.0-beta.2 changes made on the device page are saved too.

**Charging stops unexpectedly**
Check the HA notification for the reason. The most common causes are: price rose above threshold, SOC reached the target, or price quality dropped.

**Normal current not restored after disabling**
If HA restarted while a mode was active, the manager has no memory of the previous state. Set the current manually via the number entity (`number.{prefix}_setting_charge_current`) or trigger a Configure → Save cycle to restart the manager.
