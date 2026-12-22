# Cameras overview

This page explains how camera streaming works so the timing and limitations make
sense. For specific topics see [PTZ control](PTZ-control),
[Two-way audio](Two-way-audio), [Resolution](Resolution), and
[Cloud recordings](Cloud-recordings).

## How live streaming works

When go2rtc is reachable, live view is served over **go2rtc WebRTC**, which is
low-latency once connected. Each camera publishes its video and audio straight
into go2rtc from the integration's own process (direct publish, the default
since 2.35.0 and from 2.39.0 part of the **Publishing, and audio in HLS and
recordings** choice), and the integration hands Home Assistant the
go2rtc RTSP URL. Nothing is published into Home Assistant's built-in go2rtc.
The cameras publish into a go2rtc on port 1984 (the go2rtc add-on or the
WebRTC Camera integration) or the one `AIDOT_GO2RTC_API` names; from
**2.50.0**, when there is neither, the integration runs a second, private
go2rtc of its own, and Home Assistant's go2rtc pulls each camera from it.
Where none of those is there, a standard (DTLS) camera is served on a local
port that Home Assistant's go2rtc pulls, and with no go2rtc at all it falls
back to Home Assistant's **HLS** pipeline (higher latency).

> **SDES cameras need a go2rtc they can publish into.** The SDES models (the
> L2 battery cameras and the A001064 PTZ) only publish; they have no local
> port to pull, and Home Assistant's built-in go2rtc cannot take a published
> stream. From **2.50.0** that needs nothing installed on Home Assistant OS or
> Container: the integration's own go2rtc takes them when no other one is
> there, and an install that has the go2rtc add-on or the WebRTC Camera
> integration is not changed. On Home Assistant Core with no go2rtc program
> they are not streamed, and **Settings -> Repairs** shows *No go2rtc to
> publish SDES cameras into*. See
> [Installation](Installation#which-go2rtc-the-cameras-use).

Media flows **LAN-direct** when the camera is on the same network as Home
Assistant. When they are on different networks, media is relayed through the
AiDot cloud **STUN/TURN** servers - latency and reliability then depend on the
relay, so LAN-direct is always preferable.

## Connection timing (cold start)

Opening a **cold** (idle) camera runs the proprietary handshake before any video
appears:

| Camera type | Cold open |
|---|---|
| Mains, standard (DTLS) models | **~2.4 - 3.3 s** |
| Mains, SDES models (PTZ / spotlight) | **~2.3 - 2.8 s** |
| Battery (L2) models, from idle | **~3 - 6 s** |

These are how long the camera takes to start sending video, read from the
integration's own log on a live install: the middle 80% of about 300 cold
opens, 2026-09-15 to 16. An earlier and much smaller read on 2026-09-07 put
battery cameras at 6-9 s; the larger sample is the one to trust, and the
figures here now match the README rather than contradicting it.

A **warm** view starts immediately, because the session is already open. What
you see on a dashboard adds Home Assistant's own stream pipeline on top, which
depends on your card - see [Dashboard cards](Dashboard-cards). One install on
one network: treat these as the shape to expect, not a guarantee.

These figures are when the camera starts sending. With
[direct publish](Configuration-options) (on by default since 2.35.0) the
stream reaches go2rtc sooner than it did through an ffmpeg process - measured
side by side on seven cameras, most of all on the standard models. That is a
different measurement (when go2rtc has the stream,
not when the camera starts sending), so it is not a row in this table.

A battery camera's first view is almost entirely the camera waking up, and that
wake is variable: on one camera across one day it announced itself anywhere
from 1 s to 33 s after the request (measured 2026-09-07; the spread, not the
median, is the point). Most first views land in the range above; an occasional
one takes considerably longer, and the view waits it out - showing
**Connecting** and then **Buffering** - rather than failing. A camera that
really is unreachable gives up after about a minute.

From **2.44.0** the camera's **Stream status** sensor says what a blank card is
waiting for (waking, connecting, retrying and so on), and a battery camera
whose slow views go with a weak Wi-Fi signal gets a repair issue saying so.
See [Troubleshooting](Troubleshooting#a-camera-card-is-blank-and-nothing-says-why).

Nothing wakes a battery camera unless you are watching it (or, from 2.41.0,
you call `aidot.wake` ahead of a view; see [Services](Services)). The
thumbnail on a dashboard card comes from the cloud, the periodic sensor refresh skips battery
cameras, and they are excluded from the start-up warm-up that mains cameras get.
From 2.36.0 a motion event does not warm one either (a notification's tap opens
the cloud clip, not a live view), and when you close a view the camera goes back
to sleep within about half a minute of the last viewer leaving, plus Home
Assistant's own 30 s for the HLS dialog. Before 2.36.0 a closed view kept a
battery camera streaming for two to two and a half minutes.

Once connected, the WebRTC stream is low-latency. **Subsequent views - and, on a mains
camera with Pre-connect on motion on (off by default from 2.38.0), views
pre-warmed by a recent motion event - are quicker**, because the session is
already up; a fresh viewer still pays go2rtc's pipeline startup.

### Keeping cameras warm

- **Mains cameras**: the **Mains camera warm-hold** option keeps the session
  open for a while after the last viewer leaves, so a quick re-view is
  instant. From **2.47.0** the default is 30 s (before, it was `0`, never
  release): after that the camera is let go, and the next view reconnects in
  about 2.4-3.3 s. The reason is that a camera serves a limited number of
  viewers at once, across every app and device, and a session Home Assistant
  holds is one of them: held around the clock with nobody watching, it could
  keep the AiDot app or an Alexa screen (Fire TV, Echo Show) from connecting.
  Viewers are counted by go2rtc, so Frigate or an NVR reading from go2rtc
  counts, and keeps the camera streaming while it reads. The start-up warm-up
  still runs, and a camera it warmed that nobody opens is let go after about a
  minute.

  Set the window to `0` in [Configuration options](Configuration-options) to
  hold mains cameras warm around the clock anyway. An installation whose
  options were saved while the default was 0 keeps 0.

  From **2.48.0** each mains camera also has a **Warm-hold** number on its
  device page (seconds) that overrides the window for that camera alone, for
  example `0` to keep one camera always warm while the others are let go.
  Until it is changed, and again once it is set back to the integration-wide
  value, the camera follows the integration-wide option (its
  `follows_integration_option` attribute says which). A change applies from
  the camera's next session and does not reload the integration.

  > **Some cameras cannot be held warm, and are better off dormant.** A few
  > models stop sending video once nobody is watching, and drop the connection
  > from their end. Held warm, such a camera is detected as stalled and
  > reconnected over and over - on one PTZ that was six reconnects in a day,
  > each leaving a brief burst of damaged timestamps that can make a
  > `camera.record` fail while live view is unaffected. If you see repeated
  > reconnects on an idle camera that is held warm (a warm-hold of `0`), give
  > it a positive warm-hold window (the default 30 s, or 120 s) so it goes
  > dormant between views instead. The cost is the cold-open delay above on
  > the next view.
- **Battery cameras**: warm-hold is ignored; from 2.36.0 they are never held
  warm and are not pre-warmed on motion either - a stream opens only when
  someone views the camera, and closes again within about half a minute of
  the last viewer leaving.

## What the camera detects, and what it does about it

**Detection types.** These cameras separate a person from a vehicle from a
package from a pet, and each gets its own switch -- **Person** (called Human
before 2.39.0), **Vehicle**, **Package** and **Pet detection**. Person
detection is typically on from the factory. Use them to make an automation fire only for what you care about,
rather than for every motion event.

**What was detected.** The **Motion** event entity carries the kind of each
event (motion, person, vehicle, package, pet). From **2.44.0** there is also a
binary sensor per kind - **Person detected**, **Vehicle detected**, **Package
detected** and **Pet detected** - on when the camera records an event of that
kind and off 120 s after the last one, like the Occupancy sensor. They are
disabled by default; enable the ones you want on the device page. A mains
camera gets a kind's sensor when it has that kind's detection switch. A
battery camera is not asked for its detection types (that would wake it), so
it gets all four, and one for a kind it does not detect simply stays off.

**Last event picture.** From **2.44.0** each camera has a **Last event** image
entity: the picture the cloud stored for its most recent detection event, with
the event's time as its state. It needs events in the cloud list, as the Motion
entity does. Home Assistant fetches the picture once when the event arrives and
serves it itself, so showing it wakes no camera and opens no stream; after a
restart it shows the newest event that has a picture.

**Auto alarm** (called Automatic siren before 2.39.0). Separate from the siren
control, which sounds the siren now: **Auto alarm** decides whether the camera
sounds it *by itself*, and **on motion** / **on person** (and, from 2.39.0 on a
camera that reports it, **on glass break**) decide what sets it off. The
triggers are inert while the master is off, and turning a trigger on will not
arm the master.

Both groups are camera settings read over a slow round trip, so the switches
appear a few minutes after startup rather than immediately, and a camera that
has not answered shows **unknown** rather than *off*. Battery cameras are asleep
and report none of this.

## Light when someone appears

Cameras with a floodlight can turn it on by themselves when they see someone.
**Light when someone appears** is that automation - it is the switch that used
to be called *Floodlight automation*, renamed in 2.23.0 because the old name did
not say what it did. Its entity ID did not change, so existing automations and
dashboards keep working.

Two settings sit under it:

| Entity | What it does |
|---|---|
| **Linger duration** | 20, 30, 40 or 50 seconds: how long a person must stay before the camera triggers. Called *Light stays on for* before 2.39.0; it is not the light's on-time. Exactly the four values the camera offers - it is not a free range. |
| **Light brightness** | 10 to 100. The floor is **10, not 0**: zero is outside the range the camera accepts, and "off" is the floodlight entity itself. |

**They appear on different sets of cameras, and that is deliberate.** The
duration appears only on models that *declare* the setting - the battery L2
line. The M3 Pro line reports a duration value in the cloud but has no such
setting on the camera and discards the write, so it gets no control. Brightness
is real on every model that reports it, checked on the camera rather than
assumed, so it appears wherever it is reported.

2.23.0 offered the duration everywhere and was wrong to; 2.23.1 fixes it and
removes the stale control from your entity list.

**Light behavior** - Constant or Flash - is the third setting, added in 2.24.0.
It appears on the same cameras as the duration.

It was missing for a while because the write was acknowledged and the value
never changed. That turned out to have nothing to do with the setting: a battery
camera was never given time to wake before the command arrived behind its own
wake. Fixed in the library, and every setting on a battery camera should be more
reliable as a result.

## The stream cap

The concurrent-stream cap sizes itself to your camera count automatically, so
every camera - warm or cold - can stream at once. Set the
`AIDOT_MAX_CONCURRENT_STREAMS` environment variable to impose a hard ceiling;
warm cameras count against it while held. The practical limit on a small host
is CPU: each live mains camera decrypts its stream in-process.

## A limited number of viewers per camera (app contention)

A camera serves a **limited number of viewers at once**, across every app and
device, and a session Home Assistant holds is one of them. With all of them
taken by something else (the AiDot mobile app, an Alexa screen), the camera
refuses Home Assistant's stream as busy, and a session Home Assistant holds can
keep the app from connecting. Close the live view in the app before streaming
in Home Assistant. **Recorded clips and snapshots are unaffected.**

Home Assistant takes up less of that limit than it did:

| From | What changed |
|---|---|
| 2.47.0 | An unwatched mains camera is let go 30 s after its last viewer leaves, instead of being held for good (above). A busy camera nobody is watching in Home Assistant is let go too: with a warm-hold above 0, the stream stops asking it for a session until the next view (library 1.5.1). |
| 2.48.0 | A camera is told to close a session the integration gives up on, instead of holding a viewer slot until its own timeout (library 1.5.4). |
| 2.48.0 | The cameras are stopped when Home Assistant shuts down, so a restart no longer leaves every camera holding a viewer slot until its own timeout. |

From **2.51.0** a camera that keeps refusing Home Assistant's stream as busy
says so under **Settings -> Repairs**, instead of only looking broken. See
[Troubleshooting](Troubleshooting#a-repair-says-a-camera-is-busy-and-refuses-its-live-view).

## DTLS retries

Connections to DTLS-mode cameras are probabilistic per attempt; the integration
retries silently, so a brief delay before a stream loads is normal.

## Commands that need an active stream

PTZ moves ride the **active stream session** - the camera must be streaming for
them to reach it. Open the live view first, then issue the command. Two-way
audio does not need one: `aidot.talk` reuses the live session when one is open
and otherwise opens its own temporary session and closes it afterwards; the
speaker media player (2.49.0) plays by the same path. The live view's
microphone button (2.50.0, experimental) talks over the session being watched.
See the linked pages for each.

## Switching a camera off

From **2.40.0** a camera entity supports `camera.turn_off` and `camera.turn_on`,
the same switch the AiDot app shows on its live screen. Off, the camera keeps
its cloud connection (its settings can still be changed) but stops streaming
and recording. The camera entity stays available and keeps reading **idle**:
Home Assistant's camera state is only idle, streaming or recording, and has no
"off" (earlier text here said the entity reads off; it does not). The camera's
**Stream status** sensor and, from 2.49.0, its speaker media player read
**off**, so use one of those in an automation or a dashboard condition.
On, it streams again within about 15 s. The integration pauses its reconnects
while a camera is off, so an off camera costs nothing in the log or on the
network. A camera removed from the AiDot account disappears from Home
Assistant as soon as the cloud announces it (2.40.0), instead of at the next
device-list refresh.
