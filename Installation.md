# Installation

## Prerequisites

Before you install, make sure you have:

1. A **Sunsynk account** at [home.sunsynk.net](https://home.sunsynk.net) (or a Deye/Inteless account at [pv.inteless.com](https://pv.inteless.com))
2. Your inverter **connected to the Sunsynk cloud** — the dongle LED should be green and data should be visible in the Sunsynk app
3. Your **inverter serial number** — visible in the Sunsynk app under *Device → About* or in the web portal URL
4. **No MFA on your Sunsynk account** — multi-factor authentication is not supported by the API. Disable it before setting up the integration.

*2.1 beta:* for a Deye inverter on a SOLARMAN / LSW logger, which reports to **Deye Cloud** instead, you need a Deye Cloud account with the inverter on it and your own free developer app at [developer.deyecloud.com](https://developer.deyecloud.com/) for its App ID and App Secret. No serial number: the inverters are picked from the account. See [What's new in 2.1](Whats-New-in-2.1#deye-cloud-inverters).

---

## Option A — HACS (recommended)

[HACS](https://hacs.xyz) (Home Assistant Community Store) handles installation and future updates automatically.

1. Open **HACS** in your Home Assistant sidebar
2. Click the **three-dot menu (⋮)** in the top-right corner → **Custom repositories**
3. Paste the repository URL:
   ```
   https://github.com/MarcinG81/SunSynk_HA_Integration
   ```
4. Set **Category** to `Integration` → click **Add**
5. Find **SunSynk HA Integration** in the HACS list → click **Download**
6. **Restart Home Assistant** (Developer Tools → Restart, or Settings → System → Restart)
7. Continue to [Configuration](Configuration)

### Updating via HACS

HACS will notify you when a new version is available. Go to HACS → Integrations → SunSynk HA Integration → Update. A HA restart is required after updating.

Beta and release-candidate versions (e.g. `2.0.0-rc.1`) only show up if you turn on **Show beta versions** for this integration in HACS.

---

## Option B — Manual install

1. Download or clone the repository:
   ```bash
   git clone https://github.com/MarcinG81/SunSynk_HA_Integration.git
   ```
2. Copy the whole `custom_components/sunsynk/` folder, with all its files and subfolders, into your HA configuration directory:
   ```
   config/
   └── custom_components/
       └── sunsynk/
           ├── __init__.py
           ├── manifest.json
           ├── …
           ├── api/
           ├── translations/
           └── www/
   ```
3. **Restart Home Assistant**
4. Continue to [Configuration](Configuration)

### Updating manually

Pull the latest version and copy the updated `custom_components/sunsynk/` folder again, then restart HA.

---

## Upgrading from 1.9.x

2.0 keeps your entities and their entity IDs. Before you update:

1. **Take a Home Assistant backup.** Virtual slot schedules move to one schedule per inverter (or parallel group), the old shared record is removed, and the two Virtual Slot Scheduler entities get new unique IDs; their entity IDs are kept. Going back to 1.9.x without restoring the backup leaves an empty virtual slot schedule and may create duplicate virtual slot entities with a `_2` suffix.
2. **The generated dashboard is now opt-in.** If you use it, tick **Create and maintain Sunsynk dashboard** in Configure after updating. A dashboard already created stays, it just isn't updated any more until you tick it.
3. **Parallel systems:** make sure every inverter of the group, master and slaves, is in the serial field. See [Configuration: Parallel systems](Configuration#parallel-masterslave-systems).

What changed is listed in the [changelog](https://github.com/MarcinG81/SunSynk_HA_Integration/blob/main/CHANGELOG.md) under 2.0.0 and its betas.

---

## Verifying the install

After restarting HA, go to **Settings → Devices & Services → Add Integration** and search for **Sunsynk**. If it appears in the list, the installation was successful.

If it doesn't appear, check **Settings → System → Logs** for any errors mentioning `sunsynk`.
