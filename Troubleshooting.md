# Troubleshooting

Quick fixes for the most common problems. See also [Known limitations](Known-limitations)
and the [FAQ](FAQ).

## Setup fails on Home Assistant 2026.7: "Requirements for aidot not found"

If the log shows:

```
Setup failed for custom integration 'aidot': Requirements for aidot not found:
['python-aidot-cameras[webrtc]>=...'].
```

this is a **temporary upstream dependency conflict, not a fault of the
integration**, and it affects every `aiortc`-based WebRTC integration the same way.

**Why:** Home Assistant 2026.7 pins PyAV to `av==17`. The WebRTC engine the library
depends on, [`aiortc`](https://pypi.org/project/aiortc/), currently requires
`av<17` (true of every released aiortc, including the latest). Because HA forces
`av==17` when it installs the integration's requirements, and aiortc refuses
`av>=17`, the dependency set is unsatisfiable and HA reports it as "not found."
No release of this integration can override HA's pin.

**What to do:**

- **Stay on, or roll back to, Home Assistant 2026.6.x** (it pins `av 16`) — the
  integration installs and streams normally there. This is the immediate fix if
  you need cameras working now.
- **Or remain on 2026.7 and wait** for `aiortc` to add av-17 support. The
  integration's requirement will pick it up automatically once it's released, and
  a patch release will follow.

Tracking upstream: [aiortc/aiortc#1371](https://github.com/aiortc/aiortc/issues/1371).
(Confirm your version under **Settings → About**; 2026.6.x and earlier are unaffected.)

## Camera stream won't load in the browser

go2rtc must be running. Go to **Settings → Add-ons → go2rtc** and confirm it is
started. On Home Assistant OS and Container it ships pre-installed; if you run
**Core** or **Supervised** you may need to install it separately.

## Stream is slow / buffers like HLS instead of WebRTC

Live view is served over **go2rtc WebRTC** (sub-second) whenever go2rtc is
reachable; the integration registers each camera's local serve with go2rtc and
hands Home Assistant the go2rtc RTSP URL. If go2rtc is unavailable it falls back
to Home Assistant's HLS pipeline (higher latency) — so confirm go2rtc is running
(above).

Note: the **first view of an idle camera always has the handshake delay** (see
[Cameras](Cameras#connection-timing-cold-start)) before WebRTC takes over.

To force the HLS fallback (e.g. for debugging), set `AIDOT_GO2RTC=0` in the Home
Assistant process environment. `AIDOT_GO2RTC_API` overrides the go2rtc REST base
URL (default `http://127.0.0.1:1984`).

## "Camera must be streaming" error on PTZ, resolution change, or `aidot.talk`

Open the live camera card in the Home Assistant UI to establish the stream
session, then retry. PTZ, resolution, and audio all ride an active WebRTC
session.

## Clips in the Media Browser show blank or won't play

Recorded clips require an **active AiDot cloud storage subscription**. Check the
AiDot mobile app to confirm the camera's cloud plan is active. See
[Cloud recordings](Cloud-recordings).

## Motion events are not firing

1. Check that `switch.motion_detection` is **on** for the camera.
2. If it is on, cloud MQTT delivery can occasionally lag — wait up to ~30 s.
3. If events consistently never arrive, **reload** the integration from
   **Settings → Devices & Services → AiDot**.

## Authentication error / integration keeps reloading

Your AiDot credentials have likely expired or changed. Go to **Settings →
Devices & Services → AiDot → Reconfigure** and re-enter your credentials.

## LAN control is not attaching to cameras

Enable **Local camera control** in the integration options (**Settings → Devices
& Services → AiDot → Configure**). This only works for **mains-powered** cameras;
battery cameras are excluded by design. Changes take effect **after restarting**
Home Assistant. If cameras still don't attach, confirm they are on the **same
subnet** as the Home Assistant host.

## A camera in the AiDot app blocks Home Assistant (or vice versa)

Each camera serves **one live session at a time**. Close the live view in the
AiDot mobile app before streaming in Home Assistant. Snapshots and recorded clips
are unaffected.
