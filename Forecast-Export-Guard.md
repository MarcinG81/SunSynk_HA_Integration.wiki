# Forecast Export Guard

> **Status: on a test branch, not released yet.** Starts disabled — same
> pattern as the Tariff Manager and Virtual Slot Scheduler switches.

## The idea

If tomorrow's solar forecast is only enough — or not enough — to refill
the battery from its current SOC, today's surplus is worth more kept in
the battery than sold to the grid: it means tomorrow won't fully recharge
you, so today's spare energy should go toward getting the battery as full
as possible instead of being exported. Conversely, if tomorrow's forecast
comfortably exceeds what's needed to refill the battery, there's nothing
to conserve for — export today's surplus as usual.

The "battery is already full" case falls out of the same comparison for
free: at 100% SOC, the energy needed to refill it is 0, so any positive
forecast clears the sell threshold and export stays on. No special case
needed — it's just what the formula does at that boundary.

## How it works

Once per calendar day, in a window before sunrise:

1. Compute how much energy the battery needs to reach 100% from its
   current SOC: `capacity_kwh × (100 − soc) / 100` (capacity in kWh is
   derived from the battery's Ah rating and voltage).
2. Compare that to tomorrow's forecast (from the [Solar Forecast](Solar-Forecast) feature), scaled by a configurable margin.
3. If the forecast is at or below that threshold → **hold back**: disable `solarSell`, so today's surplus charges the battery instead of being exported.
4. If the forecast clears the threshold → **sell**: enable `solarSell` as usual.

This only touches the `solarSell` register (the inverter's master
export-permission toggle) — it doesn't touch time slots, currents, or
anything the Tariff Manager or Virtual Slot Scheduler manage, so there's
no conflict with either.

### Why evaluate before sunrise, once a day

Waiting until shortly before sunrise means the weather forecast feeding
the decision is as fresh as possible, while still locking in a decision
before that day's own solar production starts (so the whole day benefits
from it, not just from whenever you happened to check). Evaluating only
once per day — rather than continuously — avoids the decision flipping
back and forth if the forecast or SOC hover near the threshold.

Sunrise time is computed from your Home Assistant location (the same
astral calculation HA's own `sun` integration uses) — no dependency on
the `sun` entity being enabled, and no separate latitude/longitude
configuration needed beyond what's already set for Solar Forecast.

If Home Assistant is offline through an entire day's evaluation window,
that day's decision is skipped — the guard doesn't try to catch up mid-day, it just waits for tomorrow's window. Turning the guard on mid-day
(e.g. right after installing it) evaluates immediately rather than
waiting, so you're not left in an unknown state until the next sunrise.

## Interaction with Virtual Slot Scheduler and Tariff Manager

No register conflict — this guard only ever writes `solarSell`; the
[Virtual Slot Scheduler](Virtual-Slot-Scheduler) writes `time{n}on`,
`cap{n}`, `sellTime{n}Pac`, `sellTime{n}` and (via the Tariff Manager)
`chargeCurrent`/`dischargeCurrent`. Nothing here overwrites anything
there.

There is a functional relationship, though. Per Sunsynk's own
documentation, `solarSell` ("solar export") is a **prerequisite** for the
sell feature to do anything at all — a slot configured to discharge/sell
still needs `solarSell` enabled for that to actually reach the grid. So:

- Guard = **holding back** (`solarSell` off) → suppresses selling even if
  a Virtual Slot Scheduler slot is actively configured to discharge and
  sell at that moment. The guard effectively has veto power over selling.
- Guard = **selling** (`solarSell` on) → doesn't force anything by
  itself. If the currently active slot is a charge or idle slot rather
  than a discharge slot, there's nothing to sell regardless.
- **Charging is untouched either way** — `solarSell` only gates export,
  not the Virtual Slot Scheduler's charge-mode permission windows.

This combination (guard holding back while a discharge slot is active)
hasn't been tested on real hardware — if you run both features together,
it's worth confirming.

## Setup

Requires [Solar Forecast](Solar-Forecast) to be configured (needs
tomorrow's kWh estimate) — the switch and its entities aren't created
without it.

1. Turn on the **Forecast Export Guard** switch — starts OFF.
2. Optionally adjust **Forecast Guard Margin** (default 100%) and
   **Forecast Guard Sunrise Offset** (default 60 minutes).

## Entities

### Switch

| Entity | Notes |
|---|---|
| Forecast Export Guard | Starts OFF. Turning on evaluates immediately |

### Number entities (Config)

| Entity | Range | Notes |
|---|---|---|
| Forecast Guard Margin | 50–200%, default 100 | Sell threshold = energy needed × margin/100. Raise it to be more conservative (require a bigger forecast surplus before allowing export), lower it to be more permissive |
| Forecast Guard Sunrise Offset | 0–240 minutes, default 60 | How long before sunrise to evaluate |

### Sensor (diagnostic)

| Entity | States | Notes |
|---|---|---|
| Forecast Export Guard | `disabled` / `no_forecast` / `selling` / `holding_back` | Attributes: `forecast_tomorrow_kwh`, `battery_capacity_kwh`, `battery_soc`, `energy_needed_kwh`, `sell_threshold_kwh`, `margin_percent`, `sunrise_offset_minutes` |

`no_forecast` means the forecast or battery data wasn't available at
evaluation time — the guard **fails open** in that case (leaves
`solarSell` untouched rather than guessing) so a temporary data hiccup
never silently blocks your export.

## Known limitations

- Not yet tested against a live account through an actual sunrise
  evaluation cycle — logic is covered by unit tests against a mocked
  clock/forecast, not a real day's run.
- Only manages the single `solarSell` master toggle, not more granular
  per-slot sell permissions (`sellTime{n}En`) — those stay under your own
  manual control.
- See ["Interaction with Virtual Slot Scheduler and Tariff Manager"](#interaction-with-virtual-slot-scheduler-and-tariff-manager)
  above — the guard can veto a Virtual Slot Scheduler discharge slot's
  selling, but that specific combination is untested on real hardware.
