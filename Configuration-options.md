# Configuration options

After the integration is set up, open **Settings -> Devices & Services -> AiDot ->
Configure** to adjust its behaviour. **All options have sensible defaults and
most users never need to change them.**

| Option | Default | What it does |
|---|---|---|
| **Connection mode** | Relay (recommended) | How cameras connect. **Relay** keeps the cloud relay available and lets the connection pick the best path - what the official app does, so it works on every network: same-LAN, a separate camera VLAN, or remote/strict-NAT. **LAN-direct** skips the relay for a faster (~1 s vs ~3-4 s) start, but a camera that is *not* on the same network as Home Assistant can't connect - choose it only if all cameras share the HA LAN. |
| **Mains camera warm-hold (seconds)** | 0 (always warm) | How long a mains-powered camera's live session is kept warm after the last viewer leaves, so re-opening it is instant instead of paying the full cold-start handshake. The default `0` keeps it warm forever - views are instant around the clock. Set a positive window (for example `300` = 5 min) to let unwatched cameras go dormant; a dormant camera reconnects on view in roughly 15-22 s. Each warm camera keeps decrypting, which costs host CPU. Battery cameras ignore this and warm on motion instead, to preserve battery. |
| **Warm camera sessions at startup** | On | Opens a session on every mains camera in the background at startup (staggered so the handshakes don't collide), so the first view after a restart is instant instead of paying the 15-20 s cold start. Battery cameras are excluded. |
| **SDES camera audio** | On | Includes audio in SDES (battery) camera streams, matching the official app. On by default: the stream feeds the audio encoder a continuous silence base so audio from battery cameras plays smoothly. Turn off only if you don't want camera audio. |
| **Camera audio gain (dB)** | -8 | Volume trim for SDES camera audio. The camera microphone runs hot, so the default tames it. Raise toward `0` (or positive) if audio is too quiet; lower if it clips. |
| **SDES serve mode: push into go2rtc** | On | Publishes SDES (battery) camera streams into go2rtc instead of the legacy pull serve, which can jam under Home Assistant when go2rtc's pull races the camera's cold start. Push avoids that and is recommended - **including for battery cameras**. Leave it on. |
| **SDES fast connect** | On | Skips the livePlayResp/echo waits and goes straight to the video handshake, so SDES (battery) cameras start ~4.5 s sooner - matching the official app. The PTZ camera is excluded automatically (its handshake needs the slower path). If a live view ever drops to a snapshot on a specific camera, turn this off. |
| **SDES adaptive fast-with-fallback** | Off | Tries the fast SDES connect first and automatically falls back to the reliable relay path if it doesn't deliver video, so a fast connect is safe even for cameras not on the local network. A camera that fails the fast path is remembered and skips it next time. Off by default while its real-world reliability is measured - a fast failure adds ~40 s before the fallback. |
| **Local camera control** | Off | Routes camera *settings* writes (LED, motion detection, night vision, sensitivity, volume, PTZ tracking) over the LAN instead of the cloud, for eligible mains-powered cameras, with automatic cloud fallback. Does not affect video. Battery cameras are skipped automatically. Takes effect after a restart. |
| **Camera stream port base** | 18600 | Base local port used to serve camera streams to Home Assistant / go2rtc (each camera uses `base`..`base+399`). Change only if it conflicts with another service. |

## Choosing settings for your setup

- **All cameras on the same LAN as Home Assistant** -> the default **Connection
  mode: Relay** works everywhere; switch to **LAN-direct** if you want the
  fastest on-LAN start.
- **A camera on another network / VLAN / behind strict NAT** -> keep **Connection
  mode: Relay** (the default) so it connects reliably through the cloud relay.
- **You want mains cameras instant at all times** -> keep the default
 **warm-hold** of `0` (always warm).
- **You prefer unwatched cameras to rest** -> set a positive warm-hold (for
  example `300`) and they go dormant after that window, reconnecting on view.
- **You run many cameras on a lean host** -> each warm camera keeps
  decrypting, so consider a positive warm-hold to shed idle CPU load.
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

See also: [Cameras overview](Cameras) for how cold-start, warm-hold and the
stream cap interact.
