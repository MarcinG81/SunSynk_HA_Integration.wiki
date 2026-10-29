# Dashboard

The integration can create and maintain a Lovelace dashboard for you. This page explains how to turn it on, what it contains, and how to customise it.

---

## Turning it on (off by default since 2.0)

*Since 2.0.0-beta.1* the generated dashboard is **opt-in**. The integration does not create or change any Lovelace dashboard, or register the Power Flow Card as a Lovelace resource, unless you ask it to:

1. **Settings → Devices & Services → Sunsynk → Configure**
2. Tick **Create and maintain Sunsynk dashboard**
3. Submit. The integration reloads and creates the dashboard.

Why it's off by default: keeping the dashboard up to date means writing Home Assistant's own Lovelace storage on every start and reload, and any change you make to the generated dashboard is overwritten. That shouldn't happen without you choosing it.

**Upgrading from 1.9.x:** a dashboard the integration created before stays where it is, but is no longer updated until you tick the option.

---

## How the generated dashboard works

When the option is on and the integration sets up, it:

1. Reads the inverter alias from the API to build a human-readable dashboard title
2. Looks up all registered entity IDs from the HA entity registry (so entity IDs are always correct, even if they differ from the expected default)
3. Creates or updates a Lovelace storage dashboard at a fixed URL path tied to your config entry
4. Registers it in the HA sidebar under "Solar {alias}"

