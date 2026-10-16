# Virtual Slot Scheduler

> **Status: released in 1.7.0, physical slot ownership fixed in 1.7.1, a
> write-reliability bug fixed in 1.8.2, write verification added in
> 1.9.0, a missing "Sell" permission fix (wrong field name) and
> 30-minute slot-time validation added in 1.9.1, parallel/multi-inverter
> write handling widened in 1.9.2 and further fixed in 1.9.3, the "Sell"
> permission field name corrected in 1.9.4, slot writes scoped to
> their own slot in 1.9.5, slot 1 given a controlled end time via
> slot 2 in 1.9.6, a price-override discharge no longer capped at 0 W
> export in 1.9.7, and the 1.9.1 30-minute slot-time restriction relaxed
> back to any well-formed `HH:MM` in 1.9.8 (it turned out to be
> inverter-model-dependent, not universal).** Ships disabled by default (same
> pattern as the Tariff Manager switch) — turning it on takes ownership of
> physical time slots 1 & 6, so read this whole page before enabling it.
> If you installed 1.7.0 and a virtual slot with a start time later than
> another slot's didn't seem to do anything, that's the bug fixed in
> 1.7.1. **If you're on any version before 1.8.2**, a slot could also end
> up left disabled even when the code correctly turned it on — Home
> Assistant debounces the settings-refresh call this integration used to
> rely on, so writing a slot's `on`/`cap`/sell-power/start fields as four
> back-to-back calls (which every slot update does) could have later
> fields in that burst silently revert `time{n}on` back to off. If your
> slots have seemed unreliable, update to 1.8.2 or later and see if it
> holds. See "Known limitations" below for both.
> Follow-up on [discussion #10](https://github.com/MarcinG81/SunSynk_HA_Integration/discussions/10) and [issue #11](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/11).

### What changed in 2.0

- **One schedule per inverter** (*2.0.0-beta.1*). Each independent inverter, or each parallel group's master, has its own scheduler, switch and up to 10 virtual slots. A parallel slave shares its master's. **Take a Home Assistant backup before upgrading from 1.9.x:** the old shared schedule is copied to each inverter and then removed.
- **Timer writes the inverter actually applies** (*2.0.0-beta.8, 1.9.11*). Every change to the System Mode timer page sends the whole page in one request, with each slot's Sell flag under whichever name the inverter uses (`sellTime{n}on` on Sunsynk models, `sellTime{n}En` on Deye ones) and every value in the format the inverter reports it.
- **No window left running after it ends** (*2.0.0-beta.12*). Between windows the idle period used to be planned from 00:00, so once a window had ended the next one was already armed and took over, e.g. a 10:00–12:00 discharge still in force at 13:00. The idle period now starts when the last window ended, and a window more than a day away is only armed the day before. See [What's coming up next](#resolving-what-should-be-active-on-every-tick).
- **Window currents within the battery's limit** (*2.0.0-beta.12*). A window's current is lowered to the battery BMS limit shared between a parallel group's inverters, and `set_virtual_slot` refuses one above the inverter's Max A — see [Tariff Manager: Current limits](Tariff-Manager#current-limits).
- **Sell power within what may be exported** (*2.0.0-beta.13*). A discharge window never sells more than the inverter's rated power, or its share of [Maximum export power](Configuration#maximum-export-power). `set_virtual_slot` refuses a sell power above that, and says which limit applies.
- **Your own timer stays when there's nothing to do** (*2.0.0-beta.14*) — see [below](#nothing-to-do-your-own-timer-stays).
- **The window's own current comes back after a price override** (*2.0.0-beta.12*), and a failed restore of the normal currents when switching off is kept and retried, also across restarts.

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

Sunsynk/Deye time-of-use slots complicate a straightforward fix. Per
Sunsynk's own support article ["Avoiding Conflicts in the System Mode
Timer"](https://support.sunsynk.com/support/solutions/articles/103000400771-avoiding-conflicts-in-the-system-mode-timer):
the 6 slots **must** be set chronologically — each slot's start time must
be later than the previous one — and **only Timer 6 is allowed to roll
across midnight into Timer 1**. No other pair can wrap, and a
lower-numbered slot with a *later* time-of-day than a higher-numbered one
is exactly the "conflict" that article warns about — the inverter won't
reliably act on the out-of-order slot.

## How it works

### The core idea: 10 virtual slots, 2 physical registers

Sunsynk's own System Mode Timer only gives you 6 physical slots, and (per
the constraint above) really only lets you use them safely if every
slot's start time increases monotonically — which is awkward for
anything beyond a couple of fixed daily windows. The Virtual Slot
Scheduler lets you define up to **10 windows in Home Assistant** instead,
each with its own time range, mode, current, target SOC and (for
discharge) sell power — and resolves whichever one actually matters
*right now* onto the inverter, recomputing on every tick rather than
trying to pre-load all 10 onto hardware that only has 6 slots.

To do that safely it takes **exclusive ownership of physical slots 1 and
6** — the only pair the firmware allows to wrap past midnight — and
disables slots 2-5 once, on first enable (see ["Slot 2's borrowed
role"](#slot-2s-borrowed-role-since-196) below for the one exception).

### Resolving "what should be active" on every tick

Every tick (on each coordinator refresh, and immediately after any
`set_virtual_slot`/`clear_virtual_slot` call or Tariff Manager state
change) the scheduler works out two things independently:

1. **What's active right now** — the highest-`priority` virtual slot
   whose time window contains the current moment (ties broken by
   shorter duration, then lowest slot ID), or idle if nothing matches.
2. **What's coming up next** — the earliest point in time at which that
   answer could change: either the active window's own end, or the next
   enabled slot's start, whichever comes first.

Two rules keep the timer in step with that answer (*since 2.0.0-beta.12*):

- **An idle period starts when the last window ended**, not at 00:00. The
  physical slot holding "now" runs from its own start to the other slot's
  start, so it must start before now and after the previous day's
  occurrence of the upcoming boundary.
- **A boundary more than a day away isn't armed yet.** The timer repeats
  every day, so a Monday-only window armed on Thursday would start on
  Friday. Until it's less than a day away, both owned slots hold whatever
  is in force now.

These two answers — "active" and "upcoming" — are exactly the two things
that need to live on physical hardware at once: one slot holding what
should be happening *now*, one slot pre-armed with what should happen
*next*, so the inverter can switch over on its own the instant the clock
reaches that boundary, with no HA-side polling latency.

### Slot 1 vs slot 6: assigned by time-of-day, not by "current/next"

This is the part that trips people up: slot 1 and slot 6 are **not** a
"current slot" / "next slot" pair that swaps roles. They're assigned
purely by comparing the two answers' time-of-day as `HH:MM` strings:

- Whichever of (active, upcoming) has the **earlier** `HH:MM` always goes
  on **slot 1**.
- Whichever has the **later** `HH:MM` — including a window that wraps
  past midnight — always goes on **slot 6**.

Which one is actually "in force" flips between physical slot 1 and slot
6 as the day progresses, but slot 1's start time-of-day is *always* ≤
slot 6's. That's deliberate: it's the only way to guarantee the
chronological-ordering rule at the top of this page is never violated,
no matter what you've scheduled. (Reported and fixed in 1.7.1 — see
"Known limitations" below.)

A live price decision from the Tariff Manager (`is_charging_active` /
`is_discharging_active`) always takes priority over the virtual
schedule, and is applied **instantly** by patching whichever physical
slot is currently active (cap / sell power / on-flag) without touching
its start time — it doesn't need a breakpoint of its own, so there's no
delay waiting for a slot boundary.

A price-driven discharge sells at each inverter's share of [Maximum
export power](Configuration#maximum-export-power) if one is set, otherwise
at the inverter's rated power. The Tariff Manager owns the charge and
discharge currents while it's active.

Priority order, highest first:

1. **Tariff Manager price override** (if enabled and currently active)
2. **Virtual slot** with the highest `priority` whose time window covers
   now (ties broken by shorter duration, then lowest slot ID) — a higher
   `priority` number always wins, e.g. `priority: 2` beats `priority: 1`
3. **Idle** — nothing scheduled; normal charge/discharge currents are
   restored if configured

### Nothing to do: your own timer stays

*Since 2.0.0-beta.14.* With the scheduler on but **no enabled virtual slot and no Tariff Manager decision**, it doesn't touch the timer at all: your own System Mode timer stays in force.

- **It takes slots 1 and 6 only when there is something to drive**: a window you add, or a Tariff Manager charge or discharge.
- **When that ends and there's nothing left to do, it puts your own timer back exactly as it was**, so you can use Tariff Manager with the scheduler on and no virtual slots, and never find your schedule changed afterwards. Suggested by pay4property ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21)).
- **While it waits, it keeps track of your timer.** A change you make in the Sunsynk app is what comes back after the next decision. Settings from a failed refresh are never taken as yours.
- **It never takes over without a capture of your timer.** Turned on before the first poll, it waits until it has your settings (never from a failed refresh), so there is always something to put back.
- **Removing or disabling your last window** puts your timer back and, if the window had its own current, the normal charge and discharge currents too.
- **After a restart** with a capture from before, your timer is put back first, since the inverter may still hold the scheduler's layout. A failed put-back is retried on every refresh.

### Slot 2's borrowed role (since 1.9.6)

Sunsynk doesn't give a slot an explicit "end time" field — a slot's end
is *derived* from the next physical slot's own start time, and this
turned out to apply even to a disabled slot. Slot 1 is always followed
by slot 2 in that derivation, but slot 2 was never one of the two slots
this scheduler owns — so slot 2's leftover start time from whatever was
configured *before* the scheduler took ownership was silently capping
slot 1's real end. A reporter caught this directly on the inverter
screen: a virtual window meant to run 21:00-21:30 showed as "21:00 -
05:30", where 05:30 was slot 2's old, untouched grid-charge start.

Slot 2 is still never enabled — `time2on` stays off, so it never charges
or discharges on its own — but its **start time** is now kept pinned to
slot 6's start on every write. That's always a validly-ordered value:
since slot 1 is defined as whichever boundary has the earlier
time-of-day, `slot1_start ≤ slot6_start` holds by construction, so slot
2 (bounding slot 1) can never end up earlier than slot 1 itself. Slots
3-5 are not touched this way — only the slot 1 → slot 2 boundary was
ever directly implicated in reports.

### Writing it out: idempotent, grouped, redirect-aware

Nothing above happens on a fixed timer of its own — it's re-evaluated
every tick, but only **actually written** to the inverter when the
computed values differ from what was last written (tracked per physical
slot, per the live current/SOC register, and for the slot 2 boundary).
An unattended system that isn't changing state generates no API traffic
beyond the normal coordinator poll.

When a write does happen, it goes through the same coordinator path as
every other setting in this integration:

- **Write-verification** re-reads the value back and raises a Home
  Assistant Repair on a genuine mismatch — see below.
- **Settings-group payload scoping**: Sunsynk's write API requires
  certain related fields to travel together in one payload or it treats
  the missing ones as blanked, but a slot's own 6 fields (`on`, `cap`,
  sell power, start, sell-permission, sell-voltage) are grouped with
  *only each other* — never with any other slot, and never with
  unrelated global settings. This used to be one 36-key group covering
  every slot at once; a parallel-inverter reporter's screen visibly
  flickered from writing far more than needed on every change, and it
  reintroduced exactly the kind of stale-neighbor-value problem slot 2's
  boundary pinning above had to work around. See the changelog history
  under "Write verification" for the full story (#21).
- **Parallel/multi-inverter redirect**: on a system with a parallel
  slave inverter, every write this scheduler makes is automatically
  redirected to the group's master — see below.

## Setup

1. Turn on the **Virtual Slot Scheduler** switch entity — like the
   Tariff Manager, it starts **OFF** and must be enabled manually. On
   first enable it disables physical slots 2-5.
2. Define virtual slots with the `sunsynk.set_virtual_slot` service.
3. Watch the **Virtual Slot Scheduler** diagnostic sensor to see what's
   active and why.

## `sunsynk.set_virtual_slot`

Defines or replaces one of up to 10 virtual slots. Calling again with the
same `slot_id` replaces that slot's definition.

| Field | Required | Description |
|---|---|---|
| `serial` | yes | Target inverter serial. A parallel slave's serial selects its master's schedule |
| `slot_id` | yes | 1-10 |
| `start` | yes | `HH:MM`, 24h |
| `end` | yes | `HH:MM`. May be before `start` to wrap past midnight |
| `mode` | yes | `charge` / `discharge` / `idle` |
| `weekdays` | no | `mon`…`sun`, defaults to every day |
| `current` | no | Amps, per inverter — written to `chargeCurrent` (mode `charge`) or `dischargeCurrent` (mode `discharge`) while this slot is active and no price override is running. Refused above the inverter's Max A or its share of a fixed BMS limit; lowered when written if a parallel group would exceed what the BMS allows at that moment |
| `target_soc` | no | %  — stop-charging SOC (mode `charge`) or stop-discharging/minimum SOC (mode `discharge`); written to the owned physical slot's capacity field |
| `sell_power` | no | Watts, per inverter — the slot's power while discharging, default 0. For mode `discharge` it is refused above the lower of the inverter's rated power and its share of Maximum export power, and the error says which applies, e.g. *"may sell at most 5500 W (inverter rated 12000 W, maximum export 11000 W shared by 2 inverters = 5500 W each)"*. A window saved earlier is lowered when it's written. Idle and charge windows aren't checked: they don't export |
| `priority` | no | Higher number wins when two virtual slots' time windows overlap — e.g. `priority: 2` beats `priority: 1`. Default 0. |
| `enabled` | no | Default `true` — set `false` to keep a definition without scheduling it |

You don't need to think about which physical slot (1 or 6) anything ends
up on — the scheduler works that out itself based on time-of-day, and
gets it right even if your windows wrap past midnight.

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
- Turning **ON** captures your current timer settings. *Since
  2.0.0-beta.14* it only takes over (turning physical slots 2-5 off and
  computing slots 1 & 6) once there is a window or a Tariff Manager decision
  to drive; before that, it turned slots 2-5 off and took 1 & 6 straight away
- Turning **OFF** puts back the exact timer settings captured before the
  scheduler took ownership, and restores the normal charge and discharge
  currents. Virtual slot definitions themselves are kept. A restore that
  fails is retried on every refresh until it succeeds, also after a
  restart
- The on/off choice is kept across restarts

### Virtual Slot Scheduler `sensor` (diagnostic)

- **State:** `disabled` / `none` (idle) / `price_override` /
  `virtual_slot:<id>`
- **Attributes:**
  - `current_physical_slot` — which physical slot (1 or 6) is presently
    active
  - `next_boundary` — ISO timestamp of the next transition
  - `virtual_slots` — full list of defined slots

### Export Power Limit `sensor` (diagnostic)

*Since 2.0.0-beta.14.* One per scheduler.

![Export Power Limit in Developer Tools: 11000 W, 5500 W per inverter, Max Sell Power 24000 W in total](images/export-power-limit-sensor.png)

- **State:** your [Maximum export power](Configuration#maximum-export-power), in W (unknown if none is set)
- **Attributes:** `inverters` (in the group), `limit_per_inverter`, `rated_power_per_inverter`, `rated_power_total`, `max_sell_power_per_inverter`, `max_sell_power_total`, and `max_sell_power_above_limit`, which flags an inverter Max Sell Power that, added up across the group, allows more than your limit. That matters because solar export follows Max Sell Power, not this limit

## Write verification (fail-safe, since 1.9.0)

Every setting write is followed by a fresh, uncached read of that setting
straight from the Sunsynk API. If the value read back doesn't match what
was sent, a Home Assistant [Repair](https://www.home-assistant.io/integrations/repairs/)
is raised under Settings → System → Repairs, naming the inverter and the
setting that didn't take (e.g. the inverter or dongle silently rejected
it — out of range, briefly offline, or otherwise). The repair clears
itself automatically the next time that setting is written and confirmed.

The comparison tolerates the API's own quirks (booleans echoed as
`"true"`/`"false"` strings against the `1`/`0` we send, numbers with
inconsistent formatting) so this doesn't false-positive on a normal
successful write — only a genuine mismatch raises a repair.

If the confirming read itself fails (e.g. a transient network error),
the write is still treated as successful — verification is a fail-safe
on top of the write, not a requirement for it.

*Since 1.9.1:* on a parallel/multi-inverter setup, the confirming read
waits 2 seconds first. One such setup's API acknowledges a write ("send
command success") before it has actually propagated to the physical
inverter — reading back immediately raced ahead of that and raised a
false Repair for practically every write. ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21))

*Since 1.9.1, widened in 1.9.2:* on a parallel/multi-inverter setup, a
slave inverter never independently keeps *any* setting — the master
periodically overwrites it, and this integration writing to both units
separately just raced against that sync. 1.9.1 first fixed this for
battery settings only (`chargeCurrent`, `dischargeCurrent`), since a
diagnostics dump had made time-slot settings look fine written
independently — that turned out to be a timing artifact: writing a
slot's start time to the slave *on the Sunsynk portal itself* silently
reverted to the master's value 10-15 seconds later, well outside this
integration's 2-second verification window. 1.9.2 widened the redirect
to every setting — all writes to a parallel slave redirect to that
group's master instead (detected via the `equipMode` field already
present in the data this integration polls); non-parallel accounts are
unaffected.

