# Overview & Enable

What Cooperative Steering (VTB) does, what you need, how to turn it on, and what it feels like.

## What it does, in one paragraph

On an angle-control Tesla, openpilot tells the EPS *where to put the wheel* — there's no torque knob to
push against. Virtual Torque Blending reads your torque on the steering column, runs it through a small
deadzone, converts it into a **steering-angle offset**, and **adds it on top of openpilot's commanded
angle** while lateral control stays active. A light touch does nothing; a firmer push nudges the wheel;
and the mapping stiffens with speed, so the same effort buys less angle the faster you go. The override
is rate-, jerk-, and accel-limited to stay inside the Tesla panda safety envelope, and it returns
smoothly to openpilot's path when you relax — as long as you didn't push hard enough to disengage.

## Requirements

- A **comma 4** (the primary development device) or a comma 3X, on **AGNOS 20.8-sunnypilot.1** (sunnypilot's own AGNOS build — the version this build pins in `launch_env.sh`; a device
  on any other version, older or comma's stock 20.8, prompts to update before it will start: the launcher accepts only
  the exact pinned version). The code itself needs AGNOS 20 or newer, not just asks for it: AGNOS 20 took over parts of
  the system the older build managed itself.
- An **angle-control Tesla** (Model 3 / Model Y). Every supported Tesla uses angle steering control, so
  the angle-control requirement is satisfied for all of them. The feature is brand-guarded
  (`CP.brand == 'tesla'`) and does nothing on other cars.

## Installing the fork

This is a sunnypilot fork installed by URL / branch (`vtb-port`), not from sunnypilot's
recommended-branch list. Follow the base [sunnypilot install
guide](https://community.sunnypilot.ai/t/read-before-installing-sunnypilot/254) for getting a fork onto
the device, pointing it at this fork's repository and the `vtb-port` branch.

## Enabling it

### UI toggle

- **comma 4:** **Settings → tesla → cooperative steering** (the tesla button appears once a Tesla has been
  recognized).
- **comma 3X:** **Settings → Vehicle → (Tesla brand page) → Cooperative Steering.**
- **Remotely, either device:** the **sunnylink** settings page, **Vehicle → Tesla Settings**. The page only
  greys the setting out while driving; the device itself applies a change at the next drive either way.

The on-screen description reads:

> Converts light steering input into steering-wheel rotation.
> The faster you go, the stiffer the steering gets.

**The toggle is offroad-gated** — it is editable only when the device is offroad (enable "Always
Offroad" in the Device panel, or turn the vehicle off). It is grayed out while onroad.

### Why offroad-gating, and when it takes effect

The enable flag is read **once at car-init** (`setup_interfaces → _initialize_coop_steering`), which
sets `CP_SP.flags |= COOP_STEERING` (bit value **2**). It therefore takes effect on the **next ignition
/ drive cycle**, not live mid-drive. Because you toggle it offroad, the act of getting the car onroad to
test *is* the cycle that latches the flag — but don't assume it latched. If you have telemetry, confirm
`carParamsSP.flags & 2` is set before relying on the feature; if it isn't set, VTB is not active and
your torque behaves as plain steer-override/disengage, not a bounded nudge.

### Param fallback

The toggle writes the `TeslaCoopSteering` param (BOOL, default `0`). You can also set it directly:

```bash
python /data/openpilot/openpilot/common/params.py TeslaCoopSteering 1   # enable
python /data/openpilot/openpilot/common/params.py TeslaCoopSteering     # read back
```

See [Parameters & Constants](Parameters-and-Constants) for the full param list, including the MADS
finger count and the inertia-J tuning param.

## What it feels like

- **Light torque (< 0.5 Nm):** nothing — that's the deadzone. It's applied continuously
  (`signal − clip(signal, −dz, dz)`), so there's no jump as you cross the threshold.
- **Firm torque, LOW speed:** a large, easily-felt nudge. Speed is floored at 1 m/s in the mapping, so
  **low speed is maximum authority** — the same effort produces the biggest wheel motion of any speed.
  Start tiny.
- **Firm torque, HIGH speed:** a much smaller angle for the same torque. Authority falls ≈ 1/v², so it
  feels stiff and subtle. This is the intended "stiffer the faster you go."
- **On release, while still engaged:** the override doesn't snap to zero — it ramps down smoothly toward
  the planner's path. (Above 0.1 m/s a holding-torque estimate drives a smooth, hands-light return.)
- **If you push hard enough to disengage:** you get a *latched disengage*, not a smooth decay — the
  override is zeroed in one frame. This is expected if a firm/fast nudge crossed a disengage threshold
  (see [Safety Model](Safety-Model)); re-engage to continue.

> VTB emits **no chime or on-screen alert of its own**. Silence is normal — don't read "no beep" as
> "not engaged." The only sound you may hear is the generic disengage tone if lateral fully drops.

## Next

- How the angle is computed: [Cooperative Steering Deep-Dive](Cooperative-Steering-Deep-Dive).
- What bounds it and how it disengages: [Safety Model](Safety-Model).
- Tap-to-engage finger count: [MADS Finger Engagement](MADS-Finger-Engagement).