While the option is on, the dashboard is regenerated every time the integration is reloaded. If you make manual changes to the dashboard through the UI, they will be **overwritten on next reload**. See [Customisation](#customisation) below for how to work around this.

---

## Views

### Overview

*Screenshots are from demo systems, not a real installation.*

![Overview: power flow, battery, solar, grid, today's energy and Tariff Manager](images/dashboard-overview.png)

The main view. Uses `type: panel` for a full-width layout. Contains (top to bottom):

**Sunsynk Power Flow Card** — live animated power flow diagram showing:
- PV generation and MPPT string breakdown
- Battery state, SOC and direction
- Grid import/export
- Load consumption
- Daily energy totals for each flow

*2.1.0-beta.7:* the house is the cloud's load power (**Load Total Power**) and the grid box the grid power. Before, the house read 0 W whenever the cloud reported the inverter's or the grid's power as 0, and the grid box always read 0 W. Restart Home Assistant after updating, and the generated dashboard picks both up.

**Quick Stats** — horizontal stack of four cards:
- Battery gauge (colour-coded: green >60%, yellow >30%, red below)
- Solar PV: power now, today and total
- Battery: SOC, power, voltage, current, temperature
- Grid: power, frequency, import/export today

**Solar Forecast** (only shown if forecast is configured):
- Two tile cards showing today's and tomorrow's predicted kWh yield
- Weather conditions glance: cloud cover, precipitation, GHI, DNI

**Tariff Manager** (only shown if Tariff Manager is configured):
- Compact entities card with the enable switch and current mode — see the dedicated **Tariff** view below for full controls and history

**Today's Energy** — six-entity glance card:
- PV generated, load consumed, battery charged, battery discharged, grid import, grid export

### Charts

Standard HA built-in chart cards:
- **Power history** (24 h) — solar, battery, grid, load
- **Battery SOC** (48 h)
- **Daily PV generation** (last 30 days, bar chart)
- **Daily energy balance** (last 14 days, bar chart) — import, charge, discharge, load
- **Temperatures** (24 h) — battery, DC, AC/IGBT

### Settings

All writable entities grouped logically:
- **System Mode** — work mode, energy mode, sell/export limits, zero export
- **Battery Settings** — shutdown/restart/low capacity, charge/discharge current limits, Grid Charge Current
- **Time Slots** — 6 slots with start time, SOC limit, slot power, grid charge enable switch and sell-time enable switch
- **Active Days** — enable/disable sell schedule per day of week
- **Generator** — start/on/off thresholds, charge enable, time slot enables

### Tariff

*Since v1.6.6.* Dedicated view for the [Tariff Manager](Tariff-Manager). Always present in the sidebar — if no **Import/Buy Price Sensor** is configured yet, it shows a markdown card linking directly to the integration's settings instead of empty cards.

![Tariff tab, from a 2.1 beta in test mode, with the price plan](images/dashboard-tariff.png)

When a price sensor is configured, it contains:
- **Tariff Manager** — enable switch, current mode, price quality
- **Cheap-rate Charging** — threshold, charge current, normal current, target SOC (Number entities, editable inline)
- **Peak-rate Discharging** — threshold, discharge current, normal current, minimum SOC (Number entities, editable inline)
- **Tariff Mode & Battery SOC** — 24-hour history graph
- *2.1 beta:* **Price Plan** (the Tariff Price Plan switch and the kWh to buy / sell numbers) and **Planned Slots**, when the [price plan](Whats-New-in-2.1#tariff-manager-planning-by-the-prices-ahead) is set up; and a test mode notice at the top of every view but the Overview while Tariff Manager is in test mode

The Price Quality entity's icon/state reflects both sensors when an [Export/Sell Price Sensor](Tariff-Manager#import-vs-export-price) *(since 1.9.0)* is also configured — see its attributes for the per-sensor breakdown.

### Virtual Slots

*Since v1.7.0.* Only shown once the [Virtual Slot Scheduler](Virtual-Slot-Scheduler) is configured.

![Virtual Slots tab during a Tariff Manager discharge](images/dashboard-virtual-slots.png)

Contains:
- **Virtual Slot Scheduler** — enable switch, current active source (`price_override` / `virtual_slot:<id>` / `none`), which physical slot (1 or 6) is presently active, and when the next transition happens
- **Configured Virtual Slots** — a live table (rendered from the diagnostic sensor's `virtual_slots` attribute) of every slot you've defined: start/end, mode, current, target SOC, priority, enabled
- **Add / remove a slot** — links into Developer Tools → Actions for `sunsynk.set_virtual_slot` / `sunsynk.clear_virtual_slot`, which render full forms thanks to the selectors defined in `services.yaml`. Home Assistant may open the action you used last instead of the one in the link, so check which action is selected at the top before running it.

### Diagnostics

Detailed read-only data for troubleshooting:
- Inverter info (firmware versions, serial, brand, model, status, Internal Power)
- Grid details (reactive power, power factor, totals)
- Battery details (BMS data, limits, voltages, Battery SOH)
- Generator *(since 1.9.0)* — Generator Power / Micro Inverter Power, only shown if the inverter reports either wired up (see [Entities Reference](Entities-Reference#generator))
- Plant Pricing (Current Energy Price, Manual Energy Price — see [Entities Reference](Entities-Reference#plant-pricing-entities))
- All-time totals

---

## Sunsynk Power Flow Card

The Power Flow Card is **bundled with this integration** — you do not need to install it separately from HACS. It is always served at `/sunsynk/sunsynk-power-flow-card.js`. With the dashboard option on, it is also registered as a Lovelace resource automatically. With it off, add `/sunsynk/sunsynk-power-flow-card.js` yourself as a JavaScript module resource (**Settings → Dashboards → ⋮ → Resources**) if you want to use the card on your own dashboards.

The card version bundled is **v7.3.3 by slipx06**. See the [original project](https://github.com/slipx06/sunsynk-power-flow-card) for full documentation on all card options.

> **If you customise the card manually** (Option B/C below): the card expects specific numbered entity keys like `pv1_power_186`, `battery_soc_184`, `grid_power_169` — not plain names like `pv1_power`. The grid box shows `grid_ct_power_172` and the house `essential_power`: give them the grid power and the load power sensors, as the generated dashboard does since 2.1.0-beta.7. The auto-generated dashboard already uses the correct keys (fixed in v1.6.16); if you copy the card config into your own dashboard, keep those numbered keys or the power flow diagram will silently fail to render.

---

## Customisation

Because the generated dashboard is overwritten on each reload while the option is on, the recommended approach for customisation is to **create a separate dashboard** and copy the cards you want to modify.

### Option A — Create a personal copy (recommended)

1. Open the auto-generated Solar dashboard
2. Click **Edit Dashboard** (pencil icon) → **three-dot menu** → **Raw Configuration Editor**
3. Select all and copy the YAML
4. Go to **Settings → Dashboards → Add Dashboard** — give it a custom name
5. Open it → Edit → Raw Configuration Editor → paste the copied YAML
6. Edit freely — this copy is not managed by the integration

### Option B — Use the YAML template

The repository includes a dashboard template at `dashboards/sunsynk-dashboard.yaml`. This is the same layout but uses the `INVERTER` placeholder instead of real entity IDs.

1. Download the file from the repository
2. Open it in a text editor and replace every occurrence of `INVERTER` with your entity prefix (e.g. `my_sunsynk`)
3. Import into a new HA dashboard via Raw Configuration Editor

### Option C — Turn the generated dashboard off

Untick **Create and maintain Sunsynk dashboard** in Configure. The integration then leaves Lovelace alone. A dashboard it created earlier stays until you delete it in **Settings → Dashboards**, and is no longer updated.

---

## Energy Dashboard integration

To add your inverter data to the HA **Energy Dashboard** (Settings → Energy):

| Category | Entity |
|---|---|
| Solar production | `sensor.{prefix}_pv_generation_today` |
| Grid consumption | `sensor.{prefix}_grid_import_today` |
| Return to grid | `sensor.{prefix}_grid_export_today` |
| Battery charging | `sensor.{prefix}_battery_charge_today` |
| Battery discharging | `sensor.{prefix}_battery_discharge_today` |

These sensors use `state_class: total_increasing` which HA requires for the energy dashboard.
