# Parameters & Constants

A single reference for every param, tunable constant, and flag bit. Other pages link here instead of
repeating values.

## Parameters

Set via the UI (comma 4: Settings → tesla; comma 3X: Settings → Vehicle → Tesla), the sunnylink settings page, or
directly with `python /data/openpilot/openpilot/common/params.py <Key> <value>`.

| Param | Type | Default | Gating | Effect |
| --- | --- | --- | --- | --- |
| `TeslaCoopSteering` | bool | `0` | offroad-only toggle | Master enable. Sets `CP_SP.flags COOP_STEERING` (bit 2) at car-init. |
| `TeslaMadsScreenButton` | int enum (0 / 1 / 2 / 3) | `0` (Off) on a fresh install; an existing Tesla install with the param unset is migrated to `1` (3 Finger). **Set it explicitly** — `3` is **5 fingers** | offroad-only, only shown when `HAS_VEHICLE_BUS` is set | MADS screen-button gesture. Holds a `MadsScreenButtonType` **ordinal, not a finger count**: `0` = Off, `1` = 3 Finger, `2` = 4 Finger, `3` = 5 Finger. Stored `PERSISTENT \| BACKUP`. Threaded to both `CP_SP.flags` and `CP_SP.safetyParam` (see [MADS](MADS-Finger-Engagement)). |
| `TeslaRightScrollTiltLeft` / `TeslaRightScrollTiltRight` | int enum (0 / 1 / 2) | `1` (Driving Personality) / `2` (MADS) | offroad-only, on the sunnylink settings page; shown like `TeslaMadsScreenButton`; acts only when the car start sees the steering-wheel switches on the VEHICLE bus; `2` acts only with MADS on | What tilting the right scroll wheel left / right does: `0` = Off, `1` = Driving Personality (a gap-adjust button press; openpilot longitudinal only), `2` = MADS (a second MADS button, threaded to both `CP_SP.flags` and `CP_SP.safetyParam`). Stored `PERSISTENT \| BACKUP`. See [MADS](MADS-Finger-Engagement#steering-wheel-tilt-buttons). |
| `TeslaCoopSteeringInertiaJ` | float | `0.08` | offroad-only; on the sunnylink page under advanced settings, 0.05–0.15 | Scales the **logged** inertia feed-forward only (**shadow-only, never steers**). Hard-clamped to `0.15`. See [Inertia-Comp & Tuning](Inertia-Comp-and-Tuning). |
| `TeslaVtbHud` | bool | `0` | none (display only) | comma 4 only: the small onroad VTB readout (mode, J, fit progress, MADS finger minimum), shown on drives with cooperative steering enabled. |

Every setting above except `TeslaVtbHud` is read **once at car-init**, so changes take effect on the next ignition / drive cycle, not live.

### Big model via jetlink

| Param | Type | Default | Gating | Effect |
| --- | --- | --- | --- | --- |
| `JetlinkLink` | int enum (0 / 1 / 2) | `2` (iOS device) | offroad-only, on the comma 4's jetlink panel (Settings → jetlink); refused over sunnylink | `0` off, `1` usb, `2` iOS device. `3` (jetlink's Wi-Fi link) is refused and reads as off. Read **live**: a change while driving hands the big model back, which is why the panel is offroad-locked and sunnylink cannot write it. Your choice; the comma never rewrites it. While the Wi-Fi clash hold applies, `JetlinkLinkEffective` (written only by the comma, cleared at every start) is `0` instead. Stored `PERSISTENT`, **not** BACKUP, so a settings restore leaves it as it was. See [Big Model via Jetlink](Big-Model-via-Jetlink). |
| `JetlinkSpec`, `JetlinkProgress`, `JetlinkFetch` | JSON | none | written by jetlink; refused over sunnylink | jetlink's own state. Do not edit. |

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
| 4 | `MADS_SCREEN_BUTTON_3_FINGER` | MADS screen button armed with a 3-touch-point floor. |
| 8 | `MADS_SCREEN_BUTTON_4_FINGER` | MADS screen button armed with a 4-touch-point floor. |
| 16 | `MADS_SCREEN_BUTTON_5_FINGER` | MADS screen button armed with a 5-touch-point floor. |
| 32 / 64 | *(free)* | Briefly held the retired inertia-comp bits; upstream's next allocations, so VTB bits stay at 1<<16 and up. |
| 65536 (1<<16) | `HAS_SWC_STATUS` | The steering-wheel switches (`VCLEFT_switchStatus`, 0x3C2) are on the VEHICLE bus. |
| 131072 (1<<17) | `TILT_LEFT_PERSONALITY` | Right scroll wheel tilt left = Driving Personality. |
| 262144 (1<<18) | `TILT_LEFT_MADS` | Right scroll wheel tilt left = MADS. |
| 524288 (1<<19) | `TILT_RIGHT_PERSONALITY` | Right scroll wheel tilt right = Driving Personality. |
| 1048576 (1<<20) | `TILT_RIGHT_MADS` | Right scroll wheel tilt right = MADS. |

