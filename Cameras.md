# Cameras overview

This page explains how camera streaming works so the timing and limitations make
sense. For specific topics see [PTZ control](PTZ-control),
[Two-way audio](Two-way-audio), [Resolution](Resolution), and
[Cloud recordings](Cloud-recordings).

## How live streaming works

When go2rtc is reachable, live view is served over **go2rtc WebRTC**, which is
sub-second once connected. The integration registers each camera's local serve
with go2rtc and hands Home Assistant the go2rtc RTSP URL. If go2rtc is
unavailable, it falls back to Home Assistant's **HLS** pipeline (higher latency).

Media flows **LAN-direct** when the camera is on the same network as Home
Assistant. When they are on different networks, media is relayed through the
AiDot cloud **STUN/TURN** servers — latency and reliability then depend on the
relay, so LAN-direct is always preferable.

## Connection timing (cold start)

Opening a **cold** (idle) camera runs the proprietary handshake before any video
appears:

| Camera type | First-view delay |
|---|---|
| Mains-powered | ~15–21 s |
| Battery (L2) models | ~25–70 s |

Once connected, the WebRTC stream is sub-second. **Subsequent views — and views
pre-warmed by a recent motion event — are near-instant.**

### Keeping cameras warm

- **Mains cameras**: the **warm-hold** option (default `0` = always warm) keeps
  the session alive so opening the camera is always instant. Set a positive
  window in [Configuration options](Configuration-options) to let unwatched
  cameras go dormant instead.
- **Battery cameras**: warm-hold is ignored to preserve battery; they instead
  warm up on **motion**, so a stream opened shortly after a motion event
  connects quickly.

## The stream cap

The concurrent-stream cap sizes itself to your camera count automatically, so
every camera - warm or cold - can stream at once. Set the
`AIDOT_MAX_CONCURRENT_STREAMS` environment variable to impose a hard ceiling;
warm cameras count against it while held. The practical limit on a small host
is CPU: each live mains camera decrypts its stream in-process.

## One live viewer per camera (app contention)

Each camera serves a **single live session at a time**. If the AiDot mobile app
has the camera's live view open, Home Assistant cannot connect (and vice versa).
Close the live view in the app before streaming in Home Assistant. **Recorded
clips and snapshots are unaffected.**

## DTLS retries

Connections to DTLS-mode cameras are probabilistic per attempt; the integration
retries silently, so a brief delay before a stream loads is normal.

## Commands that need an active stream

PTZ moves, resolution changes, and two-way audio all ride the **active stream
session** — the camera must be streaming for them to reach it. Open the live view
first, then issue the command. See the linked pages for each.
