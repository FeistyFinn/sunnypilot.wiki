# Cooperative Steering Deep-Dive

The full physics derivation and the frame-by-frame algorithm. For a shorter version, see the in-repo
[`docs/COOPERATIVE_STEERING.md`](https://github.com/FeistyFinn/sunnypilot/blob/vtb-port/docs/COOPERATIVE_STEERING.md).
Everything here lives in `opendbc/sunnypilot/car/tesla/coop_steering.py`.

## 1. The angle-control problem

Upstream openpilot does cooperative steering on most cars by injecting a small EPS *torque* command on
top of the driver's torque. Driver and controller pull on the same rope, the EPS sums them, and small
corrections feel natural. **Angle-control Teslas don't expose that knob.** The only steering interface
is an angle request: openpilot tells the EPS where to put the wheel, the EPS gets it there, and the EPS
firmware — not openpilot — decides what to do if the driver pushes back.

The blunt alternative ("any driver torque above N Nm → kill lateral") is jarring at low speed, where
small nudges are useful (parking, slow turns, positioning around an obstacle), and it throws away the
cooperative feel openpilot drivers expect on torque-control cars.

VTB synthesizes that feel **inside the angle domain**. A steering-angle command and a steering-torque
command are interchangeable to first order, because at steady state a chosen wheel angle implies
whatever EPS torque is needed to hold it. So if the driver pushes with torque `τ`, we translate that
into "the driver wants `Δθ` more angle than openpilot is asking for" and send `θ_openpilot + Δθ`. The
EPS produces whatever torque it needs to land at the blended angle, and the driver feels resistance
proportional to how far the nudge is from openpilot's plan.

The translation isn't a free constant: the right `Δθ` per Nm depends on speed (a small angle is a huge
lane shift at 30 m/s and a non-event at 1 m/s), and the rate of change has to stay inside the panda
safety limits.

## 2. The physics: torque → curvature → angle

```
driver torque τ  →  target lateral acceleration a_lat  →  curvature κ  →  steering-wheel angle θ
```

**Step 1 — torque → target lateral acceleration.** The full post-deadzone driver input (the 2.0 Nm
range from the 0.5 Nm deadzone to the 2.5 Nm soft ceiling) maps to `a_lat = 2.0 m/s²`
(`STEER_OVERRIDE_MAX_LAT_ACCEL`). Two reasons: it matches Tesla's "comfort" steering feel, and ~2.5 Nm
is about where the EPS escalates `hands_on_level` to 3 and tears off lateral anyway. So the algorithm
allocates the *whole usable torque budget* across the *whole comfortable lateral-accel budget*.

**Step 2 — lateral acceleration → curvature.** From the bicycle model, `a_lat = κ · v²`, so:

```python
curvature = lat_accel / (max(1, vEgo) ** 2)  # 1/m
```

The `max(1, vEgo)` floors speed at 1 m/s. Without it, `κ = 2/v²` blows up as `v → 0` — at 0.1 m/s it
would demand a 0.5 cm turning radius from a tiny nudge. With the floor, the low-speed gain plateaus.

**Step 3 — curvature → steering-wheel angle.** The vehicle model inverts curvature to a wheel angle,
accounting for the steering ratio (12:1 on Model 3/Y), the wheelbase (2.89 m), and the understeer slip
factor (a real car needs slightly more wheel angle than the kinematic bicycle predicts as speed rises):

```python
return math.degrees(VM.get_steer_from_curvature(curvature, vEgo, 0))  # deg, roll = 0
```

**Step 4 — where 1/v² comes from.** The angle for full driver torque is roughly:

```
θ_full(v) ≈ steer_ratio · (L · a_lat / v²  +  slip · a_lat) · 180/π
```

The kinematic term shrinks as `1/v²`; the slip term is speed-independent. At low speed the kinematic
term dominates (huge gain); at high speed it collapses and the small, flat slip term is what's left. The
torque-to-angle gain is `θ_full(v) / 2.0 Nm`:

| Speed          | Approx gain | Felt behavior                          |
|----------------|-------------|----------------------------------------|
| ~1 m/s (floor) | up to ~180 °/Nm | Big wheel motion for a tiny nudge   |
| ~5 m/s         | ~25 °/Nm    | Easy parking-lot corrections           |
| ~15 m/s        | ~5 °/Nm     | Lane-positioning nudges feel solid     |
| ~30 m/s        | ~2 °/Nm     | Highway: small nudge, small offset     |