Bit 4 briefly held the retired `COOP_STEERING_INERTIA_COMP` and was marked "do not reuse"; that is
superseded — it is **deliberately reclaimed** for `MADS_SCREEN_BUTTON_3_FINGER`. Safe because
`TeslaFlagsSP` is recomputed from params at car-init and never persisted, so the only cost is reading
older logs.

### `TeslaSafetyFlagsSP` (`CP_SP.safetyParam`, threaded to panda)

| Bit value | Name | Meaning |
| --- | --- | --- |
| 1 | `HAS_VEHICLE_BUS` | Mirrors the openpilot flag. |
| 2 | `MADS_SCREEN_BUTTON_3_FINGER` | Panda MADS touch-point floor = 3. |
| 4 | `MADS_SCREEN_BUTTON_4_FINGER` | Panda MADS touch-point floor = 4. |
| 8 | `MADS_SCREEN_BUTTON_5_FINGER` | Panda MADS touch-point floor = 5. |
| 4096 (0x1000) | `MADS_TILT_LEFT` | Right scroll wheel tilt left is a panda MADS button. |
| 8192 (0x2000) | `MADS_TILT_RIGHT` | Right scroll wheel tilt right is a panda MADS button. |

The tilt bits are deliberately high: the next bits up are the ones upstream allocates next, and a collision would be
silent.

### MADS screen-button encoding

| `TeslaMadsScreenButton` | `TeslaFlagsSP` bits | `TeslaSafetyFlagsSP` bits |
| --- | --- | --- |
| `0` — Off (default) | none set | none set |
| `1` — 3 Finger | `MADS_SCREEN_BUTTON_3_FINGER` (4) | `MADS_SCREEN_BUTTON_3_FINGER` (2) |
| `2` — 4 Finger | `MADS_SCREEN_BUTTON_4_FINGER` (8) | `MADS_SCREEN_BUTTON_4_FINGER` (4) |
| `3` — 5 Finger (recommended) | `MADS_SCREEN_BUTTON_5_FINGER` (16) | `MADS_SCREEN_BUTTON_5_FINGER` (8) |

These are **three independent flags, not a two-bit count**, and *no bit set* is meaningful: it encodes
**Off**, and the panda then holds the MADS button `UNAVAILABLE` (the gesture is disabled entirely).

Both openpilot and the panda compare the (noisy) reported touch count with `>= N`, so they never desync.
The configured count is a **floor**, not an exact match. See
[MADS Finger Engagement](MADS-Finger-Engagement).

## Panda safety limits (`tesla.h`)

| Limit | Value | Meaning |
| --- | --- | --- |
| Torsion-bar disengage | `> 5.0 Nm` (strict) | Hard-yank disengage path. |
| Hands-on disengage | `hands_on_level ≥ 3` | EPS hands-on detector. |
| EAC fault disengage | `eac_status == 0 && eac_error_code == 9` | Angle-rate fault (fast flick). |
| Max steering angle | 360° | EPAS faults above this. |
| Longitudinal accel bounds | +2.0 / −3.48 / 0.0 m/s² | max / min / inactive, with reverse-prevention. |

See [Safety Model](Safety-Model) for the full picture.
