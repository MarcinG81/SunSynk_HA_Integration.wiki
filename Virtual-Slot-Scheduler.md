# Virtual Slot Scheduler

> **Status: released in 1.7.0, physical slot ownership fixed in 1.7.1, a
> write-reliability bug fixed in 1.8.2, write verification added in
> 1.9.0, a missing "Sell" permission fix (wrong field name) and
> 30-minute slot-time validation added in 1.9.1, parallel/multi-inverter
> write handling widened in 1.9.2 and further fixed in 1.9.3, the "Sell"
> permission field name corrected in 1.9.4, and slot writes scoped to
> their own slot in 1.9.5.** Ships disabled by default (same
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

The Virtual Slot Scheduler takes **exclusive ownership of physical time
slots 1 and 6** — the only pair the firmware actually supports wrapping
past midnight (slots 2-5 are turned off once and left alone; nothing
you've configured manually there is touched).

Rather than a symmetric "current/next" pair that can sit on either
physical slot, slot 1 and slot 6 have fixed roles: **slot 1 always holds
the earlier time-of-day boundary, slot 6 always holds the later one.**
This is recomputed fresh on every tick:

- Whichever of (what's active right now, what's coming up next) has the
  earlier time-of-day goes on slot 1.
- Whichever has the later time-of-day — including the boundary that
  wraps past midnight — goes on slot 6.
- Which one is actually "in force" flips between slot 1 and slot 6 as the
  day progresses, but their relative time ordering never does, so the
  chronological-ordering rule above is never violated.

This lets you define up to **10 virtual charge/discharge windows** in HA
— more granular than the inverter's native 6 slots — without fighting
the single-breakpoint-per-slot hardware limitation.

A live price decision from the Tariff Manager (`is_charging_active` /
`is_discharging_active`) always takes priority over the virtual schedule
and is applied **instantly** by patching whichever of slot 1 / slot 6 is
currently active — it doesn't need a breakpoint of its own, so there's no
delay waiting for a slot boundary.

Priority order, highest first:

1. **Tariff Manager price override** (if enabled and currently active)
2. **Virtual slot** with the highest `priority` whose time window covers
   now (ties broken by shorter duration, then lowest slot ID) — a higher
   `priority` number always wins, e.g. `priority: 2` beats `priority: 1`
3. **Idle** — nothing scheduled; normal charge/discharge currents are
   restored if configured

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
| `serial` | yes | Target inverter serial |
| `slot_id` | yes | 1-10 |
| `start` | yes | `HH:MM`, 24h |
| `end` | yes | `HH:MM`. May be before `start` to wrap past midnight |
| `mode` | yes | `charge` / `discharge` / `idle` |
| `weekdays` | no | `mon`…`sun`, defaults to every day |
| `current` | no | Amps — written to `chargeCurrent` (mode `charge`) or `dischargeCurrent` (mode `discharge`) while this slot is active and no price override is running |
| `target_soc` | no | %  — stop-charging SOC (mode `charge`) or stop-discharging/minimum SOC (mode `discharge`); written to the owned physical slot's capacity field |
| `sell_power` | no | Watts — max export power while discharging, default 0 |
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
- Turning **ON** disables physical slots 2-5 and immediately computes
  slots 1 & 6 from the current virtual schedule
- Turning **OFF** disables both owned physical slots (`time1on` /
  `time6on`); virtual slot definitions themselves are kept

### Virtual Slot Scheduler `sensor` (diagnostic)

- **State:** `disabled` / `none` (idle) / `price_override` /
  `virtual_slot:<id>`
- **Attributes:**
  - `current_physical_slot` — which physical slot (1 or 6) is presently
    active
  - `next_boundary` — ISO timestamp of the next transition
  - `virtual_slots` — full list of defined slots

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

*Since 1.9.1.* Sunsynk's System Mode Timer only accepts `:00`/`:30`
minute values for slot start/end times — confirmed both via the Sunsynk
portal itself (silently rejects e.g. `22:45`) and
[chattersley/sunsynk-home-assistant](https://github.com/chattersley/sunsynk-home-assistant)'s
own docs. A non-half-hour value isn't rejected by the settings-write API
either — it's just silently ignored by the inverter, which used to be a
confusing way to discover a slot was never actually going to work.
`sunsynk.set_virtual_slot`'s `start`/`end` fields and the manual "Time
Slot N Start" text entities now both require `:00`/`:30`, rejected
immediately with a clear error. ([#21](https://github.com/MarcinG81/SunSynk_HA_Integration/issues/21))

## Known limitations / open questions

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
  manually ticked "Sell" on via the inverter screen. 1.9.4 corrects the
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
