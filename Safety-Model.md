# Safety Model

The authoritative boundary for VTB. Everything the algorithm does is bounded here, in the panda safety
model (`opendbc/safety/modes/tesla.h`), independent of `coop_steering.py`.

> ⚠️ **VTB is steering actuation and this is alpha research software. You are the last line of
> defense.** Disengage on what you *feel* in the wheel — a snap, an oscillation, a non-disengage — and
> stop. Validate every build in an empty lot before any real driving.

## The principle

The panda runs on the CAN interface board, separate from the openpilot software. It independently
re-checks every steering and longitudinal command against fixed limits and can revoke control. No matter
what `coop_steering.py` computes, a command that would exceed these bounds is clamped or rejected, and
driver override is caught by three independent paths.

## Three independent disengage paths

Lateral disengages on the **OR of three independent triggers**. They do **not** all fire at the same
torque — a firm steady nudge usually trips the hands-on path first, around 2.5 Nm, well below the 5.0 Nm
hard-yank number.

| Trigger | Threshold | When it fires first |
| --- | --- | --- |
| **Hands-on level** | `hands_on_level ≥ 3` | The EPS firmware's hands-on detector (a longer ~0.25 s window above ~0.5 Nm). Fires for a sustained, gentle override — **typically the first path on a deliberate takeover, around ~2.5 Nm. Expected, not a fault.** |
| **EAC angle-rate fault** | `eac_status == 0 && eac_error_code == 9` | The EPS's own "angle command exceeded my rate limit" fault. Fires on a **fast flick**, independent of torque magnitude. Other EAC codes do not trip this. |
| **Torsion-bar torque** | `|torsion_bar_torque| > 5.0 Nm` | The slow, deliberate **hard yank**. Strictly greater-than: ±5.00 Nm does *not* disengage, ±5.01 Nm does. A fast/high yank may disengage earlier via the other two paths. |

- **Disengage is latched.** Removing the override does not re-engage — you must re-enable controls. A
  clean message after a disengage does not silently restore control.
- **Brake is your independent abort.** On Tesla, a single brake press disengages lateral on a path
  **independent of the steering/torque chain** — use it if a hard-yank does not disengage.

## Command (TX) bounds

- **Angle ceiling: 360°.** The EPAS faults above this; the limiter clamps to it.
- **Speed-dependent rate limit.** The commanded angle's rate is bounded by ISO-11270-style
  lateral-accel and jerk limits computed from the vehicle model, so the allowed per-frame angle delta
  **tightens as speed climbs** (the same 5°/frame allowed at standstill would be a violent jerk at
  highway speed). VTB's own rate limiter is set to bump the same `MAX_ANGLE_RATE = 5°/frame`, so the
  algorithm cannot construct a command that would TX-violate.

## Cooperative longitudinal (gas override)

`longitudinal_allowed_on_gas = true` is set unconditionally at safety init. Pressing the accelerator
does **not** disengage longitudinal and does not chime; the long PID integrator freezes during the
press and resumes smoothly on lift-off. Longitudinal accel bounds are still enforced (**max +2.0,
min −3.48, inactive 0.0 m/s²**) with reverse-prevention (both-negative accel pairs blocked). Steering
blends, gas blends — **brake still disengages.**

## What changed vs upstream, and why it's defensible

- **Removed the `DI_systemStatus` (0x118) RX-check** that read a multi-bit accelerator-pedal magnitude,
  **replacing it with a single `DI_accelPedalPressed` bit** on the already-RX-checked `DI_speed`
  (0x257). `DI_speed` is mandatory for the lateral safety math, counter- and quality-flag-checked at
  50 Hz, and a binary pressed/not-pressed flag is less ambiguous than a magnitude+threshold. The
  gas-override gate is a one-time init flag, so a boolean is sufficient. Net: one fewer independent
  RX-checked message and one fewer signal to validate, same behavioral envelope. (`DI_systemStatus`
  remains in the DBC and is still parsed for gear/shifter.)
- **Added the 5.0 Nm torsion-bar disengage path** and a MISRA C:2012 fix to its decode. It only *adds* a
  disengage trigger to the OR-chain, so the set of states in which lateral stays engaged is a **strict
  subset** of upstream's — strictly safer, and trivially defensible.
- **Narrowed the valid steering-control-type allow-list** to NONE + ANGLE_CONTROL only. Base coop TXes
  only angle control (`DAS_steeringControl`), so dropping LKAS-style TX from the allow-list removes an
  unused, unbounded TX path — strictly fewer allowed TX types, and *required by* coop's pure-angle design.
- **`autopark → summon` rename** + broadened stock-steering detection (`!= NONE`), so
  Autopilot-enabled / autopark states don't spuriously disengage. Loosens no bound. (Contributed by Amy
  Jeanes; lands as its own PR.)

## Big model via jetlink: link loss

With the experimental [jetlink](Big-Model-via-Jetlink) link on (comma 4 only, off by default), the driving model can
run on a host plugged into the comma's USB-C port. That changes what computes the plan, not the bounds above: every
command still passes the same panda checks. What the fork adds is a software disengage path for the link itself:

- **Link loss while in control.** If the link drops or lags while openpilot **or MADS steering** is in control,
  selfdrived raises **Big Model Link Lost**: a 3 s soft disable of openpilot and of MADS. A paused MADS ends at once,
  with a refusal alert and its sound. Engaging is refused until about 5 s after the loss, counted from the hand-back
  and not from the end of the soft disable, while the restarted small model refills its history.
- **The restarted small model steers during the soft disable.** For those 3 s, the commands come from the small model
  restarted from an empty history. On a curve it starts out commanding far less turn than the curve needs, so the car
  can straighten and run wide for a second or two; the bounds above still hold, but this is not the gentle hand-over
  of an ordinary soft disable. Take over at the alert.
- **Take-over only while disengaged.** The big model takes over only while nothing is in control as the driving model
  last saw it. An engagement within the same fraction of a second can still catch the switch; it is not disengaged
  for it, and the big model steers from its first frames.
- **No remote switch.** The comma refuses the Jetlink settings over sunnylink, and none of them is backed up, so
  neither a remote write nor a settings restore can change the link mid-drive.

## Test coverage

Guaranteed by `opendbc/safety/tests/test_tesla.py`:

- **`test_steering_wheel_disengage`** — asserts the hands-on (`≥ 3`) and EAC (`eac_status==0 &&
  eac_error_code==9`, and *only* that code) paths fire for the documented combinations, and that
  recovery is latched.
- **`test_steering_wheel_torque_disengage`** — probes the boundary: `±5.00 → does not disengage`,
  `±5.01 → disengages`, confirming strict `>` and no auto-recovery.
- **`test_no_disengage_on_gas`** — controls and longitudinal stay allowed after a gas press above
  threshold.
- **`test_prevent_reverse`** — the accel bounds (2.0 / −3.48 / 0.0) and reverse-prevention.
- **`test_autopark_summon_while_enabled` / `test_autopark_summon_behavior`** — the summon-active TX block
  and the autopark / Autopilot-enabled states (the `autopark → summon` change above).

Run the safety suite (and the algorithm suite) from inside the submodule before driving a changed build:

```bash
cd opendbc_repo && pytest opendbc/safety/tests/test_tesla.py \
                          opendbc/sunnypilot/car/tesla/tests/test_coop_steering.py
```

> A disengage near ~2.5 Nm (hands-on) or on a fast flick (EAC) is **expected** — that is the steering
> working as designed. Abort on *unexpected* behavior: a snap, an oscillation, a non-disengage on a
> hard yank, or authority that feels too large for the speed.
