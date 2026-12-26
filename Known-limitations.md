# Known limitations

- **There is no resolution control.** Cameras accept the stream-quality command,
  keep the value as a property the app reads for its label, and encode the same
  picture whichever setting is stored - measured across every setting the
  command defines and the extra one the AiDot app uses for Auto, within a
  stream and on fresh streams opened under each stored setting (2026-11-09). The select was removed in 2.11.9 rather than left
  reporting a setting with no effect; 2.12.0 clears the leftover entity. If the
  AiDot app's own switch looks like it works, see [Resolution](Resolution) - it
  changes its label, not the stream.
- **PTZ commands require an active stream.** The camera must be streaming for
  PTZ to reach it - open the live camera card first, then retry. Two-way audio
  does NOT: the `aidot.talk` service opens its own session when no live view is
  running, and reuses the live one when there is. Verified against a live
  install on 2026-08-11.
- **The live view's microphone button is experimental and has been measured
  with test tones and one recorded sentence only**. It needs Home Assistant
  2026.12 or newer with its **Two-way audio** preview feature on, Home
  Assistant opened over HTTPS, and the go2rtc program Home Assistant OS and
  Container ship; in several setups the button is shown and plays nothing.
  See [Two-way audio](Two-way-audio#the-live-views-microphone-button-experimental).
- **Cloud recordings require a subscription.** The Media Browser integration for
  recorded clips only works when the camera has an active AiDot cloud storage
  plan. Recordings on the camera's own SD card need no plan - see
  [On-device recordings](On-device-recordings).
- **On-device recordings play on the PTZ, L2 and M3 Pro only** (integration
  2.38.0 and later), and the first play of each is fetched off the card,
  taking about the clip's length, with the live view paused meanwhile (from
  2.54.0 it plays 10 to 20 seconds after you open it, while the rest arrives).
  Other models list them only. A night recording made at a low frame rate has no
  sound in its first 2 seconds and short gaps near its end (before 2.53.0 its
  sound stopped about a quarter of the way in).
- ~~**Some models never report their SD card contents.**~~ **Fixed in library
  1.0.0b34**, which the integration picks up automatically. This was ours, not the camera's. Cameras on the
  SDES transport send the listing as several fragments, and the integration
  parsed each fragment as though it were a whole reply - so the first was
  discarded and the rest read as noise, and the folder said the camera had not
  answered while the reply was sitting on the wire. The earlier measurement
  ("five requests, all unanswered") was accurate about what we received and wrong
  about why. An A001064 now returns its full listing.
- **Listing the SD card costs a camera connection.** 15-21 s on a mains camera,
  up to 70 s on battery, and it wakes the camera - so browsing the folder never
  refreshes it. The list is taken when a pre-warm opens a connection (the
  start-up warm-up, for one), or when you press the per-camera Refresh button. A battery camera is
  never pre-warmed, so only the button lists its card, unless the **List the SD
  card when a battery camera is viewed** option (2.44.0, off by default) is on;
  see [On-device recordings](On-device-recordings).
- **Off-LAN streaming uses STUN/TURN.** When Home Assistant and the camera are on
  different networks, media is relayed through the AiDot cloud TURN servers.
  Latency and reliability depend on the relay; LAN-direct is always preferable.
- **Battery cameras skip local control.** The optional LAN-direct discovery uses a
  UDP subnet sweep that battery cameras do not respond to, so they fall back to
  cloud-only control even when local control is enabled.
- **Motion event delivery can lag.** Motion is cloud-polled roughly every 30
  seconds, so an event can arrive up to ~30 seconds after the camera detects
  movement.
- **DTLS camera connections are retried automatically.** Connections to DTLS-mode
  cameras are probabilistic per attempt; the integration retries silently, so a
  brief delay before a stream loads is normal.
- **First view of an idle camera has a connection delay.** The proprietary
  handshake runs before video appears - the camera starts sending in about
  2.4-3.3 s on a mains standard model, 2.3-2.8 s on a mains SDES model, and
  3-6 s on a battery (L2) model. A warm view starts immediately. Once connected the stream is low-latency over go2rtc
  WebRTC; subsequent views, and motion-pre-warmed views of mains cameras
  (**Pre-connect on motion**, off by default from 2.38.0), are
  quicker. The mains
  warm-hold option keeps recently-viewed mains cameras warm. See
  [Cameras](Cameras).
