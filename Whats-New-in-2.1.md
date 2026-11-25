# What's new in 2.1 (beta)

2.1 is in beta: the latest is **2.1.0-beta.12** (2026-11-25). In HACS, turn on **Show beta versions** for this integration to see it. Everything on this page is in the betas only. The current stable release is 2.0.0, and the rest of this wiki describes 2.0.0. The [changelog](https://github.com/MarcinG81/SunSynk_HA_Integration/blob/feat/2.1-deyecloud/CHANGELOG.md) lists every change in each beta.

Coming from beta.1 with a parallel system and a daily kWh to buy or sell set? **Set it again for the whole system** (e.g. double it for a pair): since beta.2 the amount is for the whole system, not for each inverter.

---

## Deye Cloud inverters

Deye inverters on a SOLARMAN / LSW logger report to **Deye Cloud**, not to Sunsynk Connect or Inteless, so they couldn't be added before ([#37](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/37)). Deye Cloud support is new and still being tested: reading works on a 17-inverter account, and the experimental controls have only been tried on one inverter so far.

*Screenshots on this page are from a demo system, not a real installation.*

**Setup:** when adding the integration, choose **Deye Cloud** instead of Sunsynk Connect / Inteless. You need:

| Field | What to enter |
|---|---|
| Data centre | The one shown on your developer app (EMEA / APAC is `eu`) |
| App ID / App Secret | From your own free developer app at developer.deyecloud.com: sign in with your Deye Cloud account and create one |
| Deye Cloud email or username | If the email is refused, try the username set in your Deye Cloud account settings |
| Deye Cloud password | Only a hash of it is stored |
| Company ID | Business accounts only; leave it empty for a personal account |
| Refresh Interval | Deye loggers upload about every 5 minutes, so 300 s is a good value |

Then pick the inverters from the account (microinverters on the account are listed too).

![Setup: the Deye Cloud form](images/setup-deyecloud.png)

**What you get:**
- The same sensors as Sunsynk inverters, single- and three-phase, but **only those the model reports**, so nothing stays "Unknown". In testing that was 55 on a single-phase and 75 on a three-phase hybrid. Also from Deye Cloud: the external CT (meter) power, grid reactive power and generator power. A battery temperature of -100 °C (no sensor) is left out.
- An inverter whose logger is offline is shown as offline. Deye Cloud keeps answering with its last values, so these aren't taken as current: Tariff Manager gets no SOC and a Repair is raised. **Last Cloud Update** shows when the inverter last reported.
- **Experimental controls** (Configure → *Experimental: change settings through Deye Cloud*, off by default): work mode, energy pattern, battery max charge / discharge current and max sell power, on the inverters Deye Cloud lets you configure. Each change is a Deye Cloud order and waits until the inverter applies it. After a change, Home Assistant can show the previous value for a while, until Deye Cloud reports the new one.
- **Not yet:** Tariff Manager and the Virtual Slot Scheduler don't drive Deye Cloud inverters, and the time-of-use table can't be changed. Deye Cloud's read of it has no Sell flags, so changing one slot would untick Sell on all of them.

---

## Tariff Manager: planning by the prices ahead

*beta.1, reworked in beta.2 and beta.4, times to leave out since beta.9, 0 kWh and the settings it needs since beta.12* ([#40](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/40), [#42](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/42))

Instead of charging whenever the price is below the cheap threshold and discharging whenever it is above the expensive one, Tariff Manager can plan each day: it **charges in the cheapest** and **discharges in the dearest** slots, for as many kWh as you ask for. The thresholds stay as price limits, so nothing is planned at a price beyond them.

**Configure:**

| Option | What it is |
|---|---|
| Plan: import prices ahead | Entities with the coming import prices per slot, e.g. Octopus Energy's current and next day rates, or a Nord Pool sensor (and lookalikes) |
| Plan: kWh to buy a day | How much to charge from the grid each day, **for the whole system**. Blank: buying isn't planned. 0: nothing is bought that day (*beta.12*) |
| Plan: export prices ahead | Entities with the coming export prices per slot, e.g. Octopus Energy's export current and next day rates |
| Plan: kWh to sell a day | How much to export from the battery each day, **for the whole system**. Blank: selling isn't planned. 0: nothing is sold that day (*beta.12*) |
| Plan: never buy between / Plan: never sell between | *beta.9.* Times that side of the plan leaves out, e.g. `23:30-05:30`. A window may cross midnight. Blank: none |

![Configure: test mode, negative export price and the price plan](images/configure-tariff-21.png)

**Each side of the plan needs its Tariff Manager settings** (*beta.12*): buying the cheap threshold, cheap charge current and normal charge current; selling the expensive threshold, peak discharge current and normal discharge current. The plan acts through them, and before, a plan without them showed its slots as planned but never charged or sold. Configure now says what's missing.

**How many slots:** the day's amount ÷ the power the whole system charges or discharges at. That power is what the Virtual Slot Scheduler writes into the timer slot, because a timer slot charges and discharges at the slot's power, whatever the battery current (*since beta.4*, tested on a three-phase parallel pair). Per inverter that's the rated power and, for selling, the inverter's share of the [Maximum export power](Configuration#maximum-export-power), times the inverters. Example: a pair of 12 kW inverters with a 12 kW export limit sells at 12 kW (6 kW each), so 10 kWh takes two half-hour slots. It charges at 24 kW. Until the rated power has been read, the Tariff Manager current × battery voltage is used instead.

**When it plans:**
- A day is planned once, when its prices appear (Agile about 16:00), and again if they change, or if its amount, a time to leave out, a price threshold, the maximum export power or the rated power does (*the last three since beta.12*). Before, raising the sell threshold left slots below the new one planned.
- A day planned again keeps the slots that have already started, and only the rest of the amount is planned in the slots ahead (*since beta.8*). Until then the evening's discharge could stop early when the next day's prices came in.
- A day already under way when it's first planned only gets the share of its amount for the slots still ahead. The plan doesn't know what was exported earlier in the day, so a share of the day is the safe guess.
- Plans are kept over a restart, so a restart doesn't plan the day again.

**Times to leave out** (*beta.9*, suggested by pay4property): charging comes first on the inverter, so a sale planned in the battery's charge times is lost and the day's amount isn't sold. Enter those times in *Plan: never sell between*, and the plan picks the dearest slots outside them instead. A slot with any minute inside the window is left out. When both plans are on, the slots planned for buying are always left out of selling, without a window.

**Entities** (only when that side of the plan is configured):

| Entity | What it does |
|---|---|
| `number.…_tariff_plan_kwh_to_buy` / `…_to_sell` | **Tariff Plan kWh to Buy / to Sell**, 0–1000 kWh. Change the daily amounts from a dashboard or an automation (e.g. from the solar forecast) without Configure. 0 plans nothing that day (*since beta.12*; before, it turned that side off, and Tariff Manager then charged or sold by the threshold alone). To stop planning, pause the plan below or clear the amount in Configure |
| `switch.…_tariff_price_plan` | **Tariff Price Plan**. Off pauses the plan, e.g. while a car charges: nothing planned charges or discharges. On again, the slots still ahead apply. Kept over a restart |

The **Tariff Mode** sensor shows the plan in its attributes: `planned_slots`, `planned_power_kw` (the power it planned with) and `plan_paused`. So does the Tariff view of the [generated dashboard](Dashboard#tariff), in its **Price Plan** and **Planned Slots** cards.

![Tariff view: test mode notice, Price Plan and Planned Slots](images/dashboard-tariff.png)

Charge now / discharge now (below) win over the plan while they run. When one ends, the plan takes over again.

```yaml
# Pause the price plan while the car charges (e.g. Intelligent Octopus Go)
- alias: "Pause price plan while the car charges"
  triggers:
    - trigger: state
      entity_id: binary_sensor.car_charging
  actions:
    - action: "switch.turn_{{ 'off' if trigger.to_state.state == 'on' else 'on' }}"
      target:
        entity_id: switch.{prefix}_tariff_price_plan
```

---

## Charge now / discharge now actions

*beta.1, `power` on Charge Now since beta.4, its description since beta.5* ([#39](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/39), [#42](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/42))

| Action | Fields | What it does |
|---|---|---|
| `sunsynk.charge_now_start` | `serial`, optional `duration` (min), `current` (A), `target_soc` (%), `power` (W per inverter) | Charge now, from the grid if needed, up to the target SOC |
| `sunsynk.charge_now_stop` | `serial` | Stop it; Tariff Manager decides by price again |
| `sunsynk.discharge_now_start` | `serial`, optional `duration` (min), `current` (A), `min_soc` (%), `power` (W per inverter) | Discharge now, exporting, down to the minimum SOC |
| `sunsynk.discharge_now_stop` | `serial` | Stop it |

- They win over the price and the plan, and work with Tariff Manager **on or off**, but Tariff Manager has to be set up (a price entity and its currents in Configure). The Virtual Slot Scheduler must be on to charge from the grid or to export.
- **Without a field**, the new Configure options apply (*Charge now: current / target SOC*, *Discharge now: current / minimum SOC / export power*), and without those, Tariff Manager's own values. Without `power`, charging uses the rated power, and discharging the maximum export power, else the rated power.
- **`power` is the timer slot's power on each inverter.** On some inverters (e.g. three-phase) that's what the battery discharges at, and the `current` is ignored. On others the current also limits it. Charging from the grid can ignore both: a three-phase pair charged at its full 24 kW with a 1 kW slot ([#42](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/42)).
- **Checks:** currents against the inverter and BMS limits; a charge power against the rated power; an export power against the rated power and the export limit.
- **It ends** with the stop action, after the duration, at the minimum SOC (discharging), or when Tariff Manager is switched off or Home Assistant restarts. Everything is then put back.
- The Tariff Mode sensor shows `manual_charge` / `manual_discharge` and when it ends.

```yaml
# Export 3 kW per inverter for an hour, down to 40 %
- action: sunsynk.discharge_now_start
  data:
    serial: "{serial}"
    duration: 60
    min_soc: 40
    power: 3000
```

The defaults in Configure:

![Configure: Charge now / Discharge now defaults](images/configure-charge-discharge-now.png)

---

## Other Tariff Manager changes

- **Stop selling solar at a negative export price** (Configure, off by default). Tariff Manager turns Solar Sell off while the export price is below zero, and back on afterwards. It only does this where Solar Sell was on, and remembers it over a restart. The Tariff Mode sensor lists the inverters it applies to. A negative import price needs nothing new: it is below any cheap threshold, so Tariff Manager already charges then.
- **Test mode notice** (*beta.4*): while Tariff Manager is in [test mode](Tariff-Manager#test-mode), each view of the generated dashboard starts with a notice that nothing is written to the inverters. Not the Overview (*since beta.5*): it's a panel view, which shows only one card, so the notice took the power flow's place.

---

## Virtual Slot Scheduler on LifeLynk inverters

*beta.12* ([#51](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/51))

A LifeLynk X lays out its timer differently from the Sunsynk and Deye hybrids, and the portal refused every window the scheduler wrote:

| | Most inverters | LifeLynk X (as reported) |
|---|---|---|
| Timer slots | 6, slot 6 wrapping into slot 1 | 4, with `sellTime5` as slot 4's end (23:59) |
| Grid Charge tick | `time1on` | `time1On` |
| Charge / discharge current | `chargeCurrent` / `dischargeCurrent` | none |
| Slot power | up to the rated power | 2000 W at most, on a 3.6 kW inverter |

The scheduler now uses the slots and names the inverter reports. With fewer than six slots:
- **slot 1 starts at 00:00** and holds what runs over midnight, slot 2 the earlier boundary and the rest the later one. `sellTime5` is left alone;
- **a slot's power** is kept to the highest power in your own timer, since the model doesn't report its range;
- **a window's `current`** is left out, with a warning in the log, when the inverter has no setting for it. The charge rate is then what the battery settings allow.

Six-slot inverters are unchanged. This is new and still being tested; Tariff Manager's own currents aren't adapted to these models yet.

---

## Settings backup and restore

| Action | Fields | What it does |
|---|---|---|
| `sunsynk.backup_settings` | `serial` | Saves everything the inverter reports in its settings to `/config/sunsynk_backups/` |
| `sunsynk.restore_settings` | `serial`, `file`, `dry_run` (default on) | Puts a backup back: only the settings the integration can write and check, and only those that differ. The dry run lists them first. Refused while Tariff Manager or the Virtual Slot Scheduler is driving the inverter. On Deye Cloud, settings it can't change are listed as left out and the rest is put back (*beta.12*) |

---

## New entities

| Entity | Unit | What it shows |
|---|---|---|
| Battery Energy | kWh | Energy in the battery now |
| Battery Max Charge Power / Max Discharge Power | W | The current limits in force × battery voltage; also handy for Predbat |
| Battery Time to Full / Time to Reserve | h | While charging / discharging |
| System Work Mode (`select`) | | Selling First, Zero Export + Limit to Load Only, Limited to Home. Replaces the number, which is kept for existing automations but disabled on new installs |
| Energy Mode (`select`) | | Battery First or Load First. The number is kept for existing automations, but off on new installs |
| Tariff Plan kWh to Buy / to Sell, Tariff Price Plan | | See [the price plan](#tariff-manager-planning-by-the-prices-ahead) |
| Battery Pack 1, 2… SOC, SOH, Voltage, Current, Power, Temperature, Cycles, Cell Voltage Max / Min / Difference, BMS Warning 1/2, BMS Fault 1/2, Battery Warning | | See [Battery Pack sensors](#battery-pack-sensors) |

`sunsynk.set_work_mode` and the work mode number accept 0–2 only: modes 3 ("Self Use") and 4 ("Time of Use") were listed but don't exist on Sunsynk / Deye inverters.

---

## Fixes

- **A discharge could be left on after a reload** (*beta.8*, [#42](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/42)). Reloading the integration, by hand or by saving Configure, puts your own timer back, but the cloud can answer with the discharge layout for a while, and that was taken as your timer. The timer put back is now checked after the reload, and written again if the inverter doesn't have it, also with the Virtual Slot Scheduler off.
- **Impossible energy totals are kept out of the Energy dashboard** (*beta.2, tightened in beta.3*, [#43](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/43)). The Sunsynk cloud sometimes reports a counter with its two halves swapped, e.g. a grid import total of 376 kWh as 24,680,000 kWh. Since 28 October 2026 it has done that on every reading for some accounts, and the Connect app shows the same figures. The energy counters now keep their last good value while a reading:
  - rises faster than the inverters could manage: twice the rated power of the inverters in the parallel group, at least 16 kW, plus 1 kWh. A real rise above that is only taken later, once it fits;
  - is a lifetime total going down (taken after an hour, so a replaced inverter isn't held back);
  - is a daily counter dipping slightly. A daily, monthly or yearly counter falling to its reset is still taken.

  The last good value is restored after a restart, and a warning in the log names each value ignored. Statistics that were already spoilt have to be fixed by hand: *Developer tools → Statistics*, find the sensor, and adjust the sum at the hours with the spike.
- **The plant's ID is masked in the diagnostics file** (*beta.3*, `stationId` on the plant's tariff rates, [#44](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/44)).
- **Serial numbers and firmware versions made only of digits** are shown exactly as reported, e.g. not "2301316667.0" or "0.0" ([#37](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/37)).
- **The dashboard's power flow shows the house and the grid** (*beta.7*). The house read 0 W whenever the cloud reported the inverter's or the grid's power as 0, e.g. at night on the battery: it is now the cloud's load power (**Load Total Power**), as in the Sunsynk app. The grid box read 0 W whatever was imported or exported, as the card wasn't given the grid power for it. Restart Home Assistant after updating, and the generated dashboard picks both up.
- **The Deye Cloud setup form** no longer says Deye Cloud inverters are read-only (*beta.7*): the experimental controls have been there since beta.1.

---

## Battery Pack sensors

*beta.6, voltage to 0.1 V and whole cycles since beta.7, cell voltages and BMS codes since beta.10* ([#44](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/44), [#48](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/48))

For **Sunsynk batteries** the cloud lists under Equipment → Battery in the Connect app or on sunsynk.net (newer Sunsynk batteries, e.g. L5.1 / L5.3 IP65, G, W and X Series), each bank and each pack behind it gets its own sensors, as the sunsynk.net battery page shows them:

| Sensor | Unit | Notes |
|---|---|---|
| `sensor.{prefix}_battery_pack_{n}_soc` | % | The pack's own SOC |
| `…_soh` | % | State of health, as the battery reports it |
| `…_voltage` / `…_current` / `…_power` | V / A / W | Power and current negative while charging |
| `…_temperature` | °C | |
| `…_cycles` | | Packs only |
| `…_cell_voltage_max` / `…_cell_voltage_min` / `…_cell_voltage_difference` | V | *beta.10, diagnostic.* Packs only. The highest and lowest cell voltage in the pack, and the gap between them |
| `…_bms_warning_1` / `…_bms_warning_2` / `…_bms_fault_1` / `…_bms_fault_2` | code | *beta.10, diagnostic.* The BMS's raw codes: `0` is clear |

- **Pack 1 is the bank** (`<inverter serial>M01`), then the packs behind it. With two batteries that's packs 2 and 3, and pack 1's current is their sum.
- Only the fields a pack reports get a sensor: the bank has no cycles or cell voltages.
- **Cell voltages have been seen in 0.1 V steps**, so the difference only shows a large gap, not a small imbalance. The cloud gives no voltage for each cell.
- **The cloud gives no meaning for a BMS code**, so only the number is shown. A code that comes and goes between two updates may not be seen.
- **Battery Warning** (`sensor.{prefix}_battery_warning`, *beta.11, diagnostic*) is the inverter's own battery warning code from its settings, one per inverter, when the cloud reports it. It's a separate code from the packs' BMS Warning 1/2: a code 64 was seen there while the Sunsynk portal and app showed nothing. `0` is clear.
- The list of banks and packs is read again every hour, the readings on every update. A failed read keeps the last readings and never holds up the rest.
- **Batteries of other makes aren't listed**, so they get none. Their BMS still reports the bank as a whole to the inverter: Battery SOC, BMS SOC, voltage, current, temperature and limits.

![Battery Pack sensors of a bank with two batteries](images/battery-pack-sensors.png)

```yaml
# Tell me when the two batteries drift more than 5 % apart
- alias: "Battery packs drifting apart"
  triggers:
    - trigger: template
      value_template: >
        {{ (states('sensor.{prefix}_battery_pack_2_soc') | float(0)
            - states('sensor.{prefix}_battery_pack_3_soc') | float(0)) | abs > 5 }}
      for: "00:10:00"
  actions:
    - action: notify.notify
      data:
        message: "Battery packs have drifted more than 5 % apart"
```

### Battery 1 / Battery 2 sensors

**Battery 1 / Battery 2 SOC, Voltage, Current, Power and Temperature** sensors exist in 2.0 and 2.1, for an inverter's second battery input. They are created only when the Sunsynk cloud reports a voltage for that battery (`batteryVolt1` / `batteryVolt2` in the battery data, which the diagnostics file shows). Many setups get none: the cloud reports those fields as 0 or empty, even with two batteries in parallel.
