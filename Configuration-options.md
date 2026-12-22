# Configuration options

After the integration is set up, open **Settings -> Devices & Services -> AiDot
Cameras -> Configure** to adjust its behaviour. That opens a menu with four
pages (from **2.34.4**; it was three before, with the audio settings on the
streaming page): **Live view and connection**, **Audio and recordings**,
**Motion notifications - targets and wording**, and **Motion notifications -
per camera**. **All options have sensible defaults and most users never need to
change them.**

> When a default changes in a release (2.35.0 turned three options on by
> default; 2.47.0 changed **Mains camera warm-hold** from 0 to 30), a choice
> you have already saved in the options is kept.

## Live view and connection

| Option | Default | What it does |
|---|---|---|
| **Camera stream port base** | 18600 | Base local port for serving camera streams to Home Assistant / go2rtc (each camera uses `base`..`base+399`). With direct publish on (the default) only a standard (DTLS) camera that cannot publish straight into go2rtc still uses it. Change only if it conflicts with another service. |
| **Connection mode** | Automatic - LAN preferred, relay fallback (recommended) | How cameras connect. **Automatic - LAN preferred, relay fallback** offers every path and prefers the LAN, keeping the cloud relay as a fallback - cameras on the same LAN connect directly, and only a camera with no direct route rides the relay. **LAN only** skips the relay for a faster (~1 s vs ~3-4 s) start, but a camera that cannot reach Home Assistant directly will not connect (battery cameras keep the relay regardless - it is their only path back from a cloud wake). Each camera reports the path in use under Diagnostics as `media_path`. |
| **SDES fast connect** | On | Matches the official app: skips the livePlayResp wait and goes straight to the video handshake, so SDES (battery) cameras start ~4.5 s sooner. The PTZ camera is excluded automatically (its handshake needs the slower path). If a live view ever drops to a snapshot on a specific camera, turn this off. |
| **Mains camera warm-hold (seconds)** | 30 | How long a mains-powered camera's live session is kept warm after the last viewer leaves, so re-opening it is instant instead of paying the full cold-start handshake. From **2.47.0** the default is 30 (before, `0`): an unwatched camera is let go soon after, because a held session takes one of the limited number of viewers the camera serves at once and can keep the AiDot app or an Alexa screen (Fire TV, Echo Show) from connecting. Viewers are counted by go2rtc, so Frigate or an NVR reading from go2rtc counts. A camera that was let go reconnects on view in about 2.4-3.3 s (see [Cameras](Cameras#connection-timing-cold-start) for current per-model timings). `0` never lets go: views are instant around the clock, and one of the camera's viewers is in use around the clock. An installation whose options were saved while the default was 0 keeps 0; set 30 (or any positive number of seconds) to get the new behaviour. **A camera that stops sending video when unwatched cannot be held warm at all** - it is detected as stalled and reconnected repeatedly - so do not give those `0`. Each warm camera keeps decrypting, which costs host CPU. From **2.48.0** a mains camera's own **Warm-hold** number, once changed, overrides this for that camera ([below](#warm-hold-for-one-camera)). Battery cameras ignore this: from **2.36.0** they are never held warm or pre-warmed on motion, and stream only while someone is watching (see [Cameras](Cameras)). |
| **Warm camera sessions at startup** | On | Opens a session on every mains camera in the background at startup (staggered so the handshakes don't collide), so the first view after a restart is instant instead of paying the cold start (about 2.4-3.3 s on a mains camera; battery models are slower and are excluded anyway). With a warm-hold window (the default from 2.47.0), a camera warmed this way that nobody opens is let go again after about a minute. Battery cameras are excluded. |
| **Pre-connect on motion** | Off | From **2.38.0**. Opens a mains camera's session when it reports motion, so a live view opened soon after starts warm instead of paying the cold start (about 3 s); the session then stays open as long as the warm-hold keeps it. Off by default because a motion notification opens the cloud clip, not a live view, so most of these sessions streamed to nobody; before 2.38.0 every motion event did this. Mains cameras only; battery cameras are never pre-connected. Takes effect without a reload. |
| **List the SD card when a battery camera is viewed** | Off | From **2.44.0**. Battery cameras only. While a live view or a `camera.record` of a battery camera is running, the integration also asks the camera what its SD card holds, and for the thumbnails of its newest recordings, over the session that view already has open - so the **On device** folder fills in without pressing **Refresh on-device recordings**. It never wakes the camera or opens a session of its own, and does not keep the camera awake after the view closes. At most one listing per camera every 5 minutes, and none while the list is less than 15 minutes old. Off by default because the listing shares the camera's Wi-Fi link with the live picture. Takes effect without a reload. See [On-device recordings](On-device-recordings#battery-cameras-listing-while-you-watch). |
| **Local camera control** | Off | Routes camera *settings* writes (LED, motion detection, night vision, sensitivity, volume, PTZ tracking) over the LAN instead of the cloud, for eligible mains-powered cameras, with automatic cloud fallback. Does not affect video. Battery cameras are skipped automatically. Takes effect after a restart. |

### Warm-hold for one camera

From **2.48.0** each mains camera has a **Warm-hold** number on its device page
(`number.<camera>_warm_hold`, in seconds, a configuration entity). It is not
on the options pages, but it is the same setting for one camera:

| | |
|---|---|
| What it does | Overrides **Mains camera warm-hold** for that camera alone, for example `0` to keep one camera always warm while the others are let go. |
| What it shows | The window the camera uses. Until it is changed, and again once it is set back to the integration-wide value, the camera follows the integration-wide option; its `follows_integration_option` attribute says which. |
| When it applies | From the camera's next session. It does not reload the integration. |
| Battery cameras | Get none: they are never held warm. |

## Audio and recordings

Its own page from **2.34.4**; before that these settings sat on the streaming
page.

| Option | Default | What it does |
|---|---|---|
| **Publishing, and audio in HLS and recordings** | Direct publish, in-sync audio for HLS and recordings | One choice, from **2.39.0**, in place of the three switches it replaces (Direct publish into go2rtc, Audio in HLS and recordings, In-sync audio for recordings; a saved combination becomes the mode that ran it). How each camera reaches go2rtc, and how Home Assistant's own HLS dialog (the Picture cards) and `camera.record` recordings get its sound; WebRTC views carry the camera's own audio in every mode. The choices: **Direct publish, in-sync audio for HLS and recordings** (recommended: each camera's video and audio go straight into go2rtc, and HLS and recordings read the stream from this integration with sound and picture on one clock); **Direct publish, HLS and recordings through go2rtc** (a recording that starts mid-stream can have its sound up to about 0.75 s behind); **Direct publish, no audio in HLS and recordings**; **ffmpeg per standard camera**, with or without HLS audio (an ffmpeg process per standard camera, the pre-2.35 shape). SDES cameras (the battery models and the PTZ) always publish directly and need a go2rtc that can take a published stream (the add-on, the WebRTC Camera integration, `AIDOT_GO2RTC_API`, or from **2.50.0** the one the integration runs itself when none of those is there; see [Installation](Installation#which-go2rtc-the-cameras-use)); Home Assistant's built-in go2rtc cannot. Video is always pinned to H.264 from **2.39.0**; the old "Pin camera video to H.264" option is gone. The global "SDES camera audio" option is gone too: each SDES camera's **Camera audio (in HA stream)** switch decides. |
| **Camera audio gain (dB)** | 0 | Volume trim for SDES camera audio, applied after the level normalizer the library runs on every camera. `0` (the default from **2.37.10**) serves a battery or PTZ camera at the same loudness as an M3 Pro. Raise it if a camera is too quiet, lower it if it clips. Before 2.37.10 the default was `-8` on the raw microphone signal, which served these cameras as silence; an install that saved that default keeps it, so set `0` to match. A quiet room still reads quiet: the normalizer does not lift a microphone's noise floor. |

## Motion notifications

Available from **2.19.0**. Nothing is sent until you switch a camera on under
**Motion notifications - per camera**. Changing any of these settings takes
effect on the next event without reloading the integration, so live streams are
not interrupted.

> **This is an independent notification path from the AiDot app's.** Home
> Assistant produces these notifications by polling each camera's cloud event
> list on a timer; the AiDot app receives its own through a separate push
> channel. The two do not touch each other - turning the app's notifications
> off does not stop these, turning these off does not change the app's, and
> both can run at once. That is unlike almost every other control the
> integration exposes: motion detection, the siren, the detection types, the
> floodlight and so on all mirror a setting stored on the device, so a change
> made on either surface shows on the other. Notifications are the exception.
>
> One thing they still share: a notification only fires if the camera actually
> records an event, and *whether* it records is governed by the camera's own
> detection settings (motion detection, detection types, the alarm triggers) -
> and those settings are mirrored controls. So the notification *channel* is
> independent of the app; the events that feed it are the same events the app
> would see.
>
> If notifications never fire at all, the most common cause is an account
> one: the cloud event list is only populated for the home **owner**, so a
> member the home is shared to gets none - see
> [Troubleshooting](Troubleshooting#motion-events-are-not-firing).

### Targets and wording

| Option | Default | What it does |
|---|---|---|
| **Default notification targets** | (none) | The `notify.*` services to send to - for example a phone running the companion app (`mobile_app_<name>`). The list shows the services on your instance; you can also type a name that is not listed. Used by every camera that does not set its own targets. |
| **Cooldown per camera (seconds)** | 60 | After a notification for a camera, further motion from that camera is not sent for this long. A **person** detection still gets through a cooldown that plain motion started. `0` disables the cooldown. |
| **Notification title** | `{camera}: {event_title}` | Placeholders: `{camera}`, `{event}` (motion/person), `{event_title}` (Motion/Person), `{time}` (the event's local time), `{device_id}`. |
| **Notification message** | `{event_title} detected at {time}` | Same placeholders as the title. |
| **Open the clip inside the Home Assistant app (experimental)** | Off | When a notification is tapped, play the event's clip on a page inside the Home Assistant app. Off: the tap opens the clip's own link, which the iPhone app opens in Safari. From **2.34.0**. |

### Per camera

Pick a camera, then:

| Option | Default | What it does |
|---|---|---|
| **Send a notification for** | Off | **Off**: never. **All motion and person events**. **Person only**: only when the camera reports a person. |
| **Targets for this camera** | (use defaults) | Overrides the default targets for this camera only. Leave empty to use the defaults. |

Each notification carries the event's still image; tapping it opens the clip's
own link (the iPhone app opens it in Safari), or a page inside the companion app
with **Open the clip inside the Home Assistant app** on. Repeated notifications
for the same camera replace each other instead of piling up.

> The clip link inside a notification is valid for a week, including across
> Home Assistant restarts (since 2.19.10). After that it is refused; open the
> clip from the Media browser instead.

## Choosing settings for your setup

- **All cameras on the same LAN as Home Assistant** -> the default **Connection
  mode: Automatic** already connects them directly; switch to **LAN only** if
  you want the slightly faster start and have no remote cameras.
- **A camera on another network / VLAN / behind strict NAT** -> keep **Connection
  mode: Automatic** (the default) so it can fall back to the cloud relay.
- **You want a push when a camera sees someone** -> set your phone under
  **Motion notifications - targets and wording**, then switch the camera to
  **Person only** under **Motion notifications - per camera**.
- **You want mains cameras instant at all times** -> set **Mains camera
  warm-hold** to `0` (always warm; the default before 2.47.0). Each camera
  then has one of its viewers in use around the clock, which can keep the
  AiDot app or an Alexa screen from connecting.
- **You want one camera instant at all times, and the rest let go** -> leave
  the option at its default and set that camera's **Warm-hold** number to `0`
  (2.48.0).
- **The AiDot app or an Alexa screen cannot open a camera** -> check that
  **Mains camera warm-hold** is not `0`: an installation that saved its
  options before 2.47.0 keeps the old default. Set it to 30.
- **One camera keeps reconnecting while idle** -> it is a model that stops
  sending when unwatched, and cannot be held warm. Give it a positive
  **warm-hold** (the default 30 s, or 120 s) so it goes dormant cleanly
  instead of stall-reconnecting.
- **You prefer unwatched cameras to rest** -> that is the default from 2.47.0;
  a longer window (for example `300`) keeps re-views instant for longer.
- **You run many cameras on a lean host** -> each warm camera keeps
  decrypting, so keep a positive warm-hold to shed idle CPU load.
- **A battery camera's On device folder is always empty or old** -> turn on
  **List the SD card when a battery camera is viewed**, and the card is listed
  whenever you watch the camera.
- **You want camera setting changes to stay on the LAN** -> enable **Local camera
  control** (mains cameras only) and restart Home Assistant.

> The concurrent-stream cap sizes itself to your camera count automatically
> (override with the `AIDOT_MAX_CONCURRENT_STREAMS` environment variable), so
> warm cameras no longer crowd out live views.

## Video decoding

From **2.11.0** the integration works out which video decoder your machine can
actually use, in the background when it starts, and uses it where it genuinely
helps. Where a machine has video decoding hardware that works, it is used; where
it does not, software decoding is used exactly as before. There is nothing to
configure.

The choice has to be measured rather than looked up. The list of decoders ffmpeg
reports describes what the program was built with, not what the machine can do:
a Raspberry Pi 4 lists decoders for graphics hardware it does not have, and one
for its own video hardware that fails to start. So each candidate is made to
decode a sample first, and only one that works is used.

Hardware decoding is also not always faster. On an Apple M1, VideoToolbox
decodes H.264 about three times slower than software does. Candidates are
therefore ranked by measured speed on your own machine and the faster one wins,
whichever that turns out to be - so on many machines the honest answer is
software, and that is not a failure.

This never delays startup. It costs a Raspberry Pi 4 about six seconds, once;
a machine with no video decoding hardware is answered in about three
milliseconds without starting anything. The answer is remembered per machine and
re-measured only if ffmpeg itself changes.

To override it:

| Variable | Effect |
|---|---|
| `AIDOT_VIDEO_DECODER` | Force a decoder by name (`h264_v4l2m2m`), or an acceleration method with a `hwaccel:` prefix (`hwaccel:videotoolbox`) |
| `AIDOT_DISABLE_HWACCEL=1` | Keep to software decoding |

## Environment overrides

Rarely needed, and off the supported path. These are variables in the Home
Assistant process environment, not options:

| Variable | Effect |
|---|---|
| `AIDOT_GO2RTC_API` | The API URL of a go2rtc to publish into (e.g. `http://<host>:1984`), instead of the one on port 1984. Home Assistant's bundled go2rtc is never published into. |
| `AIDOT_GO2RTC_RTSP_PORT` | The RTSP port of that server. Default 8554; a malformed value logs a warning and falls back to 8554. |
| `AIDOT_GO2RTC_MANAGED` | From **2.50.0**. `0`: never run the integration's own go2rtc (the live view's microphone button then plays nothing). `1`: publish into it even when a go2rtc answers on port 1984. Unset: publish into it only when none does. See [Installation](Installation#which-go2rtc-the-cameras-use). |
| `AIDOT_CARD_TALK=0` | From **2.50.0**. No microphone button on the cameras' live views, even with Home Assistant's two-way audio preview feature on. See [Two-way audio](Two-way-audio). |

See also: [Cameras overview](Cameras) for how cold-start, warm-hold and the
stream cap interact.