- **A battery camera's wake time varies, and an occasional first view is slow.**
  Nearly all of a battery camera's first view is the camera waking; measured on
  one camera in one day it announced itself anywhere from 1 s to 33 s after the
  request. The view waits it out - showing Connecting and then Buffering -
  instead of failing, and gives up after about a minute if the camera really is
  unreachable. There is no setting that makes a sleeping camera wake faster,
  but from 2.41.0 `aidot.wake`, called about 45 s before a scheduled view or
  `camera.record`, has the camera awake when the view starts (see
  [Services](Services)). A camera whose weak Wi-Fi is behind repeated slow or
  failed views gets a repair issue from 2.44.0; see
  [Troubleshooting](Troubleshooting#a-repair-says-a-camera-has-a-weak-wi-fi-signal).
- **Recordings and HLS can fail on a COLD camera while the live view works.**
  They are different paths with very different budgets: the live view waits up
  to 75 s for the camera, but Home Assistant caps `camera.record` and HLS at
  10 s, and a camera that has to be woken and handshaked cannot always beat
  that. Warm, the same camera records fine. Open the camera's live view first,
  then record.

  Battery cameras are always cold, so they meet this most often. A **mains**
  camera meets it too if you have given it a warm-hold window (see
  [Configuration options](Configuration-options)): once that window expires the
  next view is a cold start like any other. Measured 2026-09-20 on a standard
  mains camera left idle past its window, the first two HLS opens failed and the
  third succeeded, while the live view was fine throughout. From **2.47.0**
  the default warm-hold is 30 s, so a mains camera nobody has watched for
  that long is cold too. A warm-hold of `0` keeps mains cameras warm and
  avoids this, at the cost of holding one of each camera's viewers around the
  clock (next item).

- **A camera serves a limited number of viewers at once (AiDot-app
  contention).** The limit is across every app and device, and a session Home
  Assistant holds is one of them. With all of them taken (the AiDot app, an
  Alexa screen) the camera refuses Home Assistant's stream as busy; a session
  Home Assistant holds with nobody watching can in turn keep the AiDot app or
  an Alexa screen (Fire TV, Echo Show) from connecting, which is why from
  **2.47.0** an unwatched mains camera is let go after 30 s by default.
  Recorded clips and snapshots are unaffected. From **2.51.0** a camera that
  stays busy gets a repair issue; see
  [Troubleshooting](Troubleshooting#a-repair-says-a-camera-is-busy-and-refuses-its-live-view).

- **`aidot.sleep` does not make a battery camera sleep sooner.** The cloud
  accepts the request, but measured on the A001513 the camera sleeps on its
  own about 28 s after its last keep-alive whether the sleep is sent or not.
  To save battery, wake the camera less often. See [Services](Services).

- **Firmware updates are reported, not installed.** The **Firmware** entity
  shows when the AiDot cloud has a newer version; install it from the AiDot
  app.

- **H.265 sessions take the slower path, and the default asks for H.264.** The
  cameras offer both codecs. A session that answers in H.265 is served through
  the ffmpeg path rather than published straight into go2rtc, and cannot feed
  the in-sync recording stream. Every camera is asked to stay on H.264 (always
  from 2.39.0; before that the **Pin camera video to H.264** option, on by
  default since 2.35.0), because H.265
  breaks players that use Media Source Extensions - the Home Assistant iOS app
  among them shows about one frame per keyframe. The PTZ model (A001064) still
  answers H.265 roughly one open in seven despite the pin; since library
  1.0.0rc42 (integration 2.33) such a session is abandoned and re-opened, up to
  twice. See [Troubleshooting](Troubleshooting).

- **Hardware video decoding may not make anything faster.** Where a machine has
  decoding hardware that genuinely works it is used, but plenty of machines
  either have none that ffmpeg can drive, or have some that is slower than
  simply decoding in software. Both cases are detected by measurement and fall
  back to software. Note also that live viewing and recording pass the video
  through without decoding it at all, so they are unaffected either way.
- **Lights, plugs and switches on a shared home may not be controllable.**
  These non-camera devices are controlled on the **local network only**, and
  that login belongs to the upstream integration this one is forked from. On
  the account that owns the devices it works normally. An account the home has
  merely been *shared with* can be refused that local login by the device
  itself; those entities then read as *unknown* and a command returns a clear
  error rather than pretending it was delivered. The devices still work from
  the AiDot app, and cameras are unaffected -- they do not use that path. This
  is upstream behaviour and is deliberately left alone rather than worked
  around.

  The same applies to **local camera control** ("Local camera control"): devices
  accept a local login only from the account that owns them, and refuse a
  shared-home member with a code that varies by model. Verified across ten
  devices in four model families - all ten accept the owning account and refuse
  a shared member:

  | Model | What the device answers |
  | --- | --- |
  | `LK.light.A001493` | 400 `not equal abort user id or password` |
  | `LK.light.A001497`, `LK.plug.A001535` | 4354 `fail` |
  | `LK.IPC.A000088` cameras | 4352 `fail` |

  The first is the honest message: it is the **user id** that does not match,
  not the password. Camera live view is unaffected either way - it is WebRTC
  signalled over cloud MQTT and does not use this path.
- **Sound detection is not reported by battery cameras.** They are asleep
  between views and answer nothing, so no sound-detection switches are created
  for them. This is deliberate: a row of switched-off detectors would claim a
  state the camera never reported. See
  [Supported devices](Supported-devices).
- **SD-card size sensors have no unit.** The camera reports bare numbers and
  does not say what they count, so they are shown exactly as reported rather
  than labelled bytes. See [Supported devices](Supported-devices).

- **WebRTC can fail for every camera when Home Assistant's `go2rtc:` `url:`
  points at the go2rtc the AiDot cameras publish into, if that go2rtc is 1.9.13
  or newer** (the go2rtc add-on, Frigate's, or a standalone one). Home
  Assistant's go2rtc client reads the whole stream list on every WebRTC offer
  and cannot read a stream a camera publishes into (the publisher has no source
  URL), so offers fail with a `Field "url"` / `Producer` traceback while an
  AiDot camera is publishing there. The WebRTC Camera integration's own go2rtc
  (1.9.9) is too old for Home Assistant, so pointing `url:` at it sends every
  camera to HLS instead. Installs without a `url:` line are not affected.
  The integration detects this and does not publish there: standard cameras
  are pulled instead, SDES cameras are not streamed, and Settings -> Repairs
  says so. To get every camera back on Home Assistant OS or Container: remove
  the `url:` line and restart. On Home Assistant Core, where `url:` is
  required: run a second go2rtc for the cameras and point `AIDOT_GO2RTC_API`
  at it.

- **SDES cameras do not stream through Home Assistant's built-in go2rtc.** The
  SDES models (the L2 battery cameras and the A001064 PTZ) can only publish
  their stream, and Home Assistant's built-in go2rtc cannot take a published
  stream, so the integration never publishes into it. From **2.50.0** this
  needs nothing installed on Home Assistant OS or Container: when no other
  go2rtc answers (the go2rtc add-on or the WebRTC Camera integration on port
  1984, or the one `AIDOT_GO2RTC_API` names), the integration runs a second,
  private go2rtc from the program Home Assistant ships, and these cameras
  publish into that. See
  [Installation](Installation#which-go2rtc-the-cameras-use).

  What is left of the limit is **Home Assistant Core with no go2rtc program**
  (or `AIDOT_GO2RTC_MANAGED=0`) and nothing on port 1984: there these cameras
  have no live view and open no session, and Settings -> Repairs shows *No
  go2rtc to publish SDES cameras into*; standard cameras still stream,
  pulled. Put a go2rtc on the `PATH`, or set `AIDOT_GO2RTC_API` to one you
  run, and restart.

- **The go2rtc the integration runs itself answers this machine only.** It
  listens on loopback, so Frigate, an NVR or VLC on another machine cannot
  read the cameras from it. Install the go2rtc add-on or the WebRTC Camera
  integration for that; see [What go2rtc exposes](What-go2rtc-exposes).
