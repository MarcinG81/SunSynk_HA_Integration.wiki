# Troubleshooting

## How to read the logs

All integration log messages are prefixed with `sunsynk`. To filter them:

**Settings → System → Logs** → search for `sunsynk`

To enable debug-level logging, add to your `configuration.yaml`:

```yaml
logger:
  default: warning
  logs:
    custom_components.sunsynk: debug
```

Then restart HA and reproduce the problem. Disable debug logging again afterwards — it is verbose.

---

### What to look for (since 2.0.0-beta.14)

With debug logging on, every settings write shows up as `Writing to inverter <serial>: {changed values} (N fields in the request)`, and a parallel slave's write as `Write for parallel slave <slave> goes to its master <master>`. A failed write is a warning naming the settings. Tariff Manager logs the current it actually set (`Tariff [<serial>]: charging at 96 A`), and the Virtual Slot Scheduler logs when it takes the timer over, when it hands it back, and each change of what's in force (`Virtual slots [<serial>]: now virtual_slot:1 (discharge) on timer slot 6, next change …`).

## HA Repairs

The integration raises issues automatically in the HA **Repair** dashboard (**Settings → System → Repairs**):

| Issue | Severity | Cause | Clears when |
|---|---|---|---|
| Sunsynk authentication failed | Error | Cloud API rejected credentials | Next successful authentication |
| Inverter {serial} is offline | Warning | No data returned for a serial number | Next successful data fetch for that serial |
| Setting {setting_key} did not apply on {serial} | Warning | The inverter still didn't report a written value after about a minute, even after it was sent again up to three times | The next confirmed write of that setting |

These replace log hunting for the most common failure modes — check Repairs first before enabling debug logging.

---

## Authentication problems

### "Invalid credentials" on setup

