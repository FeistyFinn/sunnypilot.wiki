# MADS Finger Engagement

MADS (Modular Assistive Driving System) lets you toggle steering engagement by tapping the
infotainment screen with a number of fingers, or by tilting the right scroll wheel. This page covers the configurable
finger count, the desync fix that eliminated the "TAKE CONTROL IMMEDIATELY" storms, and the
[steering-wheel tilt buttons](#steering-wheel-tilt-buttons).

## What it is

Tap the Tesla infotainment touchscreen with **N simultaneous fingers** to toggle MADS lateral
engagement. The number of touch points is decoded from the infotainment multi-touch signal on CAN and
compared against a configured threshold. The setting is a four-way choice: **Off, 3 Finger, 4 Finger,
or 5 Finger** (default **Off**; **5 recommended** — a high count avoids accidental toggles from map-zoom
or climate gestures).
**Off** disables the gesture entirely.

Set it at **Settings → tesla → mads screen button** on the comma 4 (shown as 3+ / 4+ / 5+ fingers; Off sits behind a
slide-to-confirm), **Settings → Vehicle → (Tesla) → MADS Screen Button** on the comma 3X, or on the sunnylink
settings page (offroad-gated), a four-way button
picker that writes the `TeslaMadsScreenButton` param. The setting only appears on cars wired with the
deprecated Tesla harness, i.e. when `TeslaFlagsSP.HAS_VEHICLE_BUS` is set — the multi-touch signal only
exists on the VEHICLE bus.

**The param stores an enum ordinal, not a finger count.** `MadsScreenButtonType` is `0` = Off,
`1` = 3 Finger, `2` = 4 Finger, `3` = 5 Finger, so **the value `3` means a FIVE-finger press**, not a
three-finger one. A fresh install defaults to `0` (Off); an install that predates the setting is seeded
`1` (3 Finger) by upstream's params migration. Like the coop-steering toggle, the setting is read at car-init, so a change
re-keys on the **next offroad → onroad cycle**, not live. With this fork's gear-based ignition the device goes
offroad in **Park with the seatbelt unbuckled or a door open** (Park while belted stays onroad), so the cycle is:
Park, unbuckle (or open the door), then Drive.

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

1. **Threaded finger count.** `TeslaMadsScreenButton` is written into **both** `CP_SP.flags` (read by
   the openpilot carstate side) and `CP_SP.safetyParam` (threaded to the panda) as **three independent
   flags** — one per count — so the panda uses the configured count instead of a hardcoded 3:

   | Setting | `TeslaFlagsSP` (openpilot) | `TeslaSafetyFlagsSP` (panda `safetyParam`) |
   | --- | --- | --- |
   | Off (`0`, default) | none set | none set |
   | 3 Finger (`1`) | `MADS_SCREEN_BUTTON_3_FINGER` (4) | `MADS_SCREEN_BUTTON_3_FINGER` (2) |
   | 4 Finger (`2`) | `MADS_SCREEN_BUTTON_4_FINGER` (8) | `MADS_SCREEN_BUTTON_4_FINGER` (4) |
   | 5 Finger (`3`, recommended) | `MADS_SCREEN_BUTTON_5_FINGER` (16) | `MADS_SCREEN_BUTTON_5_FINGER` (8) |

   *No bit set* is not "fall back to 3" — it encodes **Off**, and the panda then holds the MADS button
   `UNAVAILABLE` so no screen tap can toggle lateral.

2. **`>= N` comparison on both sides.** Both the openpilot gesture decode and the panda touch-point
   grant use a *greater-than-or-equal* threshold instead of equality, so a tap that momentarily reports
   N+1 still counts as an N-finger toggle. Because both sides read the same noisy count with the same
   `>= N` rule, the desync window closes.

   The configured count is therefore a **floor, not an exact match**: 3 Finger also engages on 4- and
   5-finger gestures (map zoom, climate swipes), while 5 Finger leaves 3- and 4-finger taps inert. This
   is a deliberate divergence from upstream sunnypilot, which matches `== N`.

The net effect: 4- and 5-finger toggles engage cleanly (typically ~30–80 ms grant latency) and below-N
taps are inert, with no mismatch storms.

## Steering-wheel tilt buttons

The right scroll wheel on the steering wheel also tilts left and right. Each tilt direction can work as a button,
chosen on the sunnylink settings page (Vehicle → Tesla Settings → **Right Scroll Wheel Tilt Left** / **Right Scroll
Wheel Tilt Right**; params `TeslaRightScrollTiltLeft` / `TeslaRightScrollTiltRight`):

| Setting | What the tilt does |
| --- | --- |
| Off (`0`) | Nothing in openpilot. With the screen button Off too, see the note below. |
| Driving Personality (`1`, the default for tilt left) | Cycles the driving personality, like a distance button. Needs openpilot longitudinal control. |
| MADS (`2`, the default for tilt right) | Toggles MADS, like the multi-finger screen gesture. Only while MADS is on. |

- Like the screen button, the tilts are read from the VEHICLE bus, so they need the deprecated Tesla harness, and they
  are read at car-init: a change takes effect on the next offroad → onroad cycle.
- The car still does its own action for the tilt.
- A tilt set to MADS is a second MADS button **on both sides**, with the same lockstep as the finger count: openpilot
  and the panda each treat the MADS button as pressed while the screen gesture or a MADS tilt is held, so they agree on
  every toggle. Both directions on MADS act as one button: moving straight from one direction to the other is not a
  second press.
- With a tilt set to MADS the panda also watches the steering-wheel switch signal. If it stops for more than a second,
  openpilot disengages completely, steering and speed control both.
- With a tilt set to MADS, MADS stays toggleable when the screen button is Off, on a car whose vehicle bus carries
  the steering-wheel switches (the same condition as the tilt itself). The settings pages and sunnylink judge this
  the same way, from what the last drive's start detected.
- **Moving the last MADS button off MADS.** With the screen button Off, setting the last tilt that is on MADS to Off or
  Driving Personality leaves MADS with no button. The next drive then forces Steering Mode on Brake to Disengage and
  Unified Engagement Mode on, and setting the tilt back to MADS does not restore your previous MADS settings (the same
  as turning the screen button Off with no tilt on MADS).
- With MADS turned off, a tilt set to MADS does nothing, and the panda does not watch the steering-wheel switch signal
  for it.

**Why it replaced the old scroll-wheel shortcut.** Earlier builds treated *accelerator + scroll wheel* as a
gap-adjust button. The signal that shortcut read reports any scroll-wheel activity, rolling included, so rolling the
set speed with the accelerator still pressed stepped the driving personality (from aggressive, one step lands on
relaxed). The shortcut is gone: the tilt buttons read the switch positions themselves.

## Grant / storm / timeout semantics

The offline tooling (`openpilot/tools/sunnypilot/vtb/`) shares one MADS state machine (`mads_events.py`) between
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