*Since 1.9.3:* the redirect alone wasn't quite enough — Tariff Manager
and Virtual Slot Scheduler both still looped over every *configured*
serial and wrote each setting once per serial, so a parallel group's
master ended up receiving the same setting **twice** per tick (once via
the redirected slave call, once via its own). A second write landing
right behind the first was, on its own, enough to make the master
intermittently reject/revert one of them. Both features now iterate a
deduplicated list (the slave already collapsed into its master), so each
setting is written exactly once per distinct physical target — this is
also where the "roughly halves per-tick API writes on parallel accounts"
side effect actually took effect, not 1.9.2.

*Since 1.9.5:* a single slot write (e.g. `time1on`) used to resend every
*other* slot's cached data too — all 36 System Mode Timer keys across all
6 slots, plus unrelated global settings — because the write-payload
builder groups certain settings so a write doesn't accidentally blank out
fields the API expects alongside it, and the group it used for any slot
field was that entire 36-key set rather than just the slot actually being
written. On a parallel/dual-inverter setup a reporter confirmed this (a)
multiplied write volume enough to visibly desync master/slave — the
inverter screen visibly flickered many times per write, with intermittent
Repairs raised against both units — and (b) reintroduced a stale,
untouched slot's own start time into the payload, which silently
corrupted the *targeted* slot's end time, since Sunsynk derives slot N's
end from slot N+1's start. Each slot write now only carries its own 6
fields; non-slot System Mode Timer settings (`solarSell`, `pvMaxLimit`,
`sysWorkMode`, weekday flags, generator timer on-flags) are unaffected —
only the slot-indexed fields were ever implicated.
([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21))

