# Configuration options

After the integration is set up, open **Settings → Devices & Services → AiDot →
Configure** to adjust its behaviour. **All options have sensible defaults and
most users never need to change them.**

| Option | Default | What it does |
|---|---|---|
| **Fast connect (LAN-direct)** | On | Skips the relay/handshake waits so a camera on the local network starts in ~1 s instead of ~5 s. Turn off only if a camera is reachable from the Home Assistant host solely over the internet or through strict NAT (this mode uses no TURN relay). |
| **Mains camera warm-hold (seconds)** | 120 | How long a mains-powered camera's live session is kept warm after the last viewer leaves, so re-opening it is instant instead of paying the full cold-start handshake. `0` keeps it warm forever. Each warm camera holds a concurrent-stream slot and keeps decrypting, so keep the total within the stream cap (3). Battery cameras ignore this and warm on motion instead, to preserve battery. |
| **SDES camera audio (experimental)** | Off | Includes audio in SDES camera streams (PCMA transcoded to AAC). Off by default because battery and weak-signal cameras send audio too sparsely, which stalls the stream. Enable only for mains-powered cameras with a reliable connection. |
| **SDES fast connect (faster signaling)** | On | Matches the app (never waits for livePlayResp): SDES/battery cameras start ~4.5 s sooner. PTZ (A001064) auto-excluded. Turn off for a specific camera if its live view ever drops to a snapshot. |
| **Local camera control** | Off | Routes camera *settings* writes (LED, motion detection, night vision, sensitivity, volume, PTZ tracking) over the LAN instead of the cloud, for eligible mains-powered cameras, with automatic cloud fallback. Does not affect video. Battery cameras are skipped automatically. Takes effect after a restart. |
| **Camera stream port base** | 18600 | Base local port used to serve camera streams to Home Assistant / go2rtc (each camera uses `base`..`base+399`). Change only if it conflicts with another service. |

## Choosing settings for your setup

- **All cameras on the same LAN as Home Assistant** → leave **Fast connect** on
  (the default).
- **A camera reachable only over the internet / strict NAT** → turn **Fast
  connect** off for reliable relayed connections.
- **You re-open the same mains camera often** → the default 120 s **warm-hold**
  keeps it instant; raise it, or set `0` to keep it warm permanently (watch the
  3-stream cap).
- **You have more than ~3 cameras** → keep warm-hold modest so warm sessions
  don't use up the concurrent-stream slots.
- **You want camera setting changes to stay on the LAN** → enable **Local camera
  control** (mains cameras only) and restart Home Assistant.

> The concurrent-stream cap is **3**. A "warm" camera counts against it, so a
> long warm-hold across several cameras can crowd out new streams.

See also: [Cameras overview](Cameras) for how cold-start, warm-hold and the
stream cap interact.
