# Cooperative Steering (VTB) — Wiki

**Nudge the steering wheel without disengaging.** This fork of
[sunnypilot](https://github.com/sunnypilot/sunnypilot) ports dzid26's **Virtual Torque Blending (VTB)**
for angle-control Teslas: it reads the driver's torque on the steering column, converts it into a
**bounded steering-angle offset**, and adds it on top of openpilot's commanded angle — so you can
reposition in a lane, ease around an obstacle, or tighten a slow turn while lateral control stays
engaged. The torque-to-angle mapping comes straight from the vehicle model, so the same effort buys a
big motion at parking-lot speed and a subtle one on the highway, with no gain tables.

> ⚠️ **VTB is steering actuation and this is alpha research software. You are the last line of
> defense.** Read [Safety Model](Safety-Model) before driving and validate every build in an empty lot.

## ▶ Start here

New to the feature? Read **[Overview & Enable](Overview-and-Enable)** — requirements, how to turn it
on, and what it feels like.

## Topics

**Using it**
- [Overview & Enable](Overview-and-Enable) — requirements, the UI toggle, and the by-feel behavior.
- [MADS Finger Engagement](MADS-Finger-Engagement) — tap-to-engage with a configurable finger count, and the
  steering-wheel tilt buttons.
- [Big Model via Jetlink](Big-Model-via-Jetlink) — experimental, comma 4 only: openpilot's big driving model on a
  supported iOS device or a Mac over USB, and what happens when the link drops.
- [FAQ & Troubleshooting](FAQ-and-Troubleshooting) — symptoms, causes, and fixes.

**Under the hood**
- [Cooperative Steering Deep-Dive](Cooperative-Steering-Deep-Dive) — the physics and the frame-by-frame algorithm.
- [Safety Model](Safety-Model) — the three disengage paths and the command bounds panda enforces.
- [Inertia-Comp & Tuning](Inertia-Comp-and-Tuning) — shadow-mode inertia FF and how to tune it.

**Reference**
- [Parameters & Constants](Parameters-and-Constants) — every param, constant, and flag bit in one table.

## Requirements

- A **comma 4** (the primary development device) or a comma 3X, running **AGNOS 20.8-sunnypilot.1** (sunnypilot's own AGNOS build — the version this build pins in `launch_env.sh`; a device on any other version, older or comma's stock 20.8, prompts to update before it will start).
- An **angle-control Tesla** (Model 3 / Model Y). Tesla-only; no-ops on other brands.

## Canonical reference

The version-controlled technical reference ships in the repo at
[`docs/COOPERATIVE_STEERING.md`](https://github.com/FeistyFinn/sunnypilot/blob/vtb-port/docs/COOPERATIVE_STEERING.md).
This wiki is the expanded user + developer guide; the in-repo doc is the concise canonical source.
