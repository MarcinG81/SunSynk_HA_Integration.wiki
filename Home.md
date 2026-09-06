# Sunsynk / Deye Solar Inverter — Home Assistant Integration

A native Home Assistant integration for monitoring and controlling **Sunsynk** and **Deye** hybrid solar inverters via the Sunsynk cloud API. No add-on, no YAML, no Docker container — everything is configured through the Home Assistant UI.

## Why this integration exists

The Sunsynk Wi-Fi dongle **has no local API**. It communicates exclusively with the Sunsynk cloud, so cloud polling is the only option. The existing community solution was an **add-on** (a separate sidecar process), not a real HA integration — meaning no proper device model, no entity registry, no Config Flow UI, and no HACS update support. This integration was written from scratch as a proper native component.

## Pages

| Page | Description |
|---|---|
| [Installation](Installation) | HACS and manual install steps |
| [Configuration](Configuration) | Initial setup — API server, credentials, serials |
| [Solar Forecast](Solar-Forecast) | Predicted PV yield, irradiance and weather sensors |
| [Tariff Manager](Tariff-Manager) | Automatic battery charging & discharging based on electricity price |
| [Virtual Slot Scheduler](Virtual-Slot-Scheduler) | Up to 10 HA-side charge/discharge windows resolved onto physical time slots 1 & 6 |
| [Forecast Export Guard](Forecast-Export-Guard) *(test branch, unreleased)* | Holds back grid export when tomorrow's solar forecast won't refill the battery |
| [Entities Reference](Entities-Reference) | Full list of sensors, numbers and switches |
| [Dashboard](Dashboard) | Auto-generated Lovelace dashboard — how it works and how to customise |
| [Automations](Automations) | Ready-to-use automation examples |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [Architecture](Architecture) | Code structure, API details, developer notes |

## Quick facts

- **Inverter access:** Sunsynk cloud API (`api.sunsynk.net` or `pv.inteless.com`)
- **Poll interval:** configurable, default 5 minutes (300 s), minimum 60 s
- **Platforms:** `sensor`, `number`, `switch`, `text`
- **Entities per inverter:** ~60 sensors, ~30 numbers, ~25 switches, ~6 text entities
- **Solar Forecast:** 7 additional sensors via [Open-Meteo](https://open-meteo.com) (free, no API key), including a self-calibrating monthly performance ratio learned from actual PV output
- **Tariff Manager:** automatic charging/discharging based on any HA price sensor, with optional separate import/export price sensors for tariffs where the two aren't linked; all thresholds adjustable as Number entities
- **Virtual Slot Scheduler:** up to 10 HA-side charge/discharge windows resolved onto physical time slots 1 & 6, with live Tariff Manager price overrides taking priority
- **Generator Power / Micro Inverter Power:** diagnostic sensors for anything wired into the generator port, shown only when the inverter reports one present
- **HA Diagnostics:** download a full diagnostic snapshot from the integration page
- **HA Repairs:** integration raises issues automatically on auth failure, inverter going offline, or a settings write that doesn't take on the inverter
- **HA Services:** `force_charge`, `force_discharge`, `set_work_mode`, `set_virtual_slot`, `clear_virtual_slot` for use in automations
- **Credentials:** API server, email and password can be updated any time from Configure — no need to delete and re-add the integration
- **Translations:** UI available in English, Polish, German, French, Afrikaans, Russian, Spanish, Czech, Chinese (Simplified)
- **HA version:** 2024.1 or newer
- **GitHub:** https://github.com/MarcinG81/SunSynk_HA_Integration
