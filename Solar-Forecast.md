# Solar Forecast

The integration can fetch weather and solar irradiance data from [Open-Meteo](https://open-meteo.com) — a free, open-source weather API that requires no account and no API key. This produces seven additional sensor entities that show predicted PV yield, current weather conditions, and the self-calibrating performance ratio behind the forecast.

---

## Sensors provided

All forecast sensors appear under a virtual device called **Solar Forecast** in HA.

| Entity | Unit | Description |
|---|---|---|
| `sensor.solar_forecast_today` | kWh | Predicted PV yield for the current day |
| `sensor.solar_forecast_tomorrow` | kWh | Predicted PV yield for the next day |
| `sensor.solar_forecast_cloud_cover` | % | Cloud coverage for the current hour |
| `sensor.solar_forecast_precipitation` | mm | Precipitation for the current hour |
| `sensor.solar_forecast_ghi` | W/m² | Global Horizontal Irradiance — total solar energy hitting a horizontal surface |
| `sensor.solar_forecast_dni` | W/m² | Direct Normal Irradiance — solar energy from the direct beam |
| `sensor.solar_forecast_performance_ratio_calibrated` | — | *(diagnostic, since 1.6.18)* The learned performance ratio currently applied to the active calendar month — see [Self-calibrating performance ratio](#self-calibrating-performance-ratio) below |

> **Note on entity IDs:** Entity IDs are generated from the device name "Solar Forecast" combined with the entity name. If your HA already has an entity named `solar_forecast_today` from another integration, HA will append `_2` to avoid conflicts. Check the actual entity IDs in Settings → Devices & Services → Solar Forecast.

---

## How the kWh forecast is calculated

*Since 2.0*, "today", "tomorrow" and the current hour are those of the forecast location (from Open-Meteo's UTC offset), not of the Home Assistant installation, in case the two are in different time zones.

Open-Meteo provides hourly Global Horizontal Irradiance (GHI) values in W/m². The integration sums them over all daylight hours and converts to expected output:

```
kWh = Σ(GHI_hour / 1000) × panel_kWp × performance_ratio
```

- **GHI / 1000** converts W/m² to kW/m² for a 1-hour window
- **panel_kWp** scales to your actual panel area and peak capacity
- **performance_ratio** accounts for inverter losses, cable losses, soiling, temperature derating — typically 0.75–0.85 for a well-maintained system

This is a standard simplified PV yield calculation (PVWatts method). It does not account for panel tilt, azimuth or shading. For a more precise model you would need a dedicated solar forecasting service.

---

## Self-calibrating performance ratio

*Since v1.6.18.* Instead of using one fixed `performance_ratio` forever, the integration now **learns a separate ratio for each calendar month**:

- On every forecast refresh, it compares that day's actual PV generation (`pv.etoday`, summed across all configured inverters) against what the irradiance model would have predicted with a ratio of 1
- When the day rolls over, the observed ratio is folded into an exponential moving average (α = 0.2) for that calendar month, so recent days count more than old ones but a single unusual day can't swing the estimate
- Days where the irradiance model predicts less than 0.5 kWh are skipped (too noisy to calibrate from), and the learned ratio is clamped to 0.3–1.1
- Each month therefore converges on its own ratio over time — e.g. December's ratio ends up lower than June's to reflect sun angle, without you doing anything

The configured **Performance Ratio** option is now only the *seed* value: it's used for a given month until enough daily samples have accumulated, after which the learned monthly ratio takes over automatically. The currently-applied ratio for the active month is exposed as the **Performance Ratio (Calibrated)** diagnostic sensor (`sensor.solar_forecast_performance_ratio_calibrated`).

Learned ratios are stored in HA's storage (per config entry) and persist across restarts. *Since 2.0*, the day being tracked and its latest modelled and actual production are saved too, so a restart around midnight no longer loses that day's sample. There is nothing to configure — this runs automatically once forecast is enabled.

---

## Setup

1. Go to **Settings → Devices & Services → Sunsynk → Configure**
2. Fill in the forecast fields:

| Field | Required | Description |
|---|---|---|
| **Panel Peak Power (kWp)** | Yes | Total installed panel capacity in kilowatt-peak. This is the only field required to enable forecast. |
| **Latitude** | No | Your location latitude. Defaults to your HA home location if left blank. |
| **Longitude** | No | Your location longitude. Defaults to your HA home location if left blank. |
| **Performance Ratio** | No | Efficiency factor 0–1. Default `0.80`. Used as the seed value per month until self-calibration (see above) has enough samples to take over. |

**Leave Panel kWp blank** to disable the forecast feature entirely (no forecast entities will be created).

3. Click **Submit** — the integration reloads and the seven forecast sensors appear in HA.

---

## Using your HA home location

If you leave Latitude and Longitude blank, the integration uses `hass.config.latitude` and `hass.config.longitude` — the home location you set in **Settings → System → General → Home Location**. This is the recommended approach for most users.

You only need to override lat/lon if your panels are at a different location than your HA server (e.g. a remote farm installation).

---

## Update frequency

Forecast data refreshes every **30 minutes**. Open-Meteo updates its forecast model multiple times per day. The GHI/DNI/cloud/precipitation values reflect the current hour from the latest forecast run.

---

## Accuracy notes

- Open-Meteo uses the ICON, GFS or ERA5 weather model depending on your region
- Forecast accuracy drops beyond 2 days — this integration only fetches 2 days
- GHI-based yield estimation does not account for panel orientation, tilt angle or shading
- Real output will be lower during high-temperature days (panels lose ~0.4%/°C above 25°C)
- Since v1.6.18 the performance ratio is learned per month from your own system's actual output (see [above](#self-calibrating-performance-ratio)), so seasonal derating (soiling, sun angle, average temperature) is captured automatically — it just takes a few days per month to converge

For a perfect forecast, pair this with [Solcast](https://solcast.com) (separate HACS integration) which provides rooftop-specific satellite-based forecasts.

---

## Automation ideas

### Boost charge current when tomorrow's forecast is poor

```yaml
automation:
  - alias: "Boost charge when little sun forecast tomorrow"
    trigger:
      - platform: numeric_state
        entity_id: sensor.solar_forecast_tomorrow
        below: 5
        for: "00:10:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.sunsynk_YOURSERIAL_setting_charge_current
        data:
          value: 100
    mode: single
```

### Skip grid sell on cloudy days

```yaml
automation:
  - alias: "Disable sell when cloudy"
    trigger:
      - platform: numeric_state
        entity_id: sensor.solar_forecast_cloud_cover
        above: 80
    action:
      - service: switch.turn_off
        target:
          entity_id: switch.sunsynk_YOURSERIAL_setting_solar_sell
```

### Morning notification with today's forecast

```yaml
automation:
  - alias: "Morning solar forecast notification"
    trigger:
      - platform: time
        at: "07:00:00"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "Solar Forecast"
          message: >
            Today: {{ states('sensor.solar_forecast_today') }} kWh
            Tomorrow: {{ states('sensor.solar_forecast_tomorrow') }} kWh
            Cloud cover now: {{ states('sensor.solar_forecast_cloud_cover') }}%
```
