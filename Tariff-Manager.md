# Tariff Manager

> **2.1 beta:** Tariff Manager can also plan each day by the prices ahead (charge in the cheapest, discharge in the dearest slots for a set number of kWh), and gets charge now / discharge now actions and an option to stop selling solar at a negative export price. See [What's new in 2.1](Whats-New-in-2.1).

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
| SOC reaches target | Nothing: charging stays on until the cheap period ends |

*Since 2.0.0-beta.17*, charging holds for the **whole cheap period**, as a slot on the inverter does. The target SOC only decides whether to start: charging doesn't start when the battery is already at the target. With the [Virtual Slot Scheduler](Virtual-Slot-Scheduler) on, the charge slot carries the target SOC, so the inverter itself stops at the target and holds it, with the house on the grid. Before, charging stopped at the target, the timer was handed back, the house ran from the battery and at 1% below the target it all started again. ([#36](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/36))

### Expensive-rate discharging

| Condition | Action |
|---|---|
| price ≥ threshold **and** SOC > minimum | Raises `dischargeCurrent` to peak value (sells to grid) |
| price drops below threshold | Restores normal discharge current |
| SOC reaches minimum | Restores normal discharge current, and doesn't start again in the same expensive period |

Unlike charging, discharging **stops at the minimum SOC** (*since 2.0.0-beta.18*). Holding a slot at the minimum would put the house on the grid for the rest of the expensive period. Stopping hands the battery back to your own timer, which normally has a lower SOC, so the house runs from the battery. It isn't started again until the price has dropped below the threshold and risen again, so a little solar can't make it bounce at the minimum. ([#36](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/36))

Both modes can be configured together. On one inverter, charging wins if the thresholds overlap: an inverter is never told to charge and discharge at the same time.

With several inverters, each one is decided from its own SOC, and each is handled separately: *since 2.0.0-beta.12*, a failed write on one inverter no longer stops Tariff Manager handling the others.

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

![Configure: Tariff Manager fields](images/configure-tariff.png)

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

All currents are **per inverter** and are checked against what your hardware will actually use — see [Current limits](#current-limits).

### Active schedule

Both fields must be filled together; leave both blank for always-on.

| Field | Description |
|---|---|
| **Active schedule — start hour (0–23)** | Hour when the manager becomes active. |
| **Active schedule — end hour (0–23)** | Hour when the manager deactivates. Supports midnight wrap — e.g. start 22, end 6 = 22:00–06:00. |

> **This narrows *when price gets checked at all* — it does not force a charge or discharge on its own.** Outside the window, Tariff Manager does nothing regardless of price; inside it, charging/discharging still only happens if the price crosses your threshold. If you set a schedule and then test by nudging your price sensor at a time outside that window, Mode will correctly stay `idle` no matter what the price says — that's the schedule working as configured, not a bug. ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21))

---

## Current limits

*Since 2.0.0-beta.12.* A current above what the inverter or the battery allows is accepted by the Sunsynk API but has no effect, so the integration checks it.

**Two limits, the lower one counts:**
- the inverter's own battery limit, its **Max A** charge or discharge setting (`batteryMaxCurrentCharge` / `batteryMaxCurrentDischarge`);
- the limit the lithium battery's **BMS** reports.

![Configure refusing 300 A: "Too high: your system discharges the battery at no more than 240 A (inverter 240 A)"](images/configure-too-high.png)

**Configure** refuses a Tariff Manager current above the lower of the two and shows the maximum, e.g. *"Too high: your system discharges the battery at no more than 240 A (inverter 240 A)"*. The `force_charge`, `force_discharge` and `set_virtual_slot` actions refuse it the same way. A limit the inverter doesn't report, or reports as an implausible value, is never used to refuse anything.

### Parallel systems: currents add up

Every inverter in a parallel group applies the same per-inverter current to one shared battery bank, so the bank supplies that current **times the number of inverters**. Two inverters at 240 A each draw 480 A.

- **When Tariff Manager or the Virtual Slot Scheduler sets a current**, it compares that total with what the BMS allows at that moment: the lower of the BMS's rated limit and its live one, which drops e.g. near full charge (*the live limit is used since 2.0.0-rc.1*). If the total is too high, each inverter gets the BMS limit divided by the number of inverters, and the log says so. For example, two inverters set to charge at 120 A with a BMS limit of 192 A each get 96 A.
- This is checked when a current is written, not on every refresh. The BMS figure moves a few amps at a time (it drops as the battery fills), and each change would otherwise be another write to the master.
- **Configure** uses the same per-inverter share, but only of a fixed BMS limit, so whether a value is accepted doesn't depend on the SOC at the moment you save.

**Example (#21): two 12 kW inverters, one 1256 Ah bank.** Max A is 240 A on each, and the BMS allows 1040 A discharge and about 190 A charge near full.

| Setting | Per inverter | Bank total | Result |
|---|---|---|---|
| Peak discharge | 240 A | 480 A | within 1040 A, sent as 240 A |
| Cheap charge | 120 A | 240 A | above about 190 A near full, lowered to about 95 A |

> **"My discharge current shows 1040"** — with a BMS connected, some inverters (e.g. a Deye parallel master) report the BMS's own limits in the `chargeCurrent` / `dischargeCurrent` fields and keep putting them back, so a value you write snaps straight back. That number isn't a setting you made, and the limit that actually applies is the inverter's Max A.

### Grid charge rate: Grid Charge Current

How fast the battery charges **from the grid** is set by **Grid Charge Current** (`number.<name>_setting_grid_charge_current`, `sdBatteryCurrent`), in Configuration on the device page and in the Sunsynk app's battery settings as "Grid Charge Amps". Charge Now, the price plan's `current` / `power` and Slot 1 Power don't change the grid charge rate. Set Grid Charge Current yourself. Max A (`batteryMaxCurrentCharge`) also limits charging from the panels, so lowering it to slow grid charging also slows solar charging. ([#42](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/42))

It's **battery-side (DC) amps per inverter**, not grid-side AC amps, and in a parallel group every inverter applies it:

> battery charge power ≈ amps × battery voltage (~52 V) × number of inverters

So for a target power: amps ≈ kW × 1000 ÷ 52 ÷ number of inverters. For 5 kW into the battery from one inverter, about 96 A; from a parallel pair, about 48 A.

**Measured on a 3-phase parallel pair (#42)** (house load about 2.1 kW, solar about 0.5 kW, so the battery got about 1.6 kW less than the grid supplied):

| Grid Charge Current | From the grid | Into the battery | 2 × A × 52 V |
|---|---|---|---|
| 20 A | 3.8 kW | ~2.2 kW | 2.1 kW |
| 40 A | 5.9 kW | ~4.3 kW | 4.2 kW |
| 100 A | 12.4 kW | ~10.8 kW | 10.4 kW |
| 200 A | 23.8 kW | ~22.2 kW | 20.8 kW |

At higher currents the battery gets a little more than the formula says, because its voltage rises as it charges.

---

## Safety behaviour

- **No SOC, no decision.** *Since 2.0.0-beta.12.* If an inverter's SOC is missing or out of range, or the last refresh failed so the SOC may be old, Tariff Manager stops anything it started on that inverter and decides nothing until a good SOC returns.
- **Normal currents always go back.** When a mode stops, or Tariff Manager is switched off, the normal current is restored. *Since 2.0.0-beta.12*, a restore that fails (e.g. the Sunsynk cloud is down) is retried on every refresh until it succeeds, even while switched off.
- **Every write is checked, and a lost one is sent again.** *Since 2.0.0-beta.18*, a setting the inverter still hasn't applied after a minute, while it still reports the value from before, is sent again, up to three times, and only then reported under Repairs. A value changed elsewhere in the meantime, e.g. in the Sunsynk app, is left alone. See [Architecture](Architecture#write-verification-and-resending).
- **Changed currents apply straight away.** Changing the cheap-rate or peak discharge current while it's active sends the new value at once (*since 2.0.0-beta.12*).
- **Non-finite prices are ignored.** A price of `inf` or `nan` counts as invalid price data (*since 2.0.0-beta.11*).

---

## Test mode

*Since 2.0.0-beta.14.* Tick **Test mode: decide but don't change the inverter** in Configure. Tariff Manager then decides exactly as usual, and you can see it in **Tariff Mode** (including the `decisions` attribute), its notifications (titled "[Test mode] …") and the log ("Tariff (test mode) [serial]: would set …"), but it sends nothing to the inverter, and the Virtual Slot Scheduler ignores its decisions. Use it to check what your thresholds would do before letting them act on the battery. Suggested by pay4property ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21)). *In 2.1.0-beta.4 and later*, each view of the generated dashboard also starts with a notice while test mode is on.

---

## Adjusting thresholds from the UI

All Tariff Manager thresholds, currents and SOC limits are exposed as **Number entities** in the **Config** entity category. You can change them directly from:

- The generated dashboard's **Settings** view, if you turned the dashboard on — a dedicated "Tariff Manager Configuration" card shows all eight number entities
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
  - `per_inverter_mode` — the mode of each inverter (or parallel group)
  - `soc_quality_by_inverter` — whether each inverter's SOC is usable
  - `decisions` — for each inverter, the SOC and prices used and the reason for the last charge and discharge decision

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

All notifications use the ID `sunsynk_tariff` so they replace each other rather than stacking. In [test mode](#test-mode) their titles start with "[Test mode]".

---

## Dashboard

*Since v1.6.6, always visible since v1.6.8.* If you turned on the generated dashboard (off by default since 2.0, see [Dashboard](Dashboard)), it has a dedicated **Tariff** view (tab) with the enable switch, current mode, price quality, all thresholds/currents as editable Number entities, and a 24-hour history graph of mode + battery SOC. If no price sensor is configured yet, this tab shows a prompt linking to the integration settings instead of empty cards.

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

> **Since 1.7.0:** the [Virtual Slot Scheduler](Virtual-Slot-Scheduler) writes the timer slots for the Tariff Manager, so tariff-only grid charging no longer requires the automation workaround above. *Since 2.0.0-beta.16* it drives all six slots while there is something to do, and ticks Grid Charge only for a charge. It's a separate switch you enable explicitly — see that page for setup.

### Sell power during a discharge

On its own, Tariff Manager never touches a slot's sell power: how much is exported is still decided by your timer slots and the inverter's limits.

With the Virtual Slot Scheduler on, a price-driven discharge is written as a selling slot. *Since 2.0.0-beta.14*, if you have no virtual slots defined, your own timer is put back exactly as it was when the decision ends — see [Virtual Slot Scheduler: nothing to do](Virtual-Slot-Scheduler#nothing-to-do-your-own-timer-stays). Its sell power is:
- each inverter's share of [Maximum export power](Configuration#maximum-export-power) if you set one (*since 2.0.0-beta.13*), e.g. 5500 W each for 11000 W on a parallel pair;
- otherwise the inverter's rated power.

Each inverter in a parallel group applies it on its own, so without a limit a pair of 12 kW inverters can put out 24 kW.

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

**Price Quality shows `not_found` after a restart**
Before 2.0.0-rc.1, with Tariff Manager off, it stayed `not_found` until Tariff Manager was switched on, because the price helper loads after the integration. Since rc.1 it follows the price sensor whether Tariff Manager is on or not. If it still shows `not_found`, check the entity ID in Configure.

**Discharging stopped at the minimum and didn't start again**
That's intended (*since 2.0.0-beta.18*): once the battery reaches the minimum SOC, discharging doesn't restart until the next expensive period. See [Expensive-rate discharging](#expensive-rate-discharging).

**Charging stays on after the battery reached the target**
Also intended (*since 2.0.0-beta.17*): Tariff Manager stays in charge mode for the whole cheap period and the inverter holds the target. See [Cheap-rate charging](#cheap-rate-charging).

**Tariff Manager kicks in but the battery doesn't charge from the grid**
Tariff Manager only changes the current. The active timer slot must also have **Grid Charge** ticked, or use the Virtual Slot Scheduler. See the note at the top of this page.

**Settings reset after a restart**
On 1.9.x the thresholds and currents changed on the device page, and the Tariff Manager switch, were kept in memory only. Set them in **Configure** instead, which is saved permanently. Since 2.0.0-beta.2 changes made on the device page are saved too.

**Charging stops unexpectedly**
Check the HA notification for the reason. The most common causes are: price rose above threshold, the active schedule ended, or price quality dropped.

**Normal current not restored after disabling**
Since 2.0, a normal restart or reload restores the normal currents before the integration stops, and a failed restore is retried until it works. Only if Home Assistant stopped abruptly (crash, power cut) while a mode was active can a tariff current be left in place. Set it back via the number entity (`number.{prefix}_setting_charge_current` / `_discharge_current`).

**Configure says a current is "too high"**
The value is above your inverter's Max A or your battery's BMS limit (shared between the inverters in a parallel group). A higher value would have no effect; use the maximum the message shows. See [Current limits](#current-limits).