## Time-of-day granularity

*Since 1.9.1, relaxed in 1.9.8.* 1.9.1 restricted slot start/end times to
`:00`/`:30` minute values, after one reporter's Sunsynk portal test
silently rejected `22:45` — assumed at the time to be a hard inverter-side
requirement, also seemingly supported by
[chattersley/sunsynk-home-assistant](https://github.com/chattersley/sunsynk-home-assistant)'s
docs describing the portal's slots as 30-minute. A later reporter's
real-world use of [Predbat](https://github.com/springfall2008/batpred) —
which writes 5-minute-granularity schedules straight through this same
settings-write API — showed their inverter accepts and executes
non-`:00`/`:30` values without issue
([#25](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/25)).
The portal's dropdown turned out to be a UI convention, not a universal
API/firmware constraint, and apparently varies by inverter model or
firmware version. `sunsynk.set_virtual_slot`'s `start`/`end` fields and
the manual "Time Slot N Start" text entities now only validate a
well-formed `HH:MM` — if your specific inverter silently ignores a
non-`:00`/`:30` value (as the original #21 reporter's did), stick to
`:00`/`:30` on yours; there's currently no way for this integration to
know which behavior your hardware has other than testing it.

## Design notes: why this is (and isn't) complicated

This feature has grown a fair amount of machinery since 1.7.0 — dynamic
slot 1/6 reassignment, a borrowed slot 2 boundary, per-slot write-payload
scoping, a parallel-inverter write redirect, three separate
change-detection caches, write verification with a delay. Worth asking
directly: is that overengineered? Reviewing it end to end (2026-09-30):

**Traced to a real, evidenced constraint — not speculative, not
gold-plating:**
- Owning only slots 1 & 6, and the earlier/later assignment rule, comes
  directly from Sunsynk's own documented ordering constraint plus a real
  failure (#10/1.7.1) on physical hardware when it was violated.
- The slot 2 boundary pin exists because slot 1 otherwise has *no*
  controlled end at all — not a nice-to-have, a functional gap, found by
  a reporter watching their own inverter screen (#21/1.9.6).
- Per-slot write-payload scoping replaced a single 36-key group after
  that wider group was shown (screen recordings, Repairs) to both
  multiply write volume and reintroduce the exact stale-neighbor-value
  problem slot 2's fix had to work around (#21/1.9.5).
- The parallel-inverter redirect (`write_target_serials` +
  `_resolve_parallel_write_target`) exists because a slave inverter
  doesn't independently retain *any* setting — confirmed by the same
  reporter writing directly on the Sunsynk portal, bypassing this
  integration entirely, and watching the slave's value revert on its
  own. Two separate mechanisms doing similar-looking work isn't
  accidental duplication: `write_target_serials` stops *this
  integration's own* write loops from iterating a slave at all (avoiding
  the double-write-to-master bug fixed in 1.9.3), while
  `_resolve_parallel_write_target` is the last line of defense inside
  `async_write_setting()` itself — it also catches a user directly
  toggling one of the manual switch/number entities exposed for the
  slave's own device, a path that never goes through
  `write_target_serials`.
- Write verification's delay and value-tolerant comparison both trace to
  specific false-positive Repairs seen in production (a relayed "success"
  response racing ahead of actual propagation; booleans/numbers echoed
  back in different string formats).

**A real, if minor, simplification opportunity:** the three
change-detection caches (`_last_written` per physical slot,
`_last_current_key` for the live current/SOC register, and
`_last_written_slot2_boundary`) are hand-rolled separately with slightly
different shapes, rather than one generic "write if changed" helper
keyed by a logical name. Functionally fine and fully tested — this is a
style observation, not a bug, and hasn't been acted on since refactoring
working, tested write-path code carries its own risk without a concrete
need.

**One open question, not yet answered by evidence:** slots 3-5 still
carry whatever start times they had before the scheduler took ownership.
If Sunsynk's ordering validation also considers conflicts *between*
disabled slots (not just disabled-vs-enabled), a future report might
show the same class of bug slot 2 just got fixed for. No evidence either
way yet — see "Known limitations" below.

## Known limitations / open questions

- **Open question, since 1.9.6:** slot 2's start is now pinned to slot 6's
  to give slot 1 a controlled end (see "Slot 2's borrowed role" above),
  but slots 3-5 still carry whatever start times they had before the
  scheduler took ownership. If Sunsynk's ordering validation also
  considers conflicts *between* disabled slots (not just
  disabled-vs-enabled), a setup could theoretically still hit a
  chronological-ordering conflict there. No evidence of this yet on any
  reported setup.
  ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21))
- **Fixed in 1.9.1, field name corrected in 1.9.4:** discharge slots
  never enabled the per-slot **"Sell"** permission — a separate field
  Sunsynk added specifically so battery discharge can be sold to the grid
  while System Work Mode is Zero-Export/Limited to Home, without
  switching to Selling First
  ([Sunsynk support article](https://support.sunsynk.com/support/solutions/articles/103000400768-classic-elite-new-sell-feature)).
  A virtual discharge slot (or a live Tariff Manager price override)
  could have `on`, `cap` and sell-power all correctly set and still
  export nothing on an inverter in that work mode. 1.9.1 wrote this as
  `sellTime{n}En`, guessed from naming convention — that field doesn't
  actually exist in the Sunsynk API, so the 1.9.1 fix silently did
  nothing. A reporter's own raw settings dump showed the real field is
  `sellTime{n}on`: `sellTime3on` was `true` for the one slot they'd
  manually ticked "Sell" on via the inverter screen. (Deye-built inverters
  *do* call it `sellTime{n}En`; since 1.9.11 / 2.0.0-beta.8 the scheduler
  writes whichever name the inverter reports.) 1.9.4 corrects the
  field name, and also fixes the write-payload grouping so
  `sellTime{n}on` actually gets sent alongside its own slot's other
  fields instead of alone (a lone-field write was silently dropped by
  the API). If your account uses Selling First rather than
  Zero-Export/Limited to Home, this likely never affected you.
  ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21))
- **Fixed in 1.7.1:** 1.7.0 owned physical slots 1 and 2, and could
  assign a later time-of-day to slot 1 than slot 2 — which violates
  Sunsynk's chronological-ordering rule and made the inverter silently
  ignore the out-of-order slot. Reported against a real Sunsynk Acure
  inverter in [discussion #10](https://github.com/MarcinG81/SunSynk_HA_Integration/discussions/10).
  Ownership moved to slots 1 & 6 (the only pair the firmware allows to
  wrap past midnight), with the ordering invariant now enforced on every
  tick. If you're still on 1.7.0, update.
- **Fixed in 1.8.2:** every slot update writes `on`, `cap`, sell-power and
  `start` as four separate sequential calls. Home Assistant debounces the
  post-write refresh (10-second cooldown) — only the first call in a fast
  burst actually got a confirmed cache refresh, so every call after it
  built its "preserve the other fields" payload from data that predated
  the writes in between. In practice this meant `time{n}on` (written
  first) could get silently reverted back to off by the writes that
  followed it in the same burst — only the *last* field written in a
  burst reliably stuck. Reproduced with a regression test; fixed by
  updating the coordinator's own cache immediately after each write
  instead of relying on the debounced refresh. If your slots have seemed
  unreliable, update to 1.8.2 or later.
- No overlap validation at `set_virtual_slot` time — two same-priority
  slots covering the same window resolve deterministically (shorter
  duration, then lowest slot ID) but silently; there's no warning.
- If Home Assistant restarts while the scheduler is enabled, it
  recomputes from scratch on the next tick rather than resuming
  mid-window — harmless, but may cause one extra write cycle.
