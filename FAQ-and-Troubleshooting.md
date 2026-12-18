# FAQ & Troubleshooting

Symptom → cause → fix. For the full behavior reference, see
[Overview & Enable](Overview-and-Enable) and [Safety Model](Safety-Model).

## "I enabled Cooperative Steering but nothing happens"

The enable flag is read **once at car-init**, and the toggle is offroad-gated. The most common causes:

- **The flag hasn't latched.** Toggle it offroad, then do a full **ignition / drive cycle** (Park → off
  → Drive) so car-init re-reads it. It does not take effect live mid-drive.
- **Confirm it actually set.** If you have telemetry, check that `carParamsSP.flags & 2` is set. If not,
  VTB is not active and your torque behaves as plain steer-override/disengage, not a bounded nudge.
- **Wrong car / brand.** The feature is Tesla-only and brand-guarded (`CP.brand == 'tesla'`); setting
  the param on a non-Tesla does nothing.
- **Wrong AGNOS version.** This build needs the AGNOS version pinned in `launch_env.sh` — currently
  **AGNOS 20.8-sunnypilot.1**, sunnypilot's own build. A device on any other version (older, or comma's stock
  20.8) shows an update prompt at boot and does not start openpilot until the OS is updated.

## "After updating, the training guide came back and openpilot won't start"

**Expected once.** This build carries upstream's new training guide (training version `2`), so a device
that completed the older guide shows it again after the update. openpilot does not go onroad until the
guide is finished: tap through it on the device screen. It cannot be completed remotely.

## "It disengaged when I nudged firmly"

**Expected.** A sustained firm nudge usually trips the EPS hands-on path (`hands_on_level ≥ 3`) around
~2.5 Nm — well below the 5.0 Nm hard-yank threshold — and a *fast* flick can trip the EAC angle-rate
fault at any torque. Both are latched disengages, not a smooth decay. Re-engage and use a lighter,
slower input. See [Safety Model](Safety-Model).

## "Full-screen TAKE CONTROL IMMEDIATELY alert + siren"

That's `controlsMismatchLateral` — openpilot thought lateral was engaged but the panda didn't grant /
revoked it. With the finger-count fix in place this should not happen; if it does:

- **Set the MADS screen button** (`TeslaMadsScreenButton`, default `0` = Off; write `3` for the
  **5-finger** setting, since the param stores an enum ordinal, not a finger count) and do an **offroad → onroad
  cycle** so both openpilot and the panda re-key to the same count.
- Confirm you're on a build that includes the finger-count fix (both sides use `>= N`, the count is
  threaded via `safetyParam`). See [MADS Finger Engagement](MADS-Finger-Engagement).
- Treat any storm as an abort: take the wheel and stop; don't keep driving through it.

## "My driving personality changes by itself"

**Fixed in this build.** Older builds treated *accelerator + scroll wheel* as a gap-adjust button, and the signal they
read reports any scroll-wheel activity, rolling included: rolling the set speed with the accelerator still pressed
stepped the personality (from aggressive, one step lands on relaxed). Now only a right scroll-wheel tilt set to
Driving Personality steps it, besides the settings toggle and sunnylink. See
[MADS Finger Engagement](MADS-Finger-Engagement#steering-wheel-tilt-buttons).

## "There's no chime when it engages"

**Normal.** VTB has no engage/override chime or on-screen alert of its own. The only sound you may hear
is the generic disengage tone if lateral fully drops (brake, both-pedals gesture, or a hard
steer-disengage). Silence is not "not engaged."

## "The wheel feels too strong at low speed"

**Expected — low speed is maximum authority.** Speed is floored at 1 m/s in the torque-to-angle mapping,
so the same effort produces the largest wheel motion of any speed; authority then falls ≈ 1/v² as you
speed up. Start with the smallest perceptible nudge and build gradually. See
[Overview & Enable](Overview-and-Enable).

## "How do I see the actual blended steering angle?"

The post-blend commanded angle that lands on CAN is **not on the cereal bus** (`CoopSteeringDataSP` is
an internal namedtuple, never serialized). To see the true delivered angle, decode the Tesla CAN
steering-control message (`DAS_steeringControl`, 0x488) with cabana / the DBC. Useful cereal signals you
*can* watch (replay offline, never with a polling logger on a moving car):

| Signal | What it tells you |
| --- | --- |
| `carState.steeringTorque` | Driver torque — the VTB input. |
| `carState.steeringAngleDeg` | Measured wheel angle. |
| `carState.vEgo` | Speed — drives the 1/v² stiffening. |
| `carControl.actuators.steeringAngleDeg` | Angle controlsd requested (pre-blend). |
| `carControl.latActive` | Lateral-active gate (the field that gates VTB). |
| `carParamsSP.flags` | `& 2` = cooperative-steering enabled. |
| `pandaStates[0].controlsAllowed` / `controlsAllowedLateral` | Panda's grant (10 Hz — it lags the 100 Hz traces ~100 ms+). |

## "How do I tune the inertia constant J?"

Fit it offline from a drive with enough hands-off wheel acceleration (twisty roads / lane changes), then
set `TeslaCoopSteeringInertiaJ`. Note the inertia term is **shadow-only** — it's logged, not applied —
so changing J changes the logged telemetry, not how the car steers. See
[Inertia-Comp & Tuning](Inertia-Comp-and-Tuning).

## "Does pressing the gas disengage?"

No — `longitudinal_allowed_on_gas` is set, so a tap on the accelerator keeps ACC alive (the integrator
freezes and resumes on lift-off). **Brake still disengages.** See [Safety Model](Safety-Model).

## "Jetlink unavailable: …" offroad alert

The big-model link is set but cannot run, and the alert says why: jetlink's Wi-Fi link (disabled in this build), a
device other than a comma 4, a custom (tinygrad) driving model, or a reason of jetlink's own. The small model keeps
driving. See [Big Model via Jetlink](Big-Model-via-Jetlink#troubleshooting).

## "The jetlink link switched from iOS device to USB"

**Expected.** The comma's Wi-Fi network uses jetlink's iOS link subnet, which the iOS device link puts on the USB
cable, so the two would clash. While parked, the comma switched the link to USB. Connect the comma to a different
Wi-Fi network before choosing the iOS device link again. See
[iOS device link and Wi-Fi](Big-Model-via-Jetlink#ios-device-link-and-wi-fi).

## "Big Model Link Lost" disengaged me

**Expected with jetlink on.** The host running the big model lagged or went away (an app sent to the background, a
locked iOS device, a hot host, the cable) while openpilot or MADS was steering, so this fork disengaged. Until the
disengage completes (3 s) the restarted small model steers, and on a curve it can run wide: take over at the alert.
Re-engage after a few seconds. See [Big Model via Jetlink](Big-Model-via-Jetlink#safety-behavior).

## "My comma 3X didn't turn on when I started driving" (known issue, comma 3X only)

On a **comma 3X**, if the device shut itself down while the car stayed awake (Sentry or Camp mode, charging,
preconditioning, or after Power Off in the device settings), it may not boot when you shift into Drive: this fork's
wake-on-CAN logic keeps the panda's boot trigger asserted while the car is awake, so the Drive shift does not register
as a new wake event. It recovers once the car goes fully to sleep and wakes again, or after you reconnect the device.
The **comma 4** is not affected (its panda resets into a boot kick on any CAN activity after a shutdown).
