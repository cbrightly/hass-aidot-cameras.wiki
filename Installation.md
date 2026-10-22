# Installation

## Install via HACS

1. In HACS -> the three-dot menu (top-right) -> **Custom repositories**, add
   `https://github.com/cbrightly/hass-aidot-cameras` with type/category
 **Integration**.
2. Search for **AiDot Cameras**, open it, **Download**, then **restart Home
   Assistant**.
3. Go to **Settings -> Devices & Services -> Add Integration -> AiDot Cameras**
   and sign in with your AiDot account (the same credentials you use in the
   AiDot mobile app).

Your devices are discovered automatically after sign-in.

## Requirements

The integration depends on `python-aidot-cameras[webrtc]`, which Home Assistant
installs automatically from the integration's manifest. For **camera streaming**
you additionally need:

| Component | Why | Where it comes from |
|---|---|---|
| **ffmpeg** | Transcoding for snapshots, cloud-recording playback, and two-way audio | Ships with Home Assistant OS / Container |
| **go2rtc** | Sub-second WebRTC browser playback | Home Assistant's built-in go2rtc for standard cameras; a separate go2rtc for SDES cameras (below) |

**Which go2rtc:**

- **Standard (DTLS) cameras** (the M3 Pro family) stream through Home
  Assistant's built-in go2rtc, or through a separate one if you have it.
  Without any go2rtc they fall back to **HLS**, which has higher latency.
- **SDES cameras** (the L2 battery models and the A001064 PTZ) can only
  publish their stream, and Home Assistant's built-in go2rtc cannot take a
  published stream. They need a separate go2rtc: the **go2rtc** add-on or the
  **WebRTC Camera** integration answering on `127.0.0.1:1984`, or, on Home
  Assistant **Core**, a go2rtc you run yourself named by `AIDOT_GO2RTC_API`.
  Without one they are not streamed at all, and **Settings -> Repairs** says
  so.

> Lights work without ffmpeg or go2rtc - those are camera-only requirements.

## Updating

Update through HACS as you would any custom integration, then restart Home
Assistant. The bundled `python-aidot-cameras` library is upgraded automatically
when its pinned version changes.

## Next steps

- [Configuration options](Configuration-options) - tune behaviour after setup.
- [Supported devices](Supported-devices) - confirm your model and its entities.
- [Troubleshooting](Troubleshooting) - if something doesn't appear or stream.
