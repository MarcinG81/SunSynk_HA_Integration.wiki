# Virtual Slot Scheduler

> **Status: released in 1.7.0.** Ships disabled by default (same pattern
> as the Tariff Manager switch) — turning it on takes ownership of
> physical time slots 1 & 2, so read this whole page before enabling it.
> Virtual slot charging/discharging was confirmed working against real
> hardware during testing on the `feature/tariff-virtual-slots` branch;
> if you hit anything that doesn't match this page, please open an
> issue. Follow-up on [discussion #10](https://github.com/MarcinG81/SunSynk_HA_Integration/discussions/10) and [issue #11](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/11).

## The problem this solves

The [Tariff Manager](Tariff-Manager) only ever changes the inverter's
global `chargeCurrent` / `dischargeCurrent` limits based on electricity
price. It never touches the Sunsynk time slots that actually gate
*whether* grid charging/discharging is permitted at all. If no enabled
time slot covers the current hour, a Tariff Manager "charging started"
event does nothing on the inverter — while the integration's own state
still claims charging is active. See the ["Interaction with Sunsynk time
slots"](Tariff-Manager#interaction-with-sunsynk-time-slots) section on
the Tariff Manager page for the full writeup of that limitation.

Sunsynk/Deye time-of-use slots complicate a straightforward fix: a slot
has **no independent end time** — it runs from its own start time until
whichever slot has the next start time (slot 6 wraps to slot 1 the
following day). That makes it impossible to freely toggle a single slot
on/off at an arbitrary price-driven moment without disturbing the rest of
the day's schedule if other slots are also configured manually.

## How it works

The Virtual Slot Scheduler takes **exclusive ownership of physical time
slots 1 and 2** (slots 3-6 are turned off once and left alone — nothing
you've configured manually there is touched) and treats them as a
rolling pair:

- One physical slot is always **current** — its start time is `<= now`
  and it holds whatever should be in force right now.
- The other is **next** — pre-armed with the next known time-based
  transition from your virtual schedule.
- When "now" reaches the armed slot's start time, the roles swap and a
  fresh transition is armed into the newly-inactive slot.

This lets you define up to **10 virtual charge/discharge windows** in HA
— more granular than the inverter's native 6 slots — without fighting
the single-breakpoint-per-slot hardware limitation.

A live price decision from the Tariff Manager (`is_charging_active` /
`is_discharging_active`) always takes priority over the virtual schedule
and is applied **instantly** by patching whichever physical slot is
currently active — it doesn't need a breakpoint of its own, so there's no
delay waiting for a slot boundary.

Priority order, highest first:

1. **Tariff Manager price override** (if enabled and currently active)
2. **Virtual slot** with the highest `priority` whose time window covers
   now (ties broken by shorter duration, then lowest slot ID)
3. **Idle** — nothing scheduled; normal charge/discharge currents are
   restored if configured

## Setup

1. Turn on the **Virtual Slot Scheduler** switch entity — like the
   Tariff Manager, it starts **OFF** and must be enabled manually. On
   first enable it disables physical slots 3-6.
2. Define virtual slots with the `sunsynk.set_virtual_slot` service.
3. Watch the **Virtual Slot Scheduler** diagnostic sensor to see what's
   active and why.

## `sunsynk.set_virtual_slot`

Defines or replaces one of up to 10 virtual slots. Calling again with the
same `slot_id` replaces that slot's definition.

| Field | Required | Description |
|---|---|---|
| `serial` | yes | Target inverter serial |
| `slot_id` | yes | 1-10 |
| `start` | yes | `HH:MM`, 24h |
| `end` | yes | `HH:MM`. May be before `start` to wrap past midnight |
| `mode` | yes | `charge` / `discharge` / `idle` |
| `weekdays` | no | `mon`…`sun`, defaults to every day |
| `current` | no | Amps — written to `chargeCurrent` (mode `charge`) or `dischargeCurrent` (mode `discharge`) while this slot is active and no price override is running |
| `target_soc` | no | %  — stop-charging SOC (mode `charge`) or stop-discharging/minimum SOC (mode `discharge`); written to the owned physical slot's capacity field |
| `sell_power` | no | Watts — max export power while discharging, default 0 |
| `priority` | no | Higher wins on overlapping windows, default 0 |
| `enabled` | no | Default `true` — set `false` to keep a definition without scheduling it |

Example — cheap overnight charge to 90%, discharge to sell 16:00-19:00:

```yaml
service: sunsynk.set_virtual_slot
data:
  serial: "2222222222"
  slot_id: 1
  start: "00:00"
  end: "06:00"
  mode: charge
  current: 100
  target_soc: 90
  priority: 5

service: sunsynk.set_virtual_slot
data:
  serial: "2222222222"
  slot_id: 2
  start: "16:00"
  end: "19:00"
  mode: discharge
  current: 60
  target_soc: 20
  sell_power: 4000
  priority: 5
```

## `sunsynk.clear_virtual_slot`

Removes a previously defined slot.

| Field | Required | Description |
|---|---|---|
| `serial` | yes | Target inverter serial |
| `slot_id` | yes | 1-10 |

## Entities

### Virtual Slot Scheduler `switch`

- Starts **OFF**
- Turning **ON** disables physical slots 3-6 and immediately arms slots 1
  & 2 from the current virtual schedule
- Turning **OFF** disables both owned physical slots (`time1on` /
  `time2on`); virtual slot definitions themselves are kept

### Virtual Slot Scheduler `sensor` (diagnostic)

- **State:** `disabled` / `none` (idle) / `price_override` /
  `virtual_slot:<id>`
- **Attributes:**
  - `current_physical_slot` — which physical slot (1 or 2) is presently
    "current"
  - `next_boundary` — ISO timestamp of the next armed transition
  - `virtual_slots` — full list of defined slots

## Known limitations / open questions

- Virtual-slot charging/discharging was confirmed on real hardware before
  release, but coverage is limited to what's been tested so far — the
  slot-chaining assumptions (start-time-only, ordering by
  next-start-across-all-six-slots) come from community knowledge of
  Deye/Sunsynk ToU behaviour. If your inverter behaves differently,
  please report it.
- No overlap validation at `set_virtual_slot` time — two same-priority
  slots covering the same window resolve deterministically (shorter
  duration, then lowest slot ID) but silently; there's no warning.
- If Home Assistant restarts while the scheduler is enabled, it
  re-bootstraps from scratch on next enable rather than resuming
  mid-window — harmless, but causes one extra write cycle.
