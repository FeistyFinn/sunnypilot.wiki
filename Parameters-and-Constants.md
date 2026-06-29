# Parameters & Constants

A single reference for every param, tunable constant, and flag bit. Other pages link here instead of
repeating values.

## Parameters

Set via the UI (Settings → Vehicle → Tesla) or directly with
`python /data/openpilot/common/params.py <Key> <value>`.

| Param | Type | Default | Gating | Effect |
| --- | --- | --- | --- | --- |
| `TeslaCoopSteering` | bool | `0` | offroad-only toggle | Master enable. Sets `CP_SP.flags COOP_STEERING` (bit 2) at car-init. |
| `TeslaInfotainmentMadsToggleFingers` | int (3 / 4 / 5) | `5` | offroad-only toggle | MADS infotainment-tap finger count. Threaded to both `CP_SP.flags` and `CP_SP.safetyParam` (see [MADS](MADS-Finger-Engagement)). |
| `TeslaCoopSteeringInertiaJ` | float | `0.0` → module default `0.08` | param only | Scales the **logged** inertia feed-forward only (**shadow-only, never steers**). Hard-clamped to `0.15`. See [Inertia-Comp & Tuning](Inertia-Comp-and-Tuning). |

All are read **once at car-init**, so changes take effect on the next ignition / drive cycle, not live.

## Algorithm constants (`coop_steering.py`)

| Constant | Value | Unit | Meaning |
| --- | --- | --- | --- |
| `STEER_OVERRIDE_MIN_TORQUE` | 0.5 | Nm | Deadzone — torque below this produces zero override. |
| `STEER_OVERRIDE_MAX_TORQUE` | 2.5 | Nm | Top of the mapped range; ~ where the EPS disengages via `hands_on_level` 3. |
| `STEER_OVERRIDE_TORQUE_RANGE` | 2.0 | Nm | Usable post-deadzone span (`MAX − MIN`). |
| `STEER_OVERRIDE_MAX_LAT_ACCEL` | 2.0 | m/s² | Lateral-accel target for full driver torque (comfort-mode-like). |
| `STEER_OVERRIDE_TARGET_ANGLE_MAX` | 360 | deg | Hard angle ceiling (EPAS faults above this). |
| `STEER_OVERRIDE_DELTA_GAIN_LIMIT` | 125 | °/s/Nm | Away-from-center ramp gain. |
| `STEER_OVERRIDE_DELTA_GAIN_LIMIT_CENTERING` | 125 | °/s/Nm | Toward-center ramp gain (`MAX_ANGLE_RATE / DT_LAT_CTRL / RANGE`). |
| `MAX_ANGLE_RATE` (coop params) | 5 | °/20 ms | Per-frame angle-rate cap (panda-safety-matching). |
| `DT_LAT_CTRL` | 0.02 | s | Angle-command cadence (`DT_CTRL 0.01 × STEER_STEP 2` → 50 Hz). |
| `STEER_RESUME_RATE_LIMIT_RAMP_RATE` | 300 | °/s² | Caps wheel acceleration on resume/engage (no snap). |
| `STEER_INERTIA_J` | 0.08 | kg·m² | Default column inertia for the shadow FF (literature 0.05–0.15). |
| `STEER_INERTIA_J_MAX` | 0.15 | kg·m² | Hard clamp on the field-tunable J. |
| `STEER_INERTIA_TORQUE_LIMIT` | 2.5 | Nm | Clamp on the inertia FF term (= `STEER_OVERRIDE_MAX_TORQUE`). |
| `STEER_ALPHA_FILTER_RC` | 0.04 | s | First-order filter RC on the steering-column acceleration. |

## Flag bits

### `TeslaFlagsSP` (`CP_SP.flags`, read by openpilot)

| Bit value | Name | Meaning |
| --- | --- | --- |
| 1 | `HAS_VEHICLE_BUS` | Infotainment multi-touch present on the VEHICLE bus (deprecated harness). |
| 2 | `COOP_STEERING` | Cooperative steering master enable. |
| 4 | *(retired)* | Was `COOP_STEERING_INERTIA_COMP`; inertia FF is now shadow-only. **Do not reuse.** |
| 8 | `MADS_TOGGLE_FINGERS_4` | MADS finger count = 4 (two-bit encoding with bit 16). |
| 16 | `MADS_TOGGLE_FINGERS_5` | MADS finger count = 5. |
| 32 | *(retired)* | Earlier inertia-mode bit. **Do not reuse.** |

### `TeslaSafetyFlagsSP` (`CP_SP.safetyParam`, threaded to panda)

| Bit value | Name | Meaning |
| --- | --- | --- |
| 1 | `HAS_VEHICLE_BUS` | Mirrors the openpilot flag. |
| 2 | `MADS_TOGGLE_FINGERS_4` | Panda MADS finger count = 4. |
| 4 | `MADS_TOGGLE_FINGERS_5` | Panda MADS finger count = 5. |

### MADS finger-count encoding

| Fingers | `TeslaFlagsSP` bits | `TeslaSafetyFlagsSP` bits |
| --- | --- | --- |
| 3 (legacy) | both clear | both clear |
| 4 | `MADS_TOGGLE_FINGERS_4` (8) | `MADS_TOGGLE_FINGERS_4` (2) |
| 5 | `MADS_TOGGLE_FINGERS_5` (16) | `MADS_TOGGLE_FINGERS_5` (4) |

Both openpilot and the panda compare the (noisy) reported touch count with `>= N`, so they never desync.
See [MADS Finger Engagement](MADS-Finger-Engagement).

## Panda safety limits (`tesla.h`)

| Limit | Value | Meaning |
| --- | --- | --- |
| Torsion-bar disengage | `> 5.0 Nm` (strict) | Hard-yank disengage path. |
| Hands-on disengage | `hands_on_level ≥ 3` | EPS hands-on detector. |
| EAC fault disengage | `eac_status == 0 && eac_error_code == 9` | Angle-rate fault (fast flick). |
| Max steering angle | 360° | EPAS faults above this. |
| Longitudinal accel bounds | +2.0 / −3.48 / 0.0 m/s² | max / min / inactive, with reverse-prevention. |

See [Safety Model](Safety-Model) for the full picture.
