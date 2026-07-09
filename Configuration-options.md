# Configuration options

After the integration is set up, open **Settings → Devices & Services → AiDot →
Configure** to adjust its behaviour. **All options have sensible defaults and
most users never need to change them.**

| Option | Default | What it does |
|---|---|---|
| **Connection mode** | Relay (recommended) | How cameras connect. **Relay** keeps the cloud relay available and lets the connection pick the best path - what the official app does, so it works on every network: same-LAN, a separate camera VLAN, or remote/strict-NAT. **LAN-direct** skips the relay for a faster (~1 s vs ~3-4 s) start, but a camera that is *not* on the same network as Home Assistant can't connect - choose it only if all cameras share the HA LAN. |
| **Mains camera warm-hold (seconds)** | 300 | How long a mains-powered camera's live session is kept warm after the last viewer leaves, so re-opening it is instant instead of paying the full cold-start handshake. Default 5 min covers the common "glance, step away, glance again" pattern. `0` keeps it warm forever. Each warm camera holds a concurrent-stream slot and keeps decrypting, so keep the total within the stream cap (3). Battery cameras ignore this and warm on motion instead, to preserve battery. |
| **SDES camera audio** | On | Includes audio in SDES (battery) camera streams, matching the official app. On by default: the stream feeds the audio encoder a continuous silence base so audio from battery cameras plays smoothly. Turn off only if you don't want camera audio. |
| **Camera audio gain (dB)** | -8 | Volume trim for SDES camera audio. The camera microphone runs hot, so the default tames it. Raise toward `0` (or positive) if audio is too quiet; lower if it clips. |
| **SDES serve mode: push into go2rtc** | On | Publishes SDES (battery) camera streams into go2rtc instead of the legacy pull serve, which can jam under Home Assistant when go2rtc's pull races the camera's 25-70 s cold start. Push avoids that and is recommended. In push mode the session stays warm until stopped (there is no no-viewer idle release), so it's ideal for powered cameras; turn it off for battery-only SDES cameras if standby drain matters more than view latency. |
| **SDES fast connect** | On | Skips the livePlayResp/echo waits and goes straight to the video handshake, so SDES (battery) cameras start ~4.5 s sooner - matching the official app. The PTZ camera is excluded automatically (its handshake needs the slower path). If a live view ever drops to a snapshot on a specific camera, turn this off. |
| **SDES adaptive fast-with-fallback** | Off | Tries the fast SDES connect first and automatically falls back to the reliable relay path if it doesn't deliver video, so a fast connect is safe even for cameras not on the local network. A camera that fails the fast path is remembered and skips it next time. Off by default while its real-world reliability is measured - a fast failure adds ~40 s before the fallback. |
| **Local camera control** | Off | Routes camera *settings* writes (LED, motion detection, night vision, sensitivity, volume, PTZ tracking) over the LAN instead of the cloud, for eligible mains-powered cameras, with automatic cloud fallback. Does not affect video. Battery cameras are skipped automatically. Takes effect after a restart. |
| **Camera stream port base** | 18600 | Base local port used to serve camera streams to Home Assistant / go2rtc (each camera uses `base`..`base+399`). Change only if it conflicts with another service. |

## Choosing settings for your setup

- **All cameras on the same LAN as Home Assistant** → the default **Connection
  mode: Relay** works everywhere; switch to **LAN-direct** if you want the
  fastest on-LAN start.
- **A camera on another network / VLAN / behind strict NAT** → keep **Connection
  mode: Relay** (the default) so it connects reliably through the cloud relay.
- **You re-open the same mains camera often** → the default 300 s (5 min)
  **warm-hold** keeps it instant; raise it, or set `0` to keep it warm
  permanently (watch the 3-stream cap).
- **You have more than ~3 cameras** → keep warm-hold modest so warm sessions
  don't use up the concurrent-stream slots.
- **You want camera setting changes to stay on the LAN** → enable **Local camera
  control** (mains cameras only) and restart Home Assistant.

> The concurrent-stream cap is **3**. A "warm" camera counts against it, so a
> long warm-hold across several cameras can crowd out new streams.

See also: [Cameras overview](Cameras) for how cold-start, warm-hold and the
stream cap interact.