- Double-check email and password in the [Sunsynk web portal](https://home.sunsynk.net)
- **MFA (2-factor authentication) is not supported** — log into the Sunsynk web portal, go to Account Settings and disable MFA before configuring the integration
- Some special characters in passwords can cause issues — try resetting to a password using only alphanumeric characters and common symbols

### "Cannot connect to API"

- Check that your HA server has outbound internet access on port 443
- Verify you are using the correct API server: `api.sunsynk.net` for Sunsynk, `pv.inteless.com` for Deye/Inteless
- The Sunsynk API occasionally has outages — check [Sunsynk service status](https://status.sunsynk.net) or community forums
- Try the connection from your HA server: `curl -I https://api.sunsynk.net`

### Integration keeps asking for credentials after restart

The integration stores credentials in the HA config entry, in Home Assistant's `.storage` folder (not encrypted). If credentials are lost after restart, your HA secrets/storage may have an issue. Try deleting and re-adding the integration.

### I changed my Sunsynk portal password and the integration stopped working

Since v1.6.17 you don't need to delete and re-add the integration. Go to **Settings → Devices & Services → Sunsynk → Configure** and update the **Password** field (leave it blank to keep the old one, fill it in to change it). See [Configuration → Updating your login credentials](Configuration#updating-your-login-credentials).

---

## No data / sensors unavailable

### All sensors show "Unavailable"

1. Check the inverter is online in the Sunsynk app (dongle LED green, data updating in app)
2. Go to **Settings → Devices & Services → Sunsynk → (⋮) → Reload** to force a fresh fetch
3. Check logs for errors during the `_async_update_data` call
4. The Sunsynk cloud itself may be slow — wait 10 minutes and try again

### Sensors have old values / not updating

- The Sunsynk cloud updates inverter data every ~5 minutes regardless of your HA refresh interval
- If `Last Cloud Update` sensor is not advancing, the inverter is not sending data to the cloud (check dongle connection)
- If `Last Cloud Update` advances but HA values are stale, check your `Refresh Interval` setting

### Some sensors missing (MPPT, phases, battery slots)

These are **dynamic sensors** discovered on the first successful data fetch:
- MPPT sensors (`pv_mppt_1_power`, etc.) — only created if the API returns MPPT data for your inverter
- Phase sensors (`grid_phase_1_voltage`, etc.) — only for 3-phase inverters
- Battery 1 / Battery 2 sensors (`battery_1_soc`, etc.) — only if the Sunsynk cloud reports a non-zero voltage for that battery (`batteryVolt1` / `batteryVolt2`). On many setups it doesn't, even with two batteries in parallel
- *2.1 beta:* Battery Pack sensors (`battery_pack_1_soc`, etc.) — only for Sunsynk batteries the cloud lists under Equipment → Battery; batteries of other makes get none. See [Battery Pack sensors](Whats-New-in-2.1#battery-pack-sensors)

If the first data fetch failed, dynamic sensors are never registered. Fix the underlying issue (authentication, connectivity) and reload the integration. They will be created on the next successful fetch.

---

## Writable settings not applying

### Setting reverts after writing

The entity shows the value you sent until the inverter confirms it, for up to about a minute: some inverters take that long to report a new value. If the inverter still reports the old value then, the write is sent again, up to three times (*since 2.0.0-beta.18*), and only then a Repair is raised and the entity shows what the inverter reports. If the value was changed elsewhere in the meantime, e.g. in the Sunsynk app, that value is kept and nothing is resent. Check the logs for API error responses, and see [Architecture: Write verification](Architecture#write-verification-and-resending).

### "Setting … did not apply" Repair

The inverter or dongle didn't apply the value: out of range, not supported by the firmware, or the inverter was offline. On a parallel slave, check the master is in the serial field, since a slave reverts its own settings to the master's. The Repair clears itself the next time that setting is written and confirmed.

### "Failed to write setting" in logs

- The inverter may be offline or not accepting commands
- Some settings require related settings to be written together (e.g. battery settings are always written as a group — the integration handles this automatically, but make sure the current settings are readable)
- Some settings only matter with certain other settings, e.g. the time slots only apply while the timer is on (the portal's **Use Timer**, the **Peak and Valley** switch here, `peakAndVallery`)

### Charge or discharge current snaps back to a strange value (e.g. 1040)

With a lithium BMS connected, some inverters, e.g. a Deye parallel master, report the BMS's own limits in the `chargeCurrent` / `dischargeCurrent` fields and keep putting them back. A value you write is replaced on the next poll. The number isn't a setting anyone made: the limit that actually applies is the inverter's **Max A** (`batteryMaxCurrentCharge` / `batteryMaxCurrentDischarge`) and what the BMS allows. See [Tariff Manager: Current limits](Tariff-Manager#current-limits).

### "Too high" when saving a current

Configure and the actions refuse a charge or discharge current above the inverter's Max A or the battery's BMS limit, shared between a parallel group's inverters. A higher value would have no effect. Use the maximum the message shows.

### Number entity shows wrong range or unit

The integration uses ranges from the API response. If your inverter firmware reports different min/max values, reload the integration after a successful data fetch.

---

## Dashboard issues

### Dashboard not appearing in sidebar

Since 2.0 the generated dashboard is **off by default**. Open **Configure**, tick **Create and maintain Sunsynk dashboard** and submit — see [Dashboard](Dashboard).

If it's on and still missing, the registration can fail if Lovelace's internal state is unusual. Check logs for `Sunsynk: dashboard` errors. Try reloading the integration. If it still doesn't appear, create the dashboard manually (see [Dashboard](Dashboard)).

### The power flow shows 0 W for the house or the grid

Fixed in 2.1.0-beta.7: the house is then the cloud's load power and the grid box the grid power. On 2.0, or on your own copy of the card, give `essential_power` the **Load Total Power** sensor and `grid_ct_power_172` the **Grid Power** sensor (see [Dashboard](Dashboard#sunsynk-power-flow-card)).

### Dashboard shows wrong entity IDs / entities missing

The dashboard is generated from the entity registry at setup time. If entities were registered after the dashboard was generated (e.g. dynamic MPPT sensors appeared later), reload the integration to regenerate the dashboard.

### Forecast cards not showing in dashboard

The forecast cards are only included in the auto-generated dashboard when forecast entities are registered at dashboard generation time. Steps:

1. Confirm forecast is configured — **Settings → Devices & Services → Sunsynk → Configure** → check kWp is set
2. Check that `sensor.solar_forecast_today` exists in **Settings → Entities**
3. Reload the integration — **Settings → Devices & Services → Sunsynk → (⋮) → Reload**
4. The dashboard will be regenerated including the forecast cards

---

## Deye Cloud issues (2.1 beta)

### The email is refused

Try the username set in your Deye Cloud account settings instead. Check the data centre is the one shown on your developer app (EMEA / APAC is `eu`), and that the App ID and App Secret were pasted without spaces.

### No settings for some inverters

Deye Cloud doesn't offer settings for every model: on the accounts tested, single-phase inverters answer "config point not supported" for all of them, even when the Deye Cloud app can change them. Those inverters get sensors only.

### The inverter shows as offline

Deye Cloud keeps answering with an offline logger's last values, so the integration doesn't take them as current: the inverter is shown as offline and a Repair is raised. **Last Cloud Update** shows when it last reported. Deye loggers upload about every 5 minutes, so a refresh interval below 300 s gives nothing newer.

---

## Solar forecast issues

### Forecast sensors show "Unavailable"

- Check outbound internet access to `api.open-meteo.com` from your HA server
- Look in logs for `Open-Meteo request failed`
- Open-Meteo is free and rarely has outages, but it does happen — wait and it will retry in 30 minutes

### Forecast kWh values seem too high or too low

- Verify your **panel kWp** value — this is the peak DC power of all your panels combined (e.g. 20 panels × 400W = 8.0 kWp)
- Since v1.6.18 you shouldn't need to hand-tune the **performance ratio** for long — the integration learns a ratio per calendar month from your actual `pv.etoday` output and overrides the configured value once it has a few days of samples for that month (see [Solar Forecast → Self-calibrating performance ratio](Solar-Forecast#self-calibrating-performance-ratio)). Check `sensor.solar_forecast_performance_ratio_calibrated` to see what's currently being applied. Early in a new month, or right after enabling forecast, it still falls back to the configured seed value (typical: new system 0.80, older/dusty system 0.70, premium modern inverter 0.85)
- The forecast uses GHI (horizontal irradiance) and does not account for panel tilt or azimuth — tilted south-facing panels will usually outperform the forecast on clear days, while flat or north-facing panels may underperform

### GHI/DNI sensors show 0 at night

This is correct. Open-Meteo returns 0 W/m² for irradiance during nighttime hours.

---

## Multiple inverter issues

### One inverter works, another shows unavailable

Each inverter is fetched independently. If one fails, the integration keeps the last known good data for that serial and logs an error. The working inverter continues updating normally. Check the failing inverter's serial number and its connectivity to the Sunsynk cloud.

### A parallel slave's settings don't change

That's expected: a slave copies its master's settings and reverts changes made to it directly. The integration sends every write for a slave to its master — make sure **both** serials are configured, so the master can be found. See [Configuration: Parallel systems](Configuration#parallel-masterslave-systems).

### Entities from two inverters are mixed up

Entity IDs are generated from the device alias (inverter name). If two inverters have the same alias, HA will append `_2` to the second. Set unique aliases in the Sunsynk app for each inverter.

---

## Reporting a bug

Open an issue at [GitHub Issues](https://github.com/MarcinG81/SunSynk_HA_Integration/issues) and include:

1. **HA version** (Settings → System → About)
2. **Integration version** (HACS → Integrations → SunSynk HA Integration)
3. **Inverter model and firmware version** (`sensor.{prefix}_firmware_master_version`)
4. **Relevant log lines** (with debug logging enabled)
5. **Steps to reproduce** the problem
