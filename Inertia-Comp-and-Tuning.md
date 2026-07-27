# Inertia-Comp & Tuning

Shadow-mode steering-inertia compensation, and how to tune both the inertia constant `J` and the
cooperative-steering knobs.

## What inertia compensation is

When the driver applies torque to the wheel, some of that torque goes into **accelerating the steering
wheel + column's own rotational inertia**, not into "intent to turn." Treating all measured
torsion-bar torque as intent forces the cooperative-steering gains conservative. An inertia model lets
the algorithm subtract the inertial component and act on the remainder:

```
tau_intent = tau_measured − J · alpha_wheel
```

where `J` is the column rotational inertia (kg·m²) and `alpha_wheel` is the steering-column angular
acceleration. The code computes `tau_inertia = J · alpha_filt` from a first-order-filtered acceleration
(`STEER_ALPHA_FILTER_RC = 0.04 s`), clamps it to the torque ceiling, and gates it to zero when the
driver isn't actually engaging the wheel (`|τ| ≤ deadzone`) — so openpilot-driven wheel rotation with no
driver torque can't manufacture a phantom intent.

## Shadow-only — it never steers (yet)

**The inertia feed-forward is shadow-only.** It is *always* computed and logged while coop steering is
active — `tau_inertia` and the reconstructed `tau_intent` are recorded every frame — but it is **never
applied to the steering command.** The live override always runs off the raw measured driver torque, so
baseline cooperative steering is unchanged. The live-apply path and its flag bit were **removed pending
a workable, fleet-validated J**; the shadow telemetry exists to gather the data that fit needs.

When a validated live feed-forward returns for in-car alpha testing, it will use a **fresh flag bit**
and carry **"alpha" in the param/flag name** to mark it as alpha — the old inertia-comp bit is retired
and will not be reused.

## The J constant

- **Default `J = 0.08 kg·m²`** (`STEER_INERTIA_J`). Tesla Model 3/Y column inertia isn't published;
  literature pegs comparable column assemblies in the **0.05–0.15 kg·m²** band. The default starts at
  the conservative low end so a first version under-compensates rather than over-compensates.
- **Field-tunable** via the `TeslaCoopSteeringInertiaJ` param (default `0.0` → uses the module default),
  **hard-clamped at 0.15 kg·m²** so a bad value can never blow up the term. Because the feed-forward is
  shadow-only, this param **scales the logged term only** — it does not change how the car steers.

## Why J is fit offline, not live

Normal driving rarely excites the wheel hard enough to identify `J`: hands-off wheel acceleration is
small, and the inertial torque it produces is near the noise floor. A good fit needs **α-density** —
twisty roads, lane changes, brisk hands-off maneuvers — not gentle cruising or parking-lot miles. So `J`
is fit **offline from logged drives**, not estimated live.

## Fitting J

The offline system-ID tool regresses measured steering torque on the column kinematics over hands-off,
openpilot-driven segments:

```
tau ≈ J·alpha + c·omega + k·theta + f      (alpha = angular accel, omega = rate, theta = angle)
```

`J` is the `alpha` coefficient; `c`, `k`, `f` (damping / stiffness / friction) are sanity metrics. The
fit mirrors the live discretization (`DT_LAT_CTRL` cadence and the same first-order acceleration filter)
so the identified `J` transfers 1:1 to the live term. Run it against a downloaded route:

```bash
python openpilot/tools/sunnypilot/vtb/fit_steer_inertia.py --routes <dongleId>/<route>
```

If a drive lacks enough high-α excitation, the fit falls back to the default and the diagnostics say so.
Companion tools under `openpilot/tools/sunnypilot/vtb/` analyze the shadow telemetry (`analyze_shadow.py`) and the
fit quality against the literature band.

## Tuning the cooperative-steering knobs

All knobs are at the top of `coop_steering.py`. VTB cannot escape the panda safety envelope
(`apply_steer_angle_limits_vm`), so a more aggressive setting only buys what the envelope allows — see
[Safety Model](Safety-Model).

| Constant | Current | Unit | Increase → effect | Watch |
| --- | --- | --- | --- | --- |
| `STEER_OVERRIDE_MIN_TORQUE` | 0.5 | Nm | Bigger deadzone, fewer false triggers | Above typical bias+noise, light pressure won't engage |
| `STEER_OVERRIDE_MAX_TORQUE` | 2.5 | Nm | Wider usable range before saturating | Past ~2.5 Nm the EPS hands-on path fires before you use the range |
| `STEER_OVERRIDE_MAX_LAT_ACCEL` | 2.0 | m/s² | More angle per Nm at every speed | At speed the angle runs into panda's lateral-accel / jerk bounds |
| `STEER_OVERRIDE_TARGET_ANGLE_MAX` | 360 | deg | (At the EPS fault threshold — don't raise) | EPAS faults above 360°; lowering is fine |
| `STEER_OVERRIDE_DELTA_GAIN_LIMIT` | 125 | °/s/Nm | Faster ramp building the override | Capped by `MAX_ANGLE_RATE / DT / RANGE`; no effect raising it alone |
| `STEER_OVERRIDE_DELTA_GAIN_LIMIT_CENTERING` | 125 | °/s/Nm | Faster return-to-center | *Derived* from the same cap; change the formula to move it |
| `STEER_RESUME_RATE_LIMIT_RAMP_RATE` | 300 | °/s² | Snappier engagement after disengage | Too high feels like a jerk on re-engage |
| `MAX_ANGLE_RATE` (coop) | 5 | °/20 ms | Larger per-frame delta, sharper feel | Must stay ≤ what panda enforces |

**Discipline:** change one knob at a time and watch for (1) the override actually moving on a deliberate
nudge, (2) a clean return to the planner's path on release with no residual offset, (3) no disengage
from routine tuning torque (stay well below 5 Nm and under ~0.25 s above ~0.5 Nm), and (4) no "fight"
oscillation. **Re-run the safety + algorithm tests before driving any changed build:**

```bash
cd opendbc_repo && pytest opendbc/safety/tests/test_tesla.py \
                          opendbc/sunnypilot/car/tesla/tests/test_coop_steering.py
```

## See also

- [Parameters & Constants](Parameters-and-Constants) — the param and constant reference.
- [Cooperative Steering Deep-Dive](Cooperative-Steering-Deep-Dive) — where the inertia FF sits in the frame loop.
