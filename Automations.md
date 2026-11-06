# Automations

A collection of ready-to-use automation examples. Replace `{prefix}` with your inverter's entity ID prefix (e.g. `sunsynk` or `my_house_5kw`) and `{serial}` with your inverter's serial number where required.

---

## Actions

The integration's actions (services). Each takes exactly one inverter `serial`; a parallel slave's serial goes to its master. All of them show a full form in **Developer Tools → Actions**.

| Action | Fields | What it does |
|---|---|---|
| `sunsynk.force_charge` | `serial`, `current` (A) | Sets the battery charge current. Call again with your normal value to restore it. |
| `sunsynk.force_discharge` | `serial`, `current` (A) | Sets the battery discharge current. Call again with your normal value to restore it. |
| `sunsynk.set_work_mode` | `serial`, `mode` | 0 = Selling First, 1 = Zero Export + Limit to Load Only, 2 = Limited to Home. It accepts 3 and 4, but those aren't modes the inverter has: don't use them. |
| `sunsynk.set_virtual_slot` | `serial`, `slot_id`, `start`, `end`, `mode`, and optional `weekdays`, `current`, `target_soc`, `sell_power`, `priority`, `enabled` | Defines or replaces a virtual slot — see [Virtual Slot Scheduler](Virtual-Slot-Scheduler#sunsynkset_virtual_slot). |
| `sunsynk.clear_virtual_slot` | `serial`, `slot_id` | Removes a virtual slot. |

*2.1 beta* adds `charge_now_start` / `charge_now_stop`, `discharge_now_start` / `discharge_now_stop`, `backup_settings` and `restore_settings`: see [What's new in 2.1](Whats-New-in-2.1#charge-now--discharge-now-actions).

- **Limits:** a current above the inverter's Max A or the battery's BMS limit (shared in a parallel group) is refused with the maximum in the message, and so is a virtual slot's sell power above what may be exported. See [Tariff Manager: Current limits](Tariff-Manager#current-limits).
- **Permissions:** a user running an action must be allowed to control that inverter's entities, and with **Allow only administrators to use control actions** ticked must be an administrator. Automations and scripts are always allowed. See [Configuration: Admin-only control](Configuration#admin-only-control).
- **Tariff Manager and the Virtual Slot Scheduler** set the same currents. A `force_charge` / `force_discharge` while one of them is active can be overwritten the next time it changes the current.

```yaml
# Charge at 80 A for an hour, then back to 50 A
- action: sunsynk.force_charge
  data:
    serial: "{serial}"
    current: 80
- delay: "01:00:00"
- action: sunsynk.force_charge
  data:
    serial: "{serial}"
    current: 50
```

---

## Battery management

### Notify when battery is low

```yaml
automation:
  - alias: "Battery low alert"
    trigger:
      - platform: numeric_state
        entity_id: sensor.{prefix}_battery_soc
        below: 20
        for: "00:05:00"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "⚡ Battery Low"
          message: "Battery SOC is {{ states('sensor.{prefix}_battery_soc') }}%"
    mode: single
```

### Stop discharging when SOC is critical

```yaml
automation:
  - alias: "Stop discharge at critical SOC"
    trigger:
      - platform: numeric_state
        entity_id: sensor.{prefix}_battery_soc
        below: 10
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_discharge_current
        data:
          value: 0
```

### Resume normal discharge when SOC recovers

```yaml
automation:
  - alias: "Resume discharge when SOC recovers"
    trigger:
      - platform: numeric_state
        entity_id: sensor.{prefix}_battery_soc
        above: 30
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_discharge_current
        data:
          value: 100
```

---

### Battery packs drifting apart (2.1 beta)

With [Battery Pack sensors](Whats-New-in-2.1#battery-pack-sensors) (Sunsynk batteries the cloud lists), pack 1 is the bank and the batteries are packs 2, 3, …:

```yaml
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

---

## Grid and sell management

### Zero export at night

```yaml
automation:
  - alias: "Zero export at night"
    trigger:
      - platform: time
        at: "22:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_zero_export_power
        data:
          value: 0
      - service: switch.turn_off
        target:
          entity_id: switch.{prefix}_setting_solar_sell

  - alias: "Enable sell in morning"
    trigger:
      - platform: time
        at: "06:00:00"
    action:
      - service: switch.turn_on
        target:
          entity_id: switch.{prefix}_setting_solar_sell
```

### Disable sell during peak grid demand hours

Useful in countries where grid operators request reduced export during evening peaks.

```yaml
automation:
  - alias: "Disable sell during peak hours"
    trigger:
      - platform: time
        at: "17:00:00"
    action:
      - service: switch.turn_off
        target:
          entity_id: switch.{prefix}_setting_solar_sell

  - alias: "Re-enable sell after peak"
    trigger:
      - platform: time
        at: "20:00:00"
    action:
      - service: switch.turn_on
        target:
          entity_id: switch.{prefix}_setting_solar_sell
```

---

## Solar forecast based

### Boost charge current when tomorrow's forecast is poor

Charge the battery more aggressively from the grid/PV today when tomorrow looks cloudy.

```yaml
automation:
  - alias: "Boost charge current when poor forecast tomorrow"
    trigger:
      - platform: numeric_state
        entity_id: sensor.solar_forecast_tomorrow
        below: 5
        for: "00:10:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_charge_current
        data:
          value: 100
    mode: single

  - alias: "Normal charge current when good forecast tomorrow"
    trigger:
      - platform: numeric_state
        entity_id: sensor.solar_forecast_tomorrow
        above: 10
        for: "00:10:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_charge_current
        data:
          value: 50
    mode: single
```

### Daily morning forecast notification

```yaml
automation:
  - alias: "Morning solar forecast notification"
    trigger:
      - platform: time
        at: "07:00:00"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "☀️ Solar Forecast"
          message: >
            Today: {{ states('sensor.solar_forecast_today') | round(1) }} kWh
            Tomorrow: {{ states('sensor.solar_forecast_tomorrow') | round(1) }} kWh
            Cloud cover: {{ states('sensor.solar_forecast_cloud_cover') }}%
```

### Stop selling on cloudy days

On a poor solar day, switch from Selling First to Limited to Home, so the battery is kept for the house.

```yaml
automation:
  - alias: "Limited to Home on very cloudy days"
    trigger:
      - platform: numeric_state
        entity_id: sensor.solar_forecast_today
        below: 3
        for: "00:30:00"
    condition:
      - condition: time
        after: "08:00:00"
        before: "12:00:00"
    action:
      - service: sunsynk.set_work_mode
        data:
          serial: "{serial}"
          mode: 2   # Limited to Home
```

---

## Reporting and monitoring

### Daily energy summary at sunset

```yaml
automation:
  - alias: "Daily solar summary"
    trigger:
      - platform: sun
        event: sunset
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "🌅 Today's Solar Summary"
          message: >
            PV: {{ states('sensor.{prefix}_pv_generation_today') }} kWh
            Load: {{ states('sensor.{prefix}_load_energy_used_today') }} kWh
            Import: {{ states('sensor.{prefix}_grid_import_today') }} kWh
            Export: {{ states('sensor.{prefix}_grid_export_today') }} kWh
            Battery: {{ states('sensor.{prefix}_battery_soc') }}%
```

### Alert on grid outage

```yaml
automation:
  - alias: "Grid outage alert"
    trigger:
      - platform: state
        entity_id: sensor.{prefix}_grid_status
        to: "0"
        for: "00:00:30"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "⚠️ Grid Outage"
          message: "Grid is offline. Running on battery/solar. SOC: {{ states('sensor.{prefix}_battery_soc') }}%"

  - alias: "Grid restored alert"
    trigger:
      - platform: state
        entity_id: sensor.{prefix}_grid_status
        from: "0"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "✅ Grid Restored"
          message: "Grid is back online."
```

### Temperature alert

```yaml
automation:
  - alias: "Inverter overtemperature warning"
    trigger:
      - platform: numeric_state
        entity_id: sensor.{prefix}_inverter_ac_igbt_temperature
        above: 75
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "🌡️ Inverter Hot"
          message: "IGBT temperature is {{ states('sensor.{prefix}_inverter_ac_igbt_temperature') }}°C — check ventilation."
```

---

## Time-of-use tariff

> **Built-in feature available** — v1.6.0 added the [Tariff Manager](Tariff-Manager), which handles cheap-rate charging and expensive-rate discharging automatically based on any HA price sensor. No automations needed — configure it through **Settings → Devices & Services → Sunsynk → Configure**.

If you prefer manual control or need logic the Tariff Manager doesn't cover, use these as a starting point:

### Charge during off-peak, sell during peak (time-based)

```yaml
automation:
  - alias: "TOU — cheap rate: charge battery"
    trigger:
      - platform: time
        at: "00:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_charge_current
        data:
          value: 100

  - alias: "TOU — peak rate: sell from battery"
    trigger:
      - platform: time
        at: "16:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_discharge_current
        data:
          value: 100

  - alias: "TOU — restore normal after peak"
    trigger:
      - platform: time
        at: "20:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.{prefix}_setting_discharge_current
        data:
          value: 50
```

### Charge the battery while the car charges

Charges the battery from the grid during the same cheap slots as an EV charger, with no change to your own timer ([#47](https://github.com/MarcinG81/SunSynk_HA_Integration/discussions/47)). This example uses an Ohme charger. Turn on the **Virtual Slot Scheduler** switch first: it's on the inverter's device page in Home Assistant, not on the Sunsynk portal. While no virtual slot is defined, it leaves your timer as it is.

```yaml
- alias: "Charge the battery while the car charges"
  mode: restart
  triggers:
    - trigger: state
      entity_id: sensor.ohme_home_pro_status   # your charger's status entity
      to: charging
      id: start
    - trigger: state
      entity_id: sensor.ohme_home_pro_status
      from: charging
      id: stop
  actions:
    - choose:
        - conditions:
            - condition: trigger
              id: start
          sequence:
            - action: sunsynk.set_virtual_slot
              data:
                serial: "{serial}"
                slot_id: 1
                mode: charge
                start: "{{ now().strftime('%H:%M') }}"
                end: "{{ (now() + timedelta(hours=6)).strftime('%H:%M') }}"
                target_soc: 100
        - conditions:
            - condition: trigger
              id: stop
          sequence:
            - action: sunsynk.clear_virtual_slot
              data:
                serial: "{serial}"
                slot_id: 1
```

- When the charger stops, the slot is removed and your own timer comes back. The 6-hour end is only a safety net in case the stop is missed, e.g. while Home Assistant restarts.
- Use whichever entity of your charger best shows that a cheap slot is running. With a binary sensor, trigger on `on` and `off` instead.
- Expect a minute or two before the inverter starts or stops: writes go through the cloud.
- Add `current` (A) to cap how fast the battery charges, e.g. to stay within the house supply while the car charges too.
- A Tariff Manager price decision wins over a virtual slot while it's active.

### React to Tariff Manager mode changes

Trigger other automations when the Tariff Manager changes mode:

```yaml
automation:
  - alias: "Notify when tariff charging starts"
    trigger:
      - platform: state
        entity_id: sensor.{prefix}_tariff_mode
        to: "charging"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "🔋 Cheap rate charging"
          message: "Battery charging at cheap rate. SOC: {{ states('sensor.{prefix}_battery_soc') }}%"

  - alias: "Notify when tariff discharging starts"
    trigger:
      - platform: state
        entity_id: sensor.{prefix}_tariff_mode
        to: "discharging"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "💰 Selling to grid"
          message: "Battery discharging at peak rate. SOC: {{ states('sensor.{prefix}_battery_soc') }}%"
```
