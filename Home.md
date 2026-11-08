# Sunsynk / Deye Solar Inverter — Home Assistant Integration

A native Home Assistant integration for monitoring and controlling **Sunsynk** and **Deye** hybrid solar inverters via the Sunsynk cloud API. No add-on, no YAML, no Docker container — everything is configured through the Home Assistant UI.

## Why this integration exists

The Sunsynk Wi-Fi dongle **has no local API**. It communicates exclusively with the Sunsynk cloud, so cloud polling is the only option. The existing community solution was an **add-on** (a separate sidecar process), not a real HA integration — meaning no proper device model, no entity registry, no Config Flow UI, and no HACS update support. This integration was written from scratch as a proper native component.

## Current version

**2.0.0** (2026-10-26) is the current stable release (the latest 1.9.x is 1.9.18). Upgrading from 1.9.x? Take a Home Assistant backup first, and read [Installation: Upgrading from 1.9.x](Installation#upgrading-from-19x).

**2.1.0-beta.11** (2026-11-08) is the latest 2.1 beta: Deye Cloud inverters, Tariff Manager planning by the prices ahead, charge now / discharge now actions, settings backup and restore, Battery Pack sensors for Sunsynk batteries, with their cell voltages and BMS codes, impossible energy totals kept out of the Energy dashboard, and the dashboard's power flow showing the house and the grid. See [What's new in 2.1](Whats-New-in-2.1).

## Pages

| Page | Description |
|---|---|
| [What's new in 2.1](Whats-New-in-2.1) | What the 2.1 betas add: Deye Cloud, the price plan, charge / discharge now, backup and restore, Battery Pack sensors |
| [Installation](Installation) | HACS and manual install steps |
| [Configuration](Configuration) | Initial setup, the Configure options, and parallel systems |
| [Solar Forecast](Solar-Forecast) | Predicted PV yield, irradiance and weather sensors |
| [Tariff Manager](Tariff-Manager) | Automatic battery charging & discharging based on electricity price |
| [Virtual Slot Scheduler](Virtual-Slot-Scheduler) | Up to 10 HA-side charge/discharge windows per inverter, written onto the inverter's six time slots |
| [Entities Reference](Entities-Reference) | Full list of sensors, numbers and switches |
| [Dashboard](Dashboard) | Optional generated Lovelace dashboard — how to turn it on and customise it |
| [Automations](Automations) | The integration's actions and ready-to-use automation examples |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [Architecture](Architecture) | Code structure, API details, developer notes |

## Quick facts

- **Inverter access:** Sunsynk cloud API (`api.sunsynk.net` or `pv.inteless.com`); *2.1 beta:* also Deye Cloud, for Deye inverters on a SOLARMAN / LSW logger
- **Poll interval:** configurable, default 5 minutes (300 s), minimum 60 s
- **Platforms:** `sensor`, `number`, `switch`, `text`; *2.1 beta:* also `select` (System Work Mode, Energy Mode)
- **Entities per inverter:** ~60 sensors, ~30 numbers, ~25 switches, ~6 text entities
- **Solar Forecast:** 7 additional sensors via [Open-Meteo](https://open-meteo.com) (free, no API key), including a self-calibrating monthly performance ratio learned from actual PV output
- **Tariff Manager:** automatic charging/discharging based on any HA price sensor, with optional separate import/export price sensors for tariffs where the two aren't linked; all thresholds adjustable as Number entities
- **Virtual Slot Scheduler:** up to 10 HA-side charge/discharge windows per inverter (or parallel group), written onto the six physical time slots while there is something to do, with live Tariff Manager price overrides taking priority; with nothing to do your own timer stays
- **Parallel systems:** a parallel group's slave is recognised and every write goes to its master; currents and sell power are checked against what the group as a whole may draw from a shared battery or put on the grid
- **Safety limits:** charge/discharge currents are checked against the inverter's own Max A and the battery's BMS limit, and an optional **Maximum export power** caps what scheduled selling slots may put out
- **Reliable writes:** every setting write is built from a fresh read, confirmed by reading it back, and sent again if the inverter lost it
- **Action permissions:** control actions need a user who may control the inverter; optionally administrators only
- **Generator Power / Micro Inverter Power:** diagnostic sensors for anything wired into the generator port, shown only when the inverter reports one present
- **HA Diagnostics:** download a full diagnostic snapshot from the integration page
- **HA Repairs:** integration raises issues automatically on auth failure, inverter going offline, or a settings write that still doesn't take on the inverter after being sent again
- **HA Actions (services):** `force_charge`, `force_discharge`, `set_work_mode`, `set_virtual_slot`, `clear_virtual_slot` for use in automations — see [Automations](Automations#actions). *2.1 beta:* also `charge_now_start` / `_stop`, `discharge_now_start` / `_stop`, `backup_settings` and `restore_settings`
- **Battery Pack sensors** *(2.1 beta)*: SOC, SOH, voltage, current, power, temperature and cycles of each Sunsynk battery bank and pack the cloud lists
- **Dashboard:** an optional generated Lovelace dashboard, off by default since 2.0 — turn it on in Configure
- **Credentials:** API server, email and password can be updated any time from Configure — no need to delete and re-add the integration
- **Translations:** UI available in English, Polish, German, French, Afrikaans, Russian, Spanish, Czech, Chinese (Simplified)
- **HA version:** 2024.1 or newer
- **GitHub:** https://github.com/MarcinG81/SunSynk_HA_Integration