Speed-aware stiffness, for free, with no gain schedule.

**Torsion-bar torque vs EPS motor torque.** VTB reads `EPAS3S_torsionBarTorque` — the twist in the
column's torsion bar, i.e. **driver intent** at the column — not the EPS motor torque (what the assist
motor produces). If it read motor torque, every angle command openpilot issued would register as a
"driver nudge" because the motor was working to hit it.

## 3. The algorithm, frame by frame

The per-frame work is in `update_override_angle()` (called from `CoopSteeringCarController.update()`),
every other carcontroller frame — 50 Hz, every 20 ms. Top to bottom:

**3.1 Feature gate.** If `CP_SP.flags & COOP_STEERING` is clear or `lat_active` is false,
`reset_override_state()` zeroes `angle_override` and the saturation memory and the commanded angle
passes through unchanged.

**3.2 Engagement ramp** (`resume_steer_desired_rate_limit`). On re-engage the command is
acceleration-limited to `STEER_RESUME_RATE_LIMIT_RAMP_RATE = 300 °/s²` over the 20 ms frame, so even if
openpilot wants to slam the wheel on engage, the actual command ramps up smoothly.

**3.3 Inertia feed-forward (shadow-only).** `tau_inertia = J · alpha_filt` is computed from the
filtered steering-column angular acceleration, gated to zero when `|τ| ≤ deadzone`, and logged with the
reconstructed `tau_intent = τ − tau_inertia`. **It never feeds the override** — `driver_torque_intent`
is set to the raw measured torque. See [Inertia-Comp & Tuning](Inertia-Comp-and-Tuning).

**3.4 Continuous deadzone** (`apply_deadzone`):

```python
def apply_deadzone(signal, deadzone):
  return signal - apply_bounds(signal, deadzone)   # 0 for |τ| ≤ 0.5; τ - sign(τ)·0.5 above
```

No step at the boundary — the output exits the deadzone at zero and ramps up. 0.5 Nm matches typical
column bias plus sensor noise.

**3.5 Speed-dependent gain.** `get_override_torque_to_angle(vEgo, VM, 2.0)` returns the degrees-per-Nm
gain from §2, with the implied angle clipped to the 360° ceiling before dividing by the torque range so
the gain can't go infinite at the speed floor.

**3.6 Holding-torque estimate.**

```python
holding_torque = self.angle_override / torque_to_angle   if |vEgo| > 0.1 else 0
```

"If the current `angle_override` were a steady driver nudge, how much torque would that be?" — the
inverse of the gain. Below 0.1 m/s holding torque is taken as zero (a stopped car has no self-aligning
torque), so a released override is **held** where the driver left it rather than unwound; it unwinds once the
car moves, geometrically with τ = k/125 ≈ 1.44 s below ~3.3 m/s (where the STEER_ANGLE_MAX clamp pins k at
180 °/Nm). The gain itself stays finite at 0 m/s (`max(1, vEgo)` plus that clamp), so this is behavior, not a
numerical guard.

**3.7 Dual-gain rate limit.** Per-frame angle deltas are bounded by how far the current torque is from
the holding torque, with separate away-from-center and centering gains
(`STEER_OVERRIDE_DELTA_GAIN_LIMIT` and `…_CENTERING`). Both currently equal **125 °/s/Nm** because both
bump the same hard cap (`MAX_ANGLE_RATE / DT / TORQUE_RANGE = 5/0.02/2 = 125`). The asymmetric hook is
in the code waiting for tuning; today it produces a smooth ramp, not a step.

**3.8 Double-count avoidance.**

```python
if angle_override_delta * apply_angle_delta > 0:
  angle_override_delta -= apply_bounds(apply_angle_delta, abs(angle_override_delta))
```

If openpilot is already turning the wheel the same way the driver nudges, the planner's contribution is
subtracted so the two don't double-count. If they pull opposite ways, this branch doesn't fire and the
override opposes the planner.

**3.9 Integration.** `self.angle_override += angle_override_delta` — the override is an integrator. The
blended command is `apply_angle + angle_override`.

