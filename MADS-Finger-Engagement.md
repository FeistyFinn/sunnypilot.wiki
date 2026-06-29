# MADS Finger Engagement

MADS (Modular Assistive Driving System) lets you toggle steering engagement by tapping the
infotainment screen with a number of fingers. This page covers the configurable finger count and the
desync fix that eliminated the "TAKE CONTROL IMMEDIATELY" storms.

## What it is

Tap the Tesla infotainment touchscreen with **N simultaneous fingers** to toggle MADS lateral
engagement. The number of touch points is decoded from the infotainment multi-touch signal on CAN and
compared against a configured threshold. The count is configurable: **3, 4, or 5 fingers** (default
5 — a high count avoids accidental toggles from map-zoom or climate gestures).

Set it at **Settings → Vehicle → (Tesla) → MADS Toggle Touch Points** (offroad-gated), which writes the
`TeslaInfotainmentMadsToggleFingers` param. Like the coop-steering toggle, the count is read at car-init,
so a change re-keys on the **next offroad → onroad cycle** (a Park→Drive / ignition cycle), not live.

## The bug: a finger-count desync

The infotainment touch-point signal is **noisy** — a deliberate "N-finger" tap can register as N±1 for
a frame or two as fingers land and lift. The original implementation compared the count for **equality**
against a value that was **hardcoded to 3 on the panda** while openpilot read its own count. Two
problems compounded:

1. **Equality (`== N`) on a noisy signal** misses the intended tap whenever the reported count
   momentarily skips the exact value.
2. **The panda's hardcoded 3 vs openpilot's count** meant the two layers could disagree about whether
   lateral should be engaged.

When openpilot believed lateral was engaged but the panda had not granted (or had revoked) lateral
control, the safety layer raised `controlsMismatchLateral` — the full-screen **"TAKE CONTROL
IMMEDIATELY"** alert + siren. On a noisy multi-touch signal these fired as repeated *storms*.

```
            BEFORE (desync)                              AFTER (fix)
   openpilot          panda                     openpilot           panda
   count == N?        count == 3 (hardcoded)    count >= N          count >= N (threaded N)
       │                  │                          │                   │
   noisy 3/4/5 ─────► disagree ─► MISMATCH       noisy 3/4/5 ─────► agree ─► clean grant
                          │                                              │
              controlsMismatchLateral storm                    lateral engages (~30–80 ms)
```

## The fix

Two changes make both layers read the *same* noisy count with the *same* rule:

1. **Threaded finger count.** `TeslaInfotainmentMadsToggleFingers` is written into **both**
   `CP_SP.flags` (read by the openpilot carstate side) and `CP_SP.safetyParam` (threaded to the panda)
   using a two-bit encoding, so the panda uses the configured count instead of a hardcoded 3:

   | Fingers | `TeslaFlagsSP` (openpilot) | `TeslaSafetyFlagsSP` (panda `safetyParam`) |
   | --- | --- | --- |
   | 3 (legacy) | both bits clear | both bits clear |
   | 4 | `MADS_TOGGLE_FINGERS_4` (8) | `MADS_TOGGLE_FINGERS_4` (2) |
   | 5 | `MADS_TOGGLE_FINGERS_5` (16) | `MADS_TOGGLE_FINGERS_5` (4) |

2. **`>= N` comparison on both sides.** Both the openpilot gesture decode and the panda touch-point
   grant use a *greater-than-or-equal* threshold instead of equality, so a tap that momentarily reports
   N+1 still counts as an N-finger toggle. Because both sides read the same noisy count with the same
   `>= N` rule, the desync window closes.

The net effect: 4- and 5-finger toggles engage cleanly (typically ~30–80 ms grant latency) and below-N
taps are inert, with no mismatch storms.

## Grant / storm / timeout semantics

The offline tooling (`tools/sunnypilot/vtb/`) shares one MADS state machine (`mads_events.py`) between
the live watcher and the offline transcriber, so the event vocabulary is consistent:

- **`mads_grant`** — `controlsAllowedLateral` rose after an engage request. The latency from request to
  grant is recorded; **healthy is < 0.1 s** (`GRANT_OK_S`).
- **`mads_grant_timeout`** — a request that never got `controlsAllowedLateral` within **0.5 s**
  (`GRANT_TIMEOUT_S`); a storm precursor.
- **`mads_storm`** — the rising edge of a `controlsMismatchLateral` event (openpilot active but the
  panda revoked / never granted lateral). A correctly-keyed build should produce **zero** storms.

After a drive you can replay a route offline to count grants, slow grants, timeouts, and storms — never
run a polling logger on a moving car (it steals CPU and can cause disengages); analyze offline instead.

## See also

- [Safety Model](Safety-Model) — what `controlsMismatchLateral` means and the disengage paths.
- [FAQ & Troubleshooting](FAQ-and-Troubleshooting) — what to do if you see "TAKE CONTROL IMMEDIATELY".
- [Parameters & Constants](Parameters-and-Constants) — the flag-bit and safetyParam encodings.
