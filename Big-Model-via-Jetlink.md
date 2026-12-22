# Big Model via Jetlink

> ⚠️ **Experimental, comma 4 only, iOS device link by default.** The big model runs on a host you plug into the comma, and
> anything that host does (an app sent to the background, a hot host, a pulled cable) ends the link. This fork then
> disengages. Validate the setup parked and in an empty lot before relying on it.

## What it is

Upstream openpilot drives the comma 4 on its small driving model. [jetlink](https://github.com/zoompilot/jetlink) (MIT,
from the zoompilot fork) runs openpilot's **big** driving model on a host plugged into the comma's USB-C port, and hands
each frame's result back to the comma. This fork carries a minimal port of it for the default driving model:

- the link's only on-device switch, in a **jetlink** panel in the comma 4's settings;
- a status icon on the home screen and onroad;
- its own **Big Model Link Lost** alert, which disengages whatever is steering when the link goes;
- MADS waiting, paused, while the big model loads.

On a new install the link defaults to the **iOS device** link (a device that ran an earlier build keeps its stored
setting). Pick **Off** if you do not use jetlink or you use a custom driving model: then no jetlink process starts, the
driving model, alerts and settings behave as they do without it, and ADB can be turned back on (Settings → developer).

## Requirements

- A **comma 4**.
- The **default driving model**. A custom (tinygrad) model makes jetlink unavailable.
- A USB 3 USB-C data cable.
- One host, powered separately: the comma does not charge the host over the cable. Either:
  - a **supported iOS device** (a USB-C, USB 3 model on version 26.1 or later) running the Jetlink app from
    TestFlight, on the **iOS device** link; see jetlink's
    [iOS guide](https://github.com/zoompilot/jetlink/blob/v0.11.2/docs/iphone-app.md) for the supported models and the
    free space the model needs;
  - an **Apple silicon Mac** (macOS 15 or later) running Jetlink for Mac, on the **usb** link; see jetlink's
    [Mac guide](https://github.com/zoompilot/jetlink/blob/v0.11.2/docs/macos-app.md);
  - another host jetlink supports, on the **usb** link: untested with this fork.

jetlink's Wi-Fi link is disabled in this build: a comma set to it reads as off. A comma 3X is refused too: jetlink
supports it, but this fork has neither a picker nor any testing for it.

## Set it up

Do all of it offroad (parked, car off), with the comma online.

1. **Set up the host** with jetlink's guide for it ([iOS](https://github.com/zoompilot/jetlink/blob/v0.11.2/docs/iphone-app.md),
   [Mac](https://github.com/zoompilot/jetlink/blob/v0.11.2/docs/macos-app.md)), up to its comma steps. Skip those:
   they install zoompilot, and this fork already carries jetlink.
2. **Pick the link on the comma 4:** Settings → **jetlink** → **link** → **usb** for a Mac or other computer, or
   **iOS device** for a supported iOS device. The iOS device link first shows a page on what it does to the network
   (below); confirm it there. The picker is locked while onroad.
3. **Connect the host** with the cable. On an iOS device, open Jetlink, allow **Local Network** access, keep it on
   screen and wait for **Connected over USB 3**.
4. **Wait for the green icon** in the comma's home screen footer. It pulses while the model downloads and prepares.
5. **Check performance** with jetlink's benchmark (1 minute, then 10 minutes as the host warms up), following its guide.
6. **Turn off automatic updates** for the Jetlink app in TestFlight. The comma and the app must speak the same jetlink
   link protocol (this build pins jetlink **v0.11.2**), so an app that updates ahead of the comma can stop the link.
   Update both together when jetlink's release notes say the protocol changed. TestFlight builds expire after 90 days:
   if the matching build expires or is no longer offered, the iOS device link stops until this build moves to a jetlink
   release that matches the app. Meanwhile use the **usb** link with a Mac, or leave the link off.

## Driving with it

- **Start on gentle roads.** A link loss while engaged hands steering back to the small model from an empty history
  (see [Safety behavior](#safety-behavior)), which matters most on curves. Get to know how often your host drops the
  link before you rely on it on curvy roads.
- **Keep the host running:** on an iOS device, the Jetlink app on screen and the device unlocked; on a Mac, Jetlink
  open and the Mac awake.
- **The small model drives first.** The big model takes over only while nothing is engaged. When it is ready and
  something is engaged, the icon dims: disengage fully (MADS included) to switch. You do not need to stop.
- **After the switch**, engaging is refused for about 5 s (**Big Model Loading**), then **Big Model Ready** chimes.
  MADS turned on during the load waits paused and resumes when the load ends, unless something else also refuses it.
- **The jetlink panel** shows what the link is doing (off, connecting, preparing, ready, ready to switch, big model
  on, reconnecting, failed, unavailable), the big model's name, and why it is unavailable when it is. **failed** means
  the model could not be prepared: see jetlink's troubleshooting, linked at the end of this page.

### The status icon

The comma 4 shows the link with the existing big-model icon: in the home screen footer, and onroad in the bottom-left
model-source slot.

| Icon | Meaning |
| --- | --- |
| Pulsing | The model is downloading or preparing, or the big model is joining the drive. Wait. |
| Green | Ready while parked; the big model is driving onroad. |
| Dimmed green | Ready, waiting for nothing to be engaged: disengage fully to switch. |
| Orange | Unavailable or failed: the model is not built or could not be prepared, or the host went away after the big model drove. Read the offroad alert or the jetlink panel. |
| None | The link is off, or no host is attached. |

Onroad, the icon shows for a couple of seconds after it changes or when you engage, then hides; only a pulsing icon
stays. The home screen's footer shows it steadily.

## Safety behavior

- **Link loss while in control disengages.** If the link drops or lags while openpilot **or MADS steering** is in
  control, the comma alerts **Big Model Link Lost** and soft-disables (3 s; the alert turns to an immediate-disable
  alert in its last half second). The small model restarts from an empty history, so engaging is refused until about
  5 s after the loss while it refills (**Big Model Link Lost**, "Small model restarting").
- **During the soft disable, the restarted small model steers.** Until the 3 s are up it is what steers, and with an
  empty history it starts out commanding far less turn than a curve needs: on a curve the car can straighten and run
  wide for a second or two until it catches up. On a straight road the effect is smaller. **Take over at the alert**;
  do not wait for the 3 s to run out. jetlink's own default keeps steering on that same restarted small model without
  disengaging; this fork disengages instead.
- **A paused MADS ends too.** MADS paused (for example with the brake held, when MADS is set to pause on brake) counts
  as in control: on a link loss it ends with a **Big Model Link Lost** refusal alert and its sound, and nothing steers
  again until you re-engage.
- **A link loss with nothing engaged** only refuses engagement while the small model refills.
- **The big model takes over only while nothing is engaged.** The driving model checks that a moment before it
  switches, so an engagement in that same fraction of a second can still catch the switch: the big model then steers
  from its first frames, and engaging was not refused. Only a link loss hands back while something is engaged, and
  that disengages it.
- **ADB is turned off** while the link holds the comma's USB port: both need the port. It stays off after the link is
  turned off; turn it back on yourself if you use it.
- **sunnylink cannot change it.** The comma refuses every Jetlink setting written over sunnylink, and none of them is
  backed up, so a settings restore leaves the link as it was. The sunnylink page shows the link's status read-only.

The panda safety model is unchanged: every steering and longitudinal command is still bounded as described in
[Safety Model](Safety-Model), whichever model computed it.

## iOS device link and Wi-Fi

The iOS device link runs a small private network over the USB cable: the comma hands the iOS device an address on
jetlink's iOS link subnet (listed in jetlink's
[installation reference](https://github.com/zoompilot/jetlink/blob/v0.11.2/docs/installation-reference.md#custom-usb-integrations)).
If the comma's Wi-Fi network uses that same subnet, the two clash. So:

- while the comma's Wi-Fi address is on that subnet, the link is **held** off by itself and the panel says so. Your
  choice stays iOS device; nothing is rewritten;
- the hold ends by itself once the comma is on another network (for a few seconds) or has no Wi-Fi address (for about
  10 s), with a backoff against flapping at the edge of the range;
- it is decided while parked. Arriving on such a network while driving is only logged; the hold applies once parked;
- a drive that **starts** while the comma is still on that network runs the small model: jetlink decides once, when the
  driving model starts.

## Turning it off

comma 4 → Settings → **jetlink** → **link** → **off**, offroad. The panel stays reachable while any link is set, so
it can always be turned off. Off is the right choice if you do not use jetlink; it also gives ADB back.

| Param | Values | Notes |
| --- | --- | --- |
| `JetlinkLink` | `0` off, `1` usb, `2` iOS device (default) | Your choice, set on the comma 4's jetlink panel, offroad. `3` (Wi-Fi) is refused. Not backed up; refused over sunnylink. |
| `JetlinkLinkEffective` | `0` / `1` / `2` | What jetlink actually runs: your choice, except `0` while the Wi-Fi clash hold applies. Written only by the comma, cleared at every start. Do not edit. |
| `JetlinkSpec`, `JetlinkProgress`, `JetlinkFetch` | jetlink's own | Written by jetlink. Do not edit. |

## Troubleshooting

- **"Jetlink unavailable: …" offroad alert.** The link is set but cannot run; the alert says why: the Wi-Fi link is
  disabled on this build, a custom (tinygrad) driving model is selected, or a reason of
  jetlink's own (for example, the comma's side of the USB link could not be set up, or jetlink's process stopped).
- **The panel says "held".** The comma's Wi-Fi network uses jetlink's iOS link subnet, so the link waits. See
  [iOS device link and Wi-Fi](#ios-device-link-and-wi-fi).
- **"Big model ready: disengage to switch".** The big model is ready but something is engaged; disengage and
  re-engage to switch.
- **"Plugged in, no answer: open Jetlink on the host".** The host is attached but has not connected after about 12 s:
  bring the Jetlink app to the screen and check its link type.
- **The icon is dimmed.** Something is engaged: the big model waits for nothing to be engaged before it takes
  over. Disengage fully, MADS included.
- **Big Model Link Lost on a drive.** The host lagged or went away: an app sent to the background, a locked iOS
  device, a hot host, or the cable. Keep the app on screen and the host cool and charged, and check the cable.
- **The link does not come up after an app update.** The app may speak a newer link protocol than this build's
  jetlink. Install the app build that matches this build's jetlink, and keep TestFlight's automatic updates off.
- **The app says its build expired.** TestFlight builds expire after 90 days. Install the build that matches this
  build's jetlink if TestFlight still offers it; if not, the iOS device link waits for this build to move to a jetlink
  release that matches the app. Use the **usb** link with a Mac meanwhile, or leave the link off.
- More in jetlink's [troubleshooting](https://github.com/zoompilot/jetlink/blob/v0.11.2/docs/troubleshooting.md).
