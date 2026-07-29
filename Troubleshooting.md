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
As of library **0.10.3**, aiortc is vendored with the PyAV ceiling widened —
aiortc runs unchanged on av 17 — so the integration installs normally on HA
2026.7. **No HA downgrade needed.**

**If you still see it:** update the AiDot integration in HACS and restart Home
Assistant. If HACS shows no update, the fix rides the library floor (currently
`>=0.12.14`); restarting HA re-resolves the requirement and pulls it. Confirm your
HA version under **Settings → About**.

## Camera stream won't load in the browser

go2rtc must be running. Go to **Settings → Add-ons → go2rtc** and confirm it is
started. On Home Assistant OS and Container it ships pre-installed; if you run
**Core** or **Supervised** you may need to install it separately.

## Camera connects but the picture stays blank (no video)

**Mains (A000088 / M3 Pro) cameras:** a bug fixed in **2.9.14** (library
0.12.14) made every DTLS camera go dark whenever a positive warm-hold window
was configured - the serve was torn down and respawned forever. If a mains
camera shows a blank picture, update to 2.9.14 or later first.

**SDES cameras on isolated networks:** some SDES cameras — the battery **L2** models and the **PTZ (A001064)** — finish
the connection handshake but never send video, so the view times out on a blank
picture. This is **NO_MEDIA**: the camera's encrypted media can't get back to
Home Assistant, almost always because the camera can't reach HA directly and its
media isn't traversing the cloud relay — common when the camera sits on a
separate VLAN or behind AP/client isolation.

- If the camera **shares the Home Assistant LAN**, set **Connection mode** to
  **LAN-direct** (Settings → Devices & Services → AiDot → Configure) to bypass
  the relay.
- If it **can't** share the LAN, this is a camera/network limitation rather than
  an integration bug — the relay path simply isn't carrying the media.

The repeated `ffmpeg SDES stderr` warnings this wrote to the log on every retry
are quieted as of **2.8.9** (they now log at debug); a genuine ffmpeg error still
warns.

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
2. Motion is cloud-**polled** (~30 s), not pushed, so a new event can take up to
   ~30 s to appear — this is normal.
3. **Update to 2.8.5 or later.** Earlier versions reloaded the integration on
   every account-token refresh, which re-primed the motion poll and dropped any
   event that landed just after — so motion (and occupancy) could look stuck.
4. If events consistently never arrive, **reload** the integration: the
   **Reload** button on the AiDot device, the entry's `...` menu, or **Settings →
   Devices & Services → AiDot**.

## Authentication error / integration keeps reloading

**As of 2.8.5** the integration no longer reloads itself on every account-token
refresh — that self-reload was the usual cause of "keeps reloading" and of
motion/occupancy dropping out, so update to the latest first.

If it still reloads, your AiDot credentials have likely expired or changed: go to
**Settings → Devices & Services → AiDot → Reconfigure** and re-enter them. To
reload on demand, use the **Reload** button on the AiDot device or the entry's
`...` menu.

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