**3.10 Final saturation** (`apply_steer_angle_limits_vm`, coop params). The last line of defense before
the command leaves the car-controller: the blended angle is run through the same vehicle-model angle
limiter the panda enforces (lateral-accel and jerk bounds, the 360° ceiling, the per-frame rate cap).

**3.11 Anti-windup unwind** (`unwind_override_angle_progressive`). If the final saturator clipped the
request in the override's direction, the override is reduced by exactly the saturation error (clipped to
not flip sign), so it doesn't keep integrating against the safety wall and lag the driver on release.

**One-frame summary:**

```
τ → deadzone → θ_target = τ·gain(v) → rate-limit toward θ_target
              → subtract planner same-direction delta
              → integrate into angle_override
              → blend: apply_angle + angle_override
              → final saturator (panda-matched)
              → unwind override by sat_error
              → emit blended angle on DAS_steeringControl
```

## 4. Integration map

VTB is a thin, post-hoc layer. It touches no planner, no `LatControlAngle`, no cereal struct, no
upstream daemon.

```
        Tesla CAN (party)                          carcontroller (50 Hz, Tesla)
   ┌────────────────────────┐                 ┌──────────────────────────────────┐
   │ EPAS3S_sysStatus 0x370 │  steeringTorque │ apply_angle = apply_steer_angle_  │
   │   torsionBarTorque     │ ───────────────▶│   limits_vm(planner angle)        │  ← 1st saturation
   │   handsOnLevel         │  steeringAngle  │ ────────────────────────────────  │
   │   eacStatus            │  vEgo           │ coop_steer.update(apply_angle, …): │  ← reads CS torque,
   │ DI_speed 0x257         │                 │   τ → angle_override → blend       │     vEgo, CP_SP.flags
   └────────────────────────┘                 │   apply_steer_angle_limits_vm     │  ← 2nd saturation
                                              │ tesla_can.create_steering_control │
                                              └────────────────┬─────────────────┘
                                                               ▼
                                              DAS_steeringControl 0x488 (50 Hz)
                                                               ▼
                                              ┌──────────────────────────────────┐
                                              │ panda firmware (tesla.h)          │
                                              │   3 disengage paths               │
                                              │   angle / rate / jerk bounds      │
                                              └────────────────┬─────────────────┘
                                                               ▼
                                                    Tesla EPAS (angle control)
```

`apply_angle` has already been through `apply_steer_angle_limits_vm` before `coop_steer.update()` runs
*its own* saturation on the blended result. The **double saturation** is intentional: the first
guarantees the unblended planner command is in-bounds; the second guarantees the blended command is too.

## 5. Design notes & known limitations

These are correct-by-design behaviors and open items worth understanding before changing the algorithm:

- **No live inertia compensation yet.** Some measured torque accelerates the wheel's own inertia rather
  than expressing intent, which forces the gains conservative. The inertia feed-forward that would
  subtract it is computed and logged but [shadow-only](Inertia-Comp-and-Tuning) until a validated J
  ships.
- **The dual-gain rate limit is effectively a single gain.** Away and centering gains are both 125
  °/s/Nm because both are pinned by `MAX_ANGLE_RATE / DT / RANGE`. The asymmetry becomes a real lever
  only if the rate cap is raised.
- **Double-count avoidance is a heuristic.** It subtracts the planner's delta only when it's in the same
  direction *as the override delta*. A planner that flips sign mid-frame, or pulls opposite the driver,
  slips past it — the final saturator still catches everything, but behavior near direction reversals
  isn't characterized.
- **Holding-torque estimate is sensitive at high speed.** With a ~2 °/Nm gain, a 5° override implies
  ~2.5 Nm holding torque, so small noise in `angle_override` swings the inferred holding torque (which
  feeds the centering rate). Correct in steady state; worth measuring with real telemetry near the
  centering transition.
- **The post-blend commanded angle isn't on cereal.** `CoopSteeringDataSP` is an internal namedtuple,
  never serialized. To see the true delivered angle you decode the Tesla CAN steering-control message
  (cabana / DBC). Watchable cereal signals are listed in [FAQ & Troubleshooting](FAQ-and-Troubleshooting).
- **Test coverage gaps** (see [Safety Model](Safety-Model) for what *is* pinned): no end-to-end replay
  with VTB engaged, no moving-planner interaction test, no high-speed unit tests.
