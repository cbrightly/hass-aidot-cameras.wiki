# Troubleshooting

Quick fixes for the most common problems. See also [Known limitations](Known-limitations)
and the [FAQ](FAQ).

## Setup fails on Home Assistant 2026.7: "Requirements for aidot not found"

If the log shows:

```
Setup failed for custom integration 'aidot': Requirements for aidot not found:
['python-aidot-cameras[webrtc]>=...'].
```

**this is fixed** as of **`python-aidot-cameras` 0.10.3**. Update the AiDot
integration and restart Home Assistant.

**Background:** HA 2026.7 pins PyAV to `av==17`, while stock
[`aiortc`](https://pypi.org/project/aiortc/) (the WebRTC engine) capped `av<17`,
so the streaming dependency was unsatisfiable and HA reported it as "not found."
As of library **0.10.3**, aiortc is vendored with the PyAV ceiling widened -
aiortc runs unchanged on av 17 - so the integration installs normally on HA
2026.7. **No HA downgrade needed.**

**If you still see it:** update the AiDot integration in HACS and restart Home
Assistant. If HACS shows no update, open the AiDot repository in HACS and use
**Update information** from its menu first: HACS caches its release list. The
fix comes with the integration release (currently 2.53.0, which requires
library `>=1.7.0,<1.8`); restarting alone does not upgrade an installed library.
Confirm your HA version under **Settings -> About**.

## Camera stream won't load in the browser

Which cameras can stream depends on which go2rtc there is (the order they are
tried in is under [Installation](Installation#which-go2rtc-the-cameras-use)):

- **Home Assistant's built-in go2rtc** is part of Home Assistant itself (the
  `go2rtc` integration, loaded by `default_config:`), not an add-on, and it
  cannot take a stream a camera publishes, so nothing is published into it.
  **SDES cameras (the L2 battery models and the A001064 PTZ) only publish**,
  so they need another go2rtc.
- **A separate go2rtc** takes every camera: the **go2rtc** add-on or the
  **WebRTC Camera** integration answering on `127.0.0.1:1984`, or a go2rtc you
  run yourself named by `AIDOT_GO2RTC_API`.
- **The integration's own go2rtc**, from **2.50.0**: with no separate one, the
  integration starts a private go2rtc from the program Home Assistant OS and
  Container ship, the cameras publish into it and Home Assistant's go2rtc
  pulls each camera from it. Before 2.50.0 the SDES cameras were not streamed
  at all on such an install.

If only the SDES cameras (battery, PTZ) fail:

| What you see | What to do |
|---|---|
| The integration is older than 2.50.0 and there is no go2rtc add-on | Update. On Home Assistant OS or Container no add-on is needed from 2.50.0. |
| Home Assistant restarted a few minutes ago | Wait. An install that has had a go2rtc on port 1984 waits five minutes for it after a restart before the integration starts its own; on its first start after the update to 2.50.0 the integration waits about a minute, once. A battery or PTZ camera viewed meanwhile says in the log that it is waiting. |
| **Settings -> Repairs** shows *No go2rtc to publish SDES cameras into* | Nothing answers on port 1984 and the integration could not run its own: the system has no go2rtc program (Home Assistant Core, unless you installed one on the `PATH`), or it did not start. The log says why, in a line starting `go2rtc: this integration's own server`. Install the go2rtc add-on or the WebRTC Camera integration; on Core, put a go2rtc on the `PATH` or set `AIDOT_GO2RTC_API` to one you run. Restart; the issue clears once a go2rtc answers. |

The log line `go2rtc: publishing to ...` says which go2rtc is in use. If every
camera fails, confirm that whichever go2rtc you use is running - for the
add-on, **Settings -> Add-ons -> go2rtc**.

## A camera card is blank and nothing says why

From **2.44.0** each camera has a diagnostic **Stream status** sensor on its
device page. A blank card can mean several different things; the sensor says
which:

| Stream status | What it means |
|---|---|
| **Streaming** | A session is up and media has been seen on it. |
| **Connecting** | An open is in flight, or a session is up and has not delivered media yet. |
| **Waking** | The same on a battery camera, whose open includes its wake. |
| **Retrying** | An open failed or a session ended badly, and the next try is being waited for. A camera the cloud reports offline reads this too; from **2.48.0** its **Online** sensor says whether it is. |
| **Dormant** | Given up after repeated sessions without media. Nothing reopens until the next live view. |
| **Off** | The camera's own switch is off (`camera.turn_off`, or the AiDot app's live-screen switch). |
| **Idle** | Nobody is watching and no background stream is running. |

It updates when the stream changes state, not on the poll, and it stays
available while the camera is offline or asleep - which is when you need it.

Two attributes go with it. **Failed attempts** counts the opens and sessions in
a row that ended without delivering media; it goes back to 0 once media
arrives. **Last end reason** says why the last session or attempt ended, and is
kept while the next one streams, so *Streaming* with a reason reads as
"streaming again after that":

| Last end reason | What happened |
|---|---|
| **No viewer** | The stream was released because nobody was watching. Normal. |
| **Stopped** | The integration stopped the stream itself. Normal. |
| **Connection lost** | The connection to the camera dropped (standard / DTLS cameras). |
| **Closed by the camera** | The camera closed a session that had been delivering video (standard / DTLS cameras). |
| **Stream consumer went away** | The local serve or publish ended - the go2rtc side of the stream went away. |
| **No video** | The session connected and never delivered video (standard / DTLS cameras). |
| **Media stopped** | Media stopped arriving on a session that was up. |
| **Camera stopped answering** | Media and the camera's connectivity answers both stopped (SDES cameras). |
| **No media** | The camera answered the open and then sent nothing. A weak Wi-Fi signal is one cause - see the next section. |
| **Wrong video codec** | The camera sent the other video codec than the one asked for; the session is reopened. |
| **Camera busy** | The camera refused the stream because every viewer it serves at once is taken by something else, usually the AiDot app or an Alexa screen. Close its live view there. From **2.47.0**, with **Mains camera warm-hold** above 0 and nobody watching in Home Assistant, the stream stops asking a busy camera until the next view. From **2.51.0** a camera that stays busy raises a repair; see [A repair says a camera is busy](#a-repair-says-a-camera-is-busy-and-refuses-its-live-view). |
| **Camera not ready** | The camera answered that it is not ready yet (still waking, encoder cold). |
| **Could not connect** | The open failed for another reason: no answer, or no path to the camera was established. |
| **Internal error** | The stream loop ended on an unexpected error. Worth a bug report with the log. |

A second sensor, **Last connect time** (diagnostic, disabled by default), is how
many seconds the last successful open took from its start to the first media.
Failed attempts and the waits between them are not in it.

## A repair says a camera presented a certificate it did not use before

From **2.46.0** (library 1.5.0), each standard (DTLS) camera's security
certificate is learned on its first connections and pinned once 3 connections
in a row present the same one. After that, a connection that presents a
different certificate is refused: the live view stays dark, the camera's
**Stream status** shows *Certificate not trusted* as its last end reason, and
**Settings -> Repairs** shows *\<camera\> presented a certificate it did not
use before*.

That is expected after a factory reset, a firmware update or a replacement of
the camera. It can also mean that another device on your network is answering
in the camera's place. If you reset, updated or replaced the camera, open the
repair and trust the new certificate: the camera's next connection records it,
and it is pinned again after a few connections. If you did none of these, check
your network first. The pins are kept in Home Assistant's storage, so a restart
does not start the learning again. Battery and PTZ (SDES) cameras do not use
DTLS and are not affected.

The repair clears itself once the camera streams again. From **2.47.0** the
integration's **Download diagnostics** keeps the last refusal for each camera
as `dtls_pin_last_refusal`: when it happened (UTC), how many refusals there
have been and when the camera streamed again. Times and a count only, kept
until Home Assistant restarts or the camera leaves the account.

## A repair says a camera has a weak Wi-Fi signal

From **2.44.0**, **Settings -> Repairs** can show *\<camera\> has a weak Wi-Fi
signal*, naming the camera and the signal it reports. It is raised when both of
these hold:

- the camera's Wi-Fi signal (the value behind the **Wi-Fi signal** sensor) has
  read below **-75 dBm** on every reading for 30 minutes, over at least three
  readings; and
- three live views within 24 hours took **30 s or more** to start, or never
  started.

On a signal that weak the camera often answers and then sends no video, so the
card stays blank until a retry gets through. Nothing in the integration's
settings fixes that: move the camera closer to its access point, move or add an
access point nearer the camera, or clear what stands between them.

The issue goes away by itself when the signal reads **-70 dBm** or better twice
in a row, when three views in a row start promptly, or when the stalled views
are more than a day old. A camera that is offline or switched off has none.

Two limits worth knowing:

- **Only battery cameras get it.** A stalled view can only be recognised where
  the view waits longer than 30 s for the camera, which is a battery camera's
  WebRTC view. Mains cameras and the HLS path give no such reading. For a mains
  camera, enable its **Wi-Fi signal** sensor and read it yourself.
- **The count starts again after a Home Assistant restart.** It is kept in
  memory, so the issue needs a fresh half hour of readings and three stalled
  views after one.

From **2.49.4** (library 1.5.10) a camera that only waited its turn is not
counted as a stalled view. The library lets a few cameras open at a time, so on
a dashboard that opens several cold battery cameras together the later ones
wait behind the first; that wait used to be timed as part of the camera's own
start, and could raise the repair on a camera with a low signal.

## A repair says a camera is busy and refuses its live view

From **2.51.0**, **Settings -> Repairs** can show *\<camera\> is busy and
refuses its live view*. A camera serves a limited number of viewers at once,
across every app and device, and with all of them taken by something else
(the AiDot app, an Alexa screen, another program connected to the same camera,
such as a second Home Assistant) it refuses Home Assistant's stream as busy.
Before 2.51.0 the only sign was *Camera busy* as the **Stream status** sensor's
last end reason, so the camera looked broken.

The repair names the camera. It is raised once both of these hold:

- at least **4** stream requests in a row have been refused as busy; and
- there are **5 minutes** or more between the first and the last of them.

What to do:

1. Close the camera's live view in the AiDot app and anywhere else it is open.
2. Wait about two minutes. A camera can keep a viewer's place for about that
   long after the viewer leaves (the library's documented figure, not
   something measured for this release).
3. Open the live view in Home Assistant again.

The repair clears when the camera streams again.

One refusal is normal and raises nothing. Neither does:

- a battery camera that is asleep or waking;
- a camera that is switched off;
- a camera the cloud reports offline.

A camera that streams today behaves as before.

## Camera connects but the picture stays blank (no video)

**Mains (A000088 / M3 Pro) cameras:** a bug fixed in **2.9.14** (library
0.12.14) made every DTLS camera go dark whenever a positive warm-hold window
was configured - the serve was torn down and respawned forever. If a mains
camera shows a blank picture, update to 2.9.14 or later first.

**SDES cameras (battery L2 models and the PTZ / A001064): update to 2.10.0
first.** Before that release these cameras could fail *every* live view, and the
cause was a bug in the integration rather than your network. Opening a view
re-registered the camera with go2rtc, and that call silently dropped the very
stream the camera was publishing - so go2rtc had nothing to serve and the view
went blank. The related "press play once, fail, press again, works" behaviour on
a cold camera is fixed in the same release.

**A camera whose picture is black while everything else looks right: update to
2.11.0.** This one was easy to mistake for a dead camera, because nothing else
was wrong - the camera connected, the stream ran at around 2 Mbps, and eleven
megabytes arrived during a viewing that showed nothing at all. The decoder was
being set up from a description of the video remembered from an earlier session,
and one camera model changes that description between sessions, so the decoder
was told to expect a stream that no longer matched and could not decode a single
frame. A camera that does this is now recognised and the stale description is
neither kept nor used for it again.

Worth knowing when diagnosing this yourself: bytes arriving is not evidence the
picture should be appearing. "Is media arriving" and "is media decodable" are
different questions, and only the second one explains a black picture.

**If it still happens on 2.10.0 or later:** this is **NO_MEDIA** - the camera's
encrypted media can't get back to Home Assistant, usually because the camera
can't reach HA directly and its media isn't traversing the cloud relay. That is
common when the camera sits on a separate VLAN or behind AP/client isolation.

- If the camera **shares the Home Assistant LAN**, set **Connection mode** to
  **LAN only (fastest, same-network only)** (Settings -> Devices & Services ->
  AiDot Cameras -> Configure -> Live view and connection) to bypass the relay.
- If it **can't** share the LAN, this is a camera/network limitation rather than
  an integration bug - the relay path simply isn't carrying the media.

The repeated `ffmpeg SDES stderr` warnings this wrote to the log on every retry
are quieted as of **2.8.9** (they now log at debug); a genuine ffmpeg error still
warns.

## A camera worked, then stopped - and only restarting Home Assistant fixes it

Fixed in **2.9.23** (library `0.14.0`). Update and restart.

Two faults produced this, and they compounded.

Once a stream session had started, the integration treated it as live for good.
When the publisher died underneath it, every later view reused that dead session
and handed go2rtc a stream nobody was publishing to - so the live view failed
with nothing in the log to explain it, and stayed that way until Home Assistant
restarted. Opening a view now asks go2rtc whether a publisher is actually
attached, and restarts the session when it is not. (If go2rtc cannot be reached
the session is left alone, so an unreachable go2rtc can't tear down a working
stream.)

**Battery cameras were hit hardest** and could show no video at all: they are
deliberately excluded from the startup warm-up, so nothing else ever gave them a
session. Mains cameras mostly masked the problem, because the startup warm-up
leaves them running.

Underneath that, the stream handed to ffmpeg advertises both video codecs and has
to be narrowed to the one the camera actually sends. When a session's media
started late there was nothing to narrow on, so the wrong decoder was bound and
go2rtc rejected the published stream outright - no video, for anyone. The codec
is now taken from the camera's own negotiated answer in that case.

## Every device shows as disconnected / offline

Fixed in **2.9.19** (library floor `>=0.13.0`). Update and restart.

The LAN-session check compared a private attribute against an enum that exists in
only one version of the underlying device library. On the newer version - the one
Home Assistant core's own AiDot integration requires - neither is present, so the
check answered "not connected" forever and every device looked permanently
offline. Nothing raised an error, which is why there was nothing in the log to go
on.

## Battery camera drains fast, and its first live view fails until you refresh

Fixed in **2.9.21** (library `0.13.1`). Update and restart.

A battery camera used to be kept in a permanent keepalive: the integration could
not tell whether anyone was actually watching, and "unknown" never released. So
the camera was renewed around the clock against a live view nobody had open -
draining it, and leaving it parked in a permanently-retrying state, which is why
the *first* view would land on a session that never delivered a frame. Hitting
refresh appeared to fix it only because a retry happened to be mid-flight with
media.

## Mains camera re-views are slow again (they used to be instant)

Fixed in **2.9.22** (library `0.13.2`). Update and restart.

Mains cameras were being misread as battery-powered, because the cloud reports
the same `batteryMode` flag on mains cameras with none of the corroborating
battery telemetry. A camera on that path is given the battery idle window instead
of the mains **warm-hold**, so every re-view paid a full cold start - exactly what
the warm-hold exists to avoid.

**From 2.47.0 a slower re-view can also be the new default, not a fault.** The
**Mains camera warm-hold** default went from 0 (never release) to 30 s, so a
mains camera nobody has watched for 30 s is let go, and the next view
reconnects in about 2.4-3.3 s. An installation whose options were saved while
the default was 0 keeps 0. To keep a camera warm around the clock anyway, set
the option to `0`, or from **2.48.0** set that one camera's **Warm-hold**
number to `0`; see [Configuration options](Configuration-options).

Note the floor is a hard `>=0.13.2`: Home Assistant only installs a requirement it
does not already satisfy, so an older library stays in place - and the fix stays
inert - until the floor moves.

## The log is flooded with AiDot chatter (and contains device credentials)

Fixed in **2.9.20**. Update and restart - no configuration needed.

The underlying device library logs routine traffic at WARNING - every ping, frame,
command and connect - and dumps each device's raw record, **including its password
and AES key**, when the device client is constructed. The integration now filters
that by message: the noise and the credential dump are dropped at every level
(including debug), while real failures are untouched.

> **Do not add a `logger:` override for `aidot.device_client` to silence this.**
> It looks like the fix and is a trap. Home Assistant drops the record *before*
> the filter can see it, so setting `aidot.device_client: error` throws away
> `connect device error` - the one message that tells you a device failed to
> connect. You get a quiet log and a silent failure. **If you added such an
> override, remove it.**
>
> To see the protocol chatter deliberately, set `aidot.device_client: debug`,
> which the filter honours. Credentials stay dropped even then.

## Home Assistant says a module "is logging too frequently"

Fixed in **2.20.3** (library `1.0.0rc12`). Update and restart - no configuration
needed.

The warning looks like this, and Home Assistant raises it itself:

```
Module aidot_cameras.camera.webrtc_open is logging too frequently.
200 messages since last count
```

This is a different problem from the device-library chatter above, and the fix
for that one does not touch it. The camera library reports a session's progress
through a channel built for its command-line tool: when something is showing
those messages on a screen they are logged quietly, and when nothing is, the log
itself becomes the channel and they are logged at INFO. Running inside Home
Assistant nothing ever shows them, so per-packet diagnostics ended up at the same
level as the handful of lines that describe a session starting.

There is now a second channel for the steady-state messages, logging at debug
whether or not anything is listening. Measured over 11.7 hours on an eight-camera
install, INFO lines from the library fall from 39584 to 437 - roughly 3400 an
hour to 37. The lines that describe a session are deliberately kept, so the log
still shows a camera waking, offering, connecting and serving.

**If you turned this integration's logging down to `warning` to escape the
noise, you can put it back to the default** and get those session lines again.

The same release stopped one diagnostic writing a camera's **decrypted audio**
to the log as hex. That dump was at INFO, so it reached ordinary log files; it is
now truncated to a short prefix. If you keep old log files or have shared one for
support, they may contain it.

## Fixed in 2.47.0 to 2.53.0: update first

Faults fixed since the 2.46.0 release that have no section of their own. If
you see one of these, update the integration and restart Home Assistant.

| What you saw | Fixed in |
|---|---|
| Standard cameras stop connecting on a system with cryptography 51. It is built on OpenSSL 4.1, whose larger DTLS 1.3 hello the cameras never answered; a camera session is now kept to DTLS 1.2. | 2.47.0 (library 1.5.1) |
| A brief DNS or connect blip at stream open is logged as an ERROR each time, though the open is retried anyway. It is now a WARNING, and an ERROR only once the failures have gone on for a minute. | 2.47.0 (library 1.5.1) |
| A second view of a battery or PTZ camera makes the first view nudge the camera, pulling against the newer one. | 2.47.0 (library 1.5.1) |
| An automation calling `aidot.talk`, `aidot.ptz`, `aidot.wake`, `aidot.sleep`, `aidot.stop_sd_playback` or `aidot.delete_sd_recording` fails with "action not found" while the integration is retrying its setup or waiting for you to sign in. | 2.47.1 |
| Several cameras need a new token at once, one of them gives up mid-refresh, and the others fail with an error or wait forever, quietly stopping another camera's stream. | 2.47.1 (library 1.5.2) |
| A scene or action that sets a bulb's brightness and colour together changes the brightness and drops the colour. | 2.47.1 |
| Two battery cameras that are slow to wake, or never send video, hold every other camera's stream open back for over a minute. | 2.47.2 (library 1.5.3) |
| After the integration is reloaded, the log shows "Connection refused" for a camera every few minutes until Home Assistant restarts (a camera with its "preload stream" option on). | 2.47.2 |
| The log shows `Error occurred: [Errno 101] Network unreachable` or `Please login again.` from the light library as an ERROR. Both are routine and are now WARNINGs. | 2.47.2 |
| Home Assistant OS backups include the played clips (up to 512 MiB). See [Cloud recordings](Cloud-recordings). | 2.47.2 |
| The log shows "Error muxing first keyframe" when Home Assistant's stream starts on the in-sync HLS path. | 2.48.0 (library 1.5.4) |
| A PTZ or battery camera's view is pulled away by a snapshot. | 2.48.0 (library 1.5.4) |
| A battery camera nobody is watching is kept awake longer than set, across reopened views. | 2.48.0 (library 1.5.4) |
| While the internet or DNS is down, the log shows `async_get ClientError: Cannot connect to host ...` as an ERROR on every device-list fetch. It is now a WARNING; an outage that lasts is still reported as before. | 2.49.0 |
| M3 Pro cameras send their video twice, and the log shows "no frame to publish" warnings. | 2.49.1 (library 1.5.6 and 1.5.7) |
| A camera behind a second router (a mesh node or extender in router mode) shows decode errors, broken pictures and doubled, clipped audio. | 2.49.2 (library 1.5.8) |
| The log shows "Error doing job: ... exception in shielded future" on Home Assistant 2026.10 and later. | 2.49.2 |
| A battery or PTZ camera's view in an ffmpeg publishing mode, or the playback of a card recording on one, fails to start and waits for its retry (a port clash). | 2.49.4 (library 1.5.10) |
| `tts.speak` or an announcement on one camera makes every other camera's speaker wait until the clip ends. | 2.49.4 |
| Pressing **Refresh on-device recordings** makes the card recordings' thumbnails disappear. | 2.49.4 |
| A view opened just as a camera's idle time runs out stops a few seconds in, and has to be opened again. | 2.50.0 (library 1.5.12) |
| `aidot.talk`, `tts.speak` or an announcement sits out its clip's full length, up to 5 minutes, after the session carrying it has closed. | 2.50.0 (library 1.5.12) |
| What is said through a battery or PTZ camera plays with a hole in it. (A battery camera can still send a steady tone back to the viewer.) See [Two-way audio](Two-way-audio#battery-and-ptz-cameras-talk-in-one-piece). | 2.50.1 (library 1.5.13) |
| A talk on a battery or PTZ camera that did not start is reported as started. Found by reading the code; not seen on a camera. See [Two-way audio](Two-way-audio#a-talk-that-did-not-start-is-no-longer-reported-as-started). | 2.51.0 (library 1.5.14) |
| A packet the library could not read ends a battery or PTZ camera's stream until it is reopened. Two malformed packets could each do it, from any sender on the network that could reach the camera-facing port; such a packet is now dropped. Never seen from a camera. | 2.51.0 (library 1.5.14) |
| A talk that was cancelled while it was starting plays on, with the camera already being viewed. | 2.51.1 (library 1.5.15) |
| The integration's own go2rtc runs on its defaults for a moment after `.cache` was cleared and it exited. Found by review; not seen on an install. | 2.51.1 |
| With one camera in two AiDot accounts, unloading one account's entry removes the other's busy-camera repair. | 2.51.1 |
| An M3 Pro (A000088) view stops for a few seconds about every 20 s; the log says "closed its session after 20s" each time. Some of these cameras also offer network addresses that never answer, and the library did not tell them which one it used. | 2.52.0 (library 1.6.0) |
| After an M3 Pro (A000088) reopens its connection the picture takes 5 s to come back, or a view opened directly on the go2rtc the cameras publish into stays frozen. | 2.52.0 (library 1.6.0) |
| An L2 battery camera (A001513) on weak Wi-Fi takes 14 s or so to show a picture, or starts with a damaged one. Lost packets were asked for again, but too few at a time and too late. | 2.53.0 (library 1.7.0) |
| An M3 Pro (A000088) view shows nothing for most of a minute, then works; the log says "ended after 21s with no video". The camera connected and sent nothing. It is asked again after 8 s now. | 2.53.0 (library 1.7.0) |
| The sound of a night recording off a PTZ camera's card stops a quarter of the way in. | 2.53.0 (library 1.7.0) |
| The picture of a recording off a PTZ or battery camera's card stands still for seconds at a time. | 2.54.0 (library 1.8.0) |
| A recording off a camera's card shows nothing until all of it has been fetched. | 2.54.0 (library 1.8.0) |

## Reading the health line

Every live session logs one INFO line a minute under
`aidot_cameras.camera.health`:

```
camera <id>: health 20s: packets=1686 (84.1/s) lost=0 (0.0%) stall=0.0s path=direct viewers=present
```

- The link is lossy: `lost` climbs (DTLS models; the SDES models recover loss with
  retransmission and report `bytes` instead).
- The picture froze: `stall` climbs while `lost` stays at 0 - the camera stopped sending. A
  DTLS session with no video for 30 s is re-opened on its own.
- Nobody was watching: `viewers=absent` beyond the idle window, after which the session is
  released. `unknown` means the go2rtc the camera publishes into could not be asked.

A DTLS camera's line also ends with frame figures: `frames` is the pictures a
viewer was served (with the rate), `resent` the frames the camera sent twice and
every consumer dropped, `keyframes` the keyframes in the period, and
`max_keyframe_gap` the longest run of pictures between keyframes since the
session started. SDES cameras carry no frame figures.

`path=relay` means the media rides the vendor's relay rather than your LAN - normal for a
camera on another subnet. The counts are the library's own view of the stream, before
go2rtc. The interval is `AIDOT_HEALTH_LINE_S`; `0` turns the line off.

## A device you added in the AiDot app has not appeared yet

From **2.48.0** a device added to the AiDot account appears within about 5
minutes when the account has a camera: each camera's regular 5-minute cloud
poll already fetches the account's device list, and a device in it that is not
set up yet triggers a refresh at once. An account with no camera has no such
poll, so its device list is refreshed every 30 minutes. Before 2.48.0 a new
device appeared at the next device-list refresh, every 6 hours.

## A device you removed in the AiDot app still shows in Home Assistant

Not for long. A device that has left the AiDot account is removed from Home
Assistant by the integration: a camera as soon as the cloud announces the
removal (from **2.40.0**), anything else at the next full device-list refresh
(every 6 hours with a camera on the account; from **2.48.0** every 30 minutes
without one), or at once on a reload.

- **A device you disabled in Home Assistant is kept.** From **2.49.0** its
  device page offers **Delete** once it has left the account. Home Assistant
  refuses the delete for the account itself and for anything the account
  still has (it would only come back).
- **A device another integration also uses is only detached** (from
  **2.49.4**). On Home Assistant before 2026.10 a device can belong to several
  integrations (one that registered the same MAC address, say); the whole
  device used to be removed, and the other integration's entities on it with
  it. A device that is this integration's alone is removed as before.
- From **2.47.1** a camera or light that left the account also stops being
  polled. Before that it went on being polled every five minutes until Home
  Assistant restarted, logging an update failure each time.

## A leftover entity for a control that was removed

Some controls were removed once the cameras were shown to acknowledge the
command and then ignore it - a switch that did nothing and reported nothing.
Home Assistant keeps the entity until you delete it.

| Entity | Removed in | Use instead |
| --- | --- | --- |
| `switch.<camera>_auto_tracking` on a camera that cannot pan or tilt | 2.17.3 | nothing - the camera ignored it |
| `switch.<camera>_ir_light` | 2.15.0 | `select.<camera>_night_vision`, which does switch the IR cut filter |
| `select.<camera>_resolution` | 2.11.9 (entity cleared in 2.12.0) | nothing - see [Resolution](Resolution) |

Delete the stale entity if it lingers after updating.

## Live view plays in slow motion (about a tenth of real speed)

**Fixed in integration 2.30.4 - update.** This is a different fault from the
buffering one below, even though both read as "slow".

The Picture / Picture Glance card opens Home Assistant's built-in HLS dialog,
which only accepts AAC audio. The integration used to register an
`ffmpeg:<stream>#audio=aac` source with go2rtc so that dialog had sound. Some
go2rtc builds stamp that transcode's timestamps on a 90 kHz clock while
advertising `MPEG4-GENERIC/8000`, so the audio arrived stretched about
elevenfold - and because players sync video to audio, the video crawled to
match. It affected every camera and every model, and nothing was logged as an
error.

To confirm it on a version before 2.30.4, capture the same stream twice over
the same wall-clock window and compare how long each result *claims* to be:

```
ffmpeg -rtsp_transport tcp -i "rtsp://<host>:8554/aidot_<id>?audio=pcma" -c copy pcma.mkv   # ~15 s for 15 s
ffmpeg -rtsp_transport tcp -i "rtsp://<host>:8554/aidot_<id>?audio=aac"  -c copy aac.mkv    # ~163 s for 15 s
```

From 2.30.4 that go2rtc AAC source is no longer offered, so the dialog plays at
the right speed; 2.30.4 to 2.30.7 left it silent. From **2.30.8** the dialog
has sound by default through the **Audio in HLS and recordings** option
(**Configure -> Audio and recordings**; from **2.39.0** part of the
**Publishing, and audio in HLS and recordings** choice): the camera library
publishes its own AAC track, encoded in-process with timestamps that follow the
camera's own audio clock, and only the HLS path asks go2rtc for it. Pick a
"no audio in HLS and recordings" mode and
the dialog is silent, at the right speed. WebRTC cards
([Dashboard cards](Dashboard-cards)) carry the camera's own audio untouched
either way. Moving to a different card does not fix the speed on an older
version, because a downstream go2rtc prefers the same AAC source and relays the
bad timestamps unchanged.

## Stream is slow / buffers like HLS instead of WebRTC

Live view is served over **go2rtc WebRTC** (low-latency) whenever go2rtc is
reachable: each camera publishes its video and audio straight into go2rtc
(direct publish, the default since 2.35.0) and the
integration hands Home Assistant the go2rtc RTSP URL. Nothing is ever published
into Home Assistant's built-in go2rtc. The cameras publish into a go2rtc on
port 1984 or the one `AIDOT_GO2RTC_API` names, or, from **2.50.0**, into the
integration's own. Where none of those is there (Home Assistant Core with no
go2rtc program), a standard (DTLS) camera is served on a local port that Home
Assistant's go2rtc pulls, and an SDES camera is not streamed (see above). With
no go2rtc at all a standard camera falls back to Home Assistant's HLS pipeline
(higher latency) - so confirm go2rtc is running (above).

The other common cause is the card: the default Picture cards play through
Home Assistant's HLS dialog. See [Dashboard cards](Dashboard-cards).

Note: the **first view of an idle camera always has the handshake delay** (see
[Cameras](Cameras#connection-timing-cold-start)) before WebRTC takes over.

To force the HLS fallback (e.g. for debugging), set `AIDOT_GO2RTC=0` in the Home
Assistant process environment. `AIDOT_GO2RTC_API` overrides the go2rtc REST base
URL (default `http://127.0.0.1:1984`).

## "Camera must be streaming" error on PTZ or `aidot.talk`

**PTZ** rides the active stream session: open the live camera card in the Home
Assistant UI to establish it, then retry. **`aidot.talk`** does not need a live
view - it reuses the live session when one is open and otherwise opens its own
temporary session and closes it afterwards - so if it reports this error the
camera could not be reached at all (asleep, off the network, or held by the
AiDot app's live view); the error's wording predates that behaviour.

## The live view's microphone button is missing, or plays nothing

The button is from **2.50.0** and experimental; see
[Two-way audio](Two-way-audio#the-live-views-microphone-button-experimental).

For a camera's live view to have it:

- Home Assistant is **2026.12** or newer, with **Two-way audio** switched on
  under **Settings -> System -> Labs**;
- the integration was reloaded, or Home Assistant restarted, after the feature
  was switched on;
- the view is a WebRTC live view (the HLS dialog has no button; Home Assistant
  offers it over WebRTC only);
- Home Assistant is opened over **HTTPS** (a browser gives a plain `http://`
  page no microphone);
- `AIDOT_CARD_TALK=0` is not set.

The talk goes through the integration's own go2rtc, which is started from the
go2rtc program Home Assistant OS and Container ship. The button is shown and
plays nothing where that cannot be done:

- there is no go2rtc program on the machine (Home Assistant Core);
- `AIDOT_GO2RTC_MANAGED=0` is set, which switches the integration's own
  go2rtc off;
- the camera has an **orientation** set in its settings (Home Assistant reads
  that camera through ffmpeg, and it gets no return channel);
- it is a standard camera that Home Assistant pulls with no go2rtc in
  between;
- Home Assistant's `go2rtc:` `url:` points at the server the cameras use.

A talk whose audio is no longer being played (the session carrying it went
away) is ended after 3 s, so the next press starts a new one.

## Every live view has dropped to HLS at once; the log shows `go2rtc: add stream 'aidot_...' failed http=400` for every camera

go2rtc's own configuration file (`go2rtc.yaml`, the WebRTC add-on's or
integration's) holds a stream listed twice, which makes that go2rtc (1.9.9)
reject every registration until the duplicate is removed by hand. go2rtc saves
each registration by reading the file, patching it and writing it back, with
nothing guarding that cycle, so two registrations landing at once could leave
a stream listed twice. From **2.34.3** this integration never writes two
registrations at once, which is what tore the file (2.30.6 had only kept one
camera's own registrations apart), and from **2.34.4** a **repair issue** in
Settings names the condition and goes away once a registration succeeds.

To fix an existing file: stop go2rtc, delete the second copy of the duplicated
`aidot_...:` block in `go2rtc.yaml` (the key line and its `- rtsp://...` line
below it), start go2rtc. The warning's text from library 1.0.0rc41 on quotes
go2rtc's reason (`mapping key ... already defined`).

## The PTZ camera's HLS view or recording is blank in the in-sync publishing mode, while the live view works

The in-sync mode is the default of **Publishing, and audio in HLS and
recordings** (before 2.39.0, the "In-sync audio for recordings" switch). The
camera answered in H.265 despite the H.264 pin (it does so in roughly one
open in seven), and only an H.264 session can feed the in-sync stream. From
library **1.0.0rc42** (integration 2.33 and later) such a session is abandoned
and re-opened, up to twice; the log line is `sent video payload type 97 against
an offer pinned to 96 ... re-opening`. If it still happens, the camera insisted
three times in a row and the session was served as it came; the next one is
normally fine.

## A recording or HLS view started just after a camera went idle produced nothing

Fixed in **2.30.6**. Update and restart.

Home Assistant resolves a camera's stream source only when it creates a stream,
and otherwise reuses the one it cached - even a stopped one. A battery camera's
session was then released 120 s after its last viewer, so a `camera.record` (or the
Picture cards' HLS dialog) started in the next few seconds got the old stream,
which pointed at a source no longer being published: it answered 404, never
re-opened the camera, and the recording never wrote a file. The integration now
replaces a cached stream whose session has ended at the moment Home Assistant
is about to reuse it, so the camera is opened again. A stream over a live
session is reused exactly as before.

## A notification's clip starts a few seconds in, after the motion

Fixed in **2.34.2**. Update; clips cached by an older version are made again.

Reading the cloud's clip, the integration threw away everything it had read
while working out the clip's format - the whole first part of the clip, about
3 s, often with the motion that triggered the notification. 2.34.1 hid the
blank picture this left at the start; from 2.34.2 nothing is lost (a 12 s clip
is its full 15 s again).

## Clips in the Media Browser show blank or won't play

Recorded clips require an **active AiDot cloud storage subscription**. Check the
AiDot mobile app to confirm the camera's cloud plan is active. See
[Cloud recordings](Cloud-recordings).

If clips and card recordings stopped playing after the integration was
reloaded, or after a setup that had to be retried, **update to 2.49.4**. The
hardware encoder check is shared by every clip, and a reload while it ran
cancelled it for all of them, so each clip request was dropped until the check
had finished by itself or Home Assistant restarted.

## Motion events are not firing

1. Check that `switch.motion_detection` is **on** for the camera.
2. Motion is cloud-**polled** (~30 s), not pushed, so a new event can take up to
   ~30 s to appear - this is normal.
3. **Update to 2.8.5 or later.** Earlier versions reloaded the integration on
   every account-token refresh, which re-primed the motion poll and dropped any
   event that landed just after - so motion (and occupancy) could look stuck.
4. If events consistently never arrive, **reload** the integration from the
   entry's `...` menu under **Settings -> Devices & Services -> AiDot
   Cameras** (the **Reload** button on the AiDot device is gone from 2.39.0).
5. **Check whose account Home Assistant is signed in with.** Motion events come
   from the camera's cloud event list, and that list is only populated for the
   account that **owns the home** - a member the home is *shared to* reads an
   empty list and so gets no motion events, no notifications, and no cloud
   recordings, even though the owner's phone in the AiDot app shows all three.
   This is an account-role limit on AiDot's side, not a fault in the
   integration. If motion never fires but the app shows events, sign Home
   Assistant in with the **home-owner** account (the one the cameras were added
   under). See also [Cloud recordings](Cloud-recordings#nothing-shows-up).

## Authentication error / integration keeps reloading

**As of 2.8.5** the integration no longer reloads itself on every account-token
refresh - that self-reload was the usual cause of "keeps reloading" and of
motion/occupancy dropping out, so update to the latest first.

If it still reloads, your AiDot credentials have likely expired or changed: go to
**Settings -> Devices & Services -> AiDot Cameras -> Reconfigure** and re-enter them. To
reload on demand, use the entry's `...` menu (the **Reload** button on the
AiDot device is gone from 2.39.0).

Two faults around signing in again were fixed in **2.47.1**:

- **You were asked to sign in again though the stored login still worked.** A
  camera's five-minute poll that found both tokens gone started
  reauthentication at once. It now tries the stored login first, as the
  account refresh already did, polls once more, and asks you only if that
  fails.
- **The reauthentication form failed after a background re-login.** The saved
  data was replaced with a login reply that has no country, so a later form
  failed with a KeyError. The new token is now merged into the saved data.

## LAN control is not attaching to cameras

Enable **Local camera control** in the integration options (**Settings -> Devices
& Services -> AiDot Cameras -> Configure**). This only works for **mains-powered** cameras;
battery cameras are excluded by design. Changes take effect **after restarting**
Home Assistant. If cameras still don't attach, confirm they are on the **same
subnet** as the Home Assistant host.

## A camera in the AiDot app blocks Home Assistant (or vice versa)

A camera serves a **limited number of viewers at once**, across every app and
device, and a session Home Assistant holds is one of them. With all of them
taken the camera refuses one more as busy. Snapshots and recorded clips are
unaffected.

**Home Assistant cannot open the camera.** Its **Stream status** sensor shows
*Camera busy* as the last end reason, and from **2.51.0** a camera that stays
busy raises a repair that names it. Close the live view in the AiDot mobile
app, on an Alexa screen (Fire TV, Echo Show) and anywhere else it is open,
wait about two minutes, then open it in Home Assistant again. See
[A repair says a camera is busy](#a-repair-says-a-camera-is-busy-and-refuses-its-live-view).

**The AiDot app or an Alexa screen cannot open the camera.** Update first;
three causes on Home Assistant's side are fixed:

| Cause | Fixed in |
|---|---|
| Home Assistant held a session on every mains camera around the clock with nobody watching. The **Mains camera warm-hold** default is now 30 s after the last viewer leaves instead of 0 (never release). An installation whose options were saved while the default was 0 keeps 0: set it to 30, or any positive number of seconds, under [Configuration options](Configuration-options). | 2.47.0 |
| An open that was cancelled or failed left the camera holding a viewer slot until its own timeout. The camera is now told to close the session. | 2.48.0 (library 1.5.4) |
| A restart of Home Assistant left every camera's session open, and each camera kept a viewer slot until its own timeout ran out. The cameras are now stopped when Home Assistant shuts down. | 2.48.0 |
