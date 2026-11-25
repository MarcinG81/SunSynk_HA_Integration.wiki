# Configuration

## Initial setup

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **Sunsynk** and click it
3. *2.1 beta:* choose the cloud your inverters report to: **Sunsynk Connect / Inteless**, or **Deye Cloud** for Deye inverters on a SOLARMAN / LSW logger (see [What's new in 2.1](Whats-New-in-2.1#deye-cloud-inverters)). 2.0 goes straight to the form below.

   ![Setup: which cloud do your inverters report to?](images/setup-menu.png)

4. Fill in the setup form:

| Field | Description |
|---|---|
| **API Server** | `api.sunsynk.net` for Sunsynk inverters, `pv.inteless.com` for Deye / Inteless inverters |
| **Email** | Your Sunsynk (or Deye) account email address |
| **Password** | Your account password. MFA accounts are not supported — disable MFA before setup. |
| **Inverter Serial Number(s)** | Your inverter serial number. For multiple inverters, separate with semicolons: `SN123456;SN789012` |
| **Refresh Interval (seconds)** | How often to poll the API. Default: `300` (5 minutes). Minimum: `60`. The Sunsynk cloud itself updates every ~5 minutes, so polling faster has no real benefit. |

5. Click **Submit**. The integration will validate your credentials and create a device entry for each serial number.

---

## Where to find your serial number

- **Sunsynk app:** tap your inverter → *About* → Serial Number
- **Sunsynk web portal:** [home.sunsynk.net](https://home.sunsynk.net) → your plant → the serial is visible in the URL and device info
- **Physical inverter:** label on the side of the inverter unit

---

## Multiple inverters

Enter all serial numbers in a single field, separated by semicolons with no spaces:

```
SN123456;SN789012;SN345678
```

Each serial creates a separate **device** in Home Assistant. All devices share the same polling coordinator — they are all fetched together in each refresh cycle.

---

## Parallel (master/slave) systems

Add **every** inverter of a parallel group, master and slaves, in the serial field. The integration reads each inverter's parallel role from its settings (`parallel`, and `equipMode` 1 = master, 0 = slave) and:

- **Sends every setting change to the group's master.** A slave copies the master's settings and reverts any change made to it directly, so writing to it is pointless. An action called with a slave's serial goes to its master, and the slave shares the master's virtual slot schedule.
- **Never mixes up installations.** *Since 2.0.0-beta.12:* with more than one parallel group in one integration entry, a slave is only routed to a master on its own plant. If it can't tell which master is the slave's, it doesn't redirect at all.
- **Remembers the group through a bad read.** *Since 2.0.0-rc.1:* if reading one inverter's settings fails, its last confirmed role is kept until it reports a different one, so a slave never briefly becomes a write target of its own and the battery limit stays shared.
- **Counts the whole group for limits.** Each inverter applies the same per-inverter current and sell power on its own, so a pair at 240 A draws 480 A from a shared battery, and a pair selling 12000 W each can put out 24 kW. Battery and export limits are shared between the inverters — see [Tariff Manager](Tariff-Manager#current-limits) and [Maximum export power](#maximum-export-power) below.

If an inverter's role has never been read yet (e.g. the first poll failed), nothing is redirected or dropped until it can be.

---

## Options (after setup)

To change settings after initial setup:

**Settings → Devices & Services → Sunsynk → Configure**

*Screenshots are from a demo parallel pair, not a real installation.*

![Configure: account, serials, dashboard and admin-only options](images/configure-general.png)

You can change:
- **API Server, Email, Password** — since v1.6.17 (see [below](#updating-your-login-credentials))
- **Inverter Serial Number(s)** — add or remove inverters
- **Refresh Interval** — adjust polling frequency
- **Create and maintain Sunsynk dashboard** — off by default since 2.0 (see [Dashboard](Dashboard))
- **Allow only administrators to use control actions** — see [below](#admin-only-control)
- **Solar Forecast** fields — enable or disable predicted yield sensors (see [Solar Forecast](Solar-Forecast))
- **Tariff Manager** fields — configure automatic charging/discharging based on electricity price (see [Tariff Manager](Tariff-Manager))
- **Maximum export power, whole system (W)** — see [below](#maximum-export-power)
- **Test mode** for Tariff Manager — *since 2.0.0-beta.14*, see [Tariff Manager](Tariff-Manager#test-mode)
- *2.1 beta:* **Stop selling solar at a negative export price**, the **price plan** (prices ahead, kWh to buy / sell a day and times to leave out) and the **Charge now / Discharge now** defaults — see [What's new in 2.1](Whats-New-in-2.1#tariff-manager-planning-by-the-prices-ahead)
- *2.1 beta, Deye Cloud entries:* **Experimental: change settings through Deye Cloud** — see [What's new in 2.1](Whats-New-in-2.1#deye-cloud-inverters)

Saving options triggers a **full reload** of the integration (all entities briefly become unavailable during reload).

A field you clear stays cleared when you save (*fixed in 2.0.0-beta.9 and 1.9.12*; before that a cleared Tariff Manager field came straight back).

---

## Admin-only control

*Since 2.0.0-beta.11.* Off by default.

**Who may run the control actions** (`sunsynk.force_charge`, `sunsynk.force_discharge`, `sunsynk.set_work_mode`, `sunsynk.set_virtual_slot` and `sunsynk.clear_virtual_slot`):
- Always a user who may control that inverter's entities, as with Home Assistant's own entity controls, so a read-only user can't change the inverter through an action (*since 2.0.0-beta.15 and 1.9.14*). Before, the actions didn't check the user at all unless this option was ticked: update, or tick the option on an older version.
- With **Allow only administrators to use control actions** ticked, the user must also be an administrator.
- Automations and scripts run without a user and are always allowed.

Only administrators can open Configure, so only they can change this option. The integration's number, switch and text entities follow Home Assistant's normal permissions.

---

## Maximum export power

*Since 2.0.0-beta.13.* Optional. The most a **selling** time slot may put out, for the whole system, in W — e.g. your G99/G100 permitted export (11000 for 11 kW).

- **Enter the total for the whole system.** In a parallel group it is shared between the inverters, because each one applies its slot's sell power on its own: 11000 W is 5500 W per inverter on a pair.
- **What it limits:** the sell power of the time slots the [Virtual Slot Scheduler](Virtual-Slot-Scheduler) writes, including a Tariff Manager discharge while the scheduler is on. A virtual discharge window set higher is lowered when it's written, and `sunsynk.set_virtual_slot` refuses one above the limit and says what the maximum is.
- **What it doesn't limit:**
  - **solar export** — surplus PV can still go to the grid up to the inverter's own **Max Sell Power** (`solarMaxSellPower`);
  - timer slots you set yourself;
  - Tariff Manager with the Virtual Slot Scheduler off, which only changes currents.
- **Idle and charge slots are never capped by it.** Their power is also what the battery may supply to the house, so capping them would push the house onto the grid.
- A slot's power is everything the inverter puts out, house plus export, so actual export is this figure minus what the house is using.
- **Max Sell Power doesn't limit a battery discharge.** Tested on a parallel pair: with 6 kW selling slots on each inverter, lowering Max Sell Power from 12 kW to 500 W left the export at about 11 kW. For battery export, the slot power, set through this option, is the only cap. ([#42](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/42))

*Since 2.0.0-beta.14*, the field's description in Configure shows how the saved value splits, e.g. "2 inverter(s) per group, so the saved value is 5500 W per inverter" (a form can't recalculate while you type), and the **Export Power Limit** sensor shows the limit and the inverters' own totals.

![Configure: Maximum export power with its split per inverter, and test mode](images/configure-export-test-mode.png)

Leave it blank for no limit here. **It doesn't replace your installation's export limitation:** an export limit you are required to keep must be enforced by the inverter itself (e.g. a CT and its export limit settings).

---

## Updating your login credentials

*Since v1.6.17.* If you change your Sunsynk/Deye portal password, or need to switch the account email or API server, you no longer need to delete and re-add the integration:

1. Go to **Settings → Devices & Services → Sunsynk → Configure**
2. Update **API Server**, **Email** and/or **Password** as needed
3. Leave **Password** blank to keep the currently saved password unchanged
4. Click **Submit**

The new credentials are re-validated against the Sunsynk API before saving — if they're rejected, the form shows an error and nothing is changed. Switching to an account/API-server combination that's already used by another Sunsynk config entry in this HA instance is also rejected, to avoid two entries fighting over the same account.

---

## Removing the integration

**Settings → Devices & Services → Sunsynk → (⋮) → Delete**

This removes all entities and devices. Your HA history data is preserved. A Sunsynk dashboard created by the **Create and maintain Sunsynk dashboard** option is NOT automatically removed — delete it manually from Settings → Dashboards if needed.

---

## API server selection

*2.1 beta:* Deye inverters on a SOLARMAN / LSW logger report to Deye Cloud instead: choose **Deye Cloud** when adding the integration, see [What's new in 2.1](Whats-New-in-2.1#deye-cloud-inverters).

| Inverter brand | API server |
|---|---|
| Sunsynk | `api.sunsynk.net` |
| Deye (sold as Deye, Sunsynk outside SA) | `pv.inteless.com` |
| Sol-Ark, Turbo-Energy, Uitplus, Sofar | Try `pv.inteless.com` first |

If you are unsure, check which URL the official app uses when you log in — the login screen usually states the endpoint, or check the network requests in your browser developer tools.

---

## Authentication details

The Sunsynk API uses **RSA-encrypted login** followed by an **OAuth2 bearer token**. The integration handles token caching and automatic refresh — you only need to enter your credentials once. Tokens are stored in memory and refreshed automatically when they expire. Your email and password are stored in the HA config entry, in Home Assistant's `.storage` folder. Home Assistant does **not** encrypt that file, so treat your HA configuration and its backups as containing your Sunsynk password. Diagnostics downloads redact the password, email and other personal details.
