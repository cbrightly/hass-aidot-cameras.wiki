# AiDot for Home Assistant

A Home Assistant custom integration for **AiDot / Leedarson** Wi-Fi **lights** and
**cameras**. This is a camera-capable fork of the upstream
[AiDot-Development-Team/hass-AiDot](https://github.com/AiDot-Development-Team/hass-AiDot)
(lights-only).

The integration is the Home Assistant front-end only - all device communication
lives in the [`python-aidot-cameras`](https://github.com/cbrightly/python-aidot-cameras)
library, which this integration installs automatically.

## What you get

- **Lights** - on/off, brightness, color (RGBW) and color-temperature.
- **Cameras**
  - Live **WebRTC** streaming (via go2rtc) and snapshots, LAN-direct when the
    camera is on the same network.
  - **Detection events** for automations (motion, person, vehicle, package,
    pet), a binary sensor per kind, and the picture of the last event.
  - **Two-way audio** - play a clip through the camera speaker with
    `aidot.talk`; from 2.49.0 each camera's speaker is also a media player
    (`tts.speak`, announcements), and from 2.50.0 the live view's microphone
    button talks through the camera (experimental).
  - Controls: motion detection, status LED, microphone, floodlight and when it
    comes on by itself, siren, night vision, motion sensitivity, speaker
    volume, and PTZ and auto-tracking on motorised models.
  - Diagnostics: a **Stream status** sensor that says why a card is blank, an
    **Online** sensor (2.48.0), and a **Firmware** entity that shows when the
    AiDot cloud has an update (install it from the AiDot app).
- **Languages** - the settings, entity names and repair messages are
  translated into German, Spanish, French, Italian, Dutch and Portuguese
  (2.44.0); Home Assistant picks by your language setting.

## Start here

| If you want to... | Go to |
|---|---|
| Install the integration | **[Installation](Installation)** |
| Tune behaviour (connection mode, warm-hold, local control) | **[Configuration options](Configuration-options)** |
| Know which devices work | **[Supported devices](Supported-devices)** |
| Understand camera streaming | **[Cameras overview](Cameras)** |
| Get the fastest live view on a dashboard | **[Dashboard cards](Dashboard-cards)** |
| Move a pan/tilt camera | **[PTZ control](PTZ-control)** |
| Talk through the camera | **[Two-way audio](Two-way-audio)** |
| Browse recorded clips in HA | **[Cloud recordings](Cloud-recordings)** / **[On-device recordings](On-device-recordings)** |
| Build automations | **[Automation examples](Automation-examples)** |
| Fix a problem | **[Troubleshooting](Troubleshooting)** / **[FAQ](FAQ)** |

## At a glance

- **Install via HACS** as a custom repository, then add the integration and sign
  in with your AiDot account. See [Installation](Installation).
- **Camera streaming needs ffmpeg and go2rtc.** Both ship with Home Assistant
  OS and Container, and from 2.50.0 nothing more needs installing there: the
  SDES cameras (L2 battery and the A001064 PTZ) need a go2rtc they can publish
  into, which Home Assistant's own is not, so the integration runs a second,
  private one from the same program when no other go2rtc is there. An install
  that has the go2rtc add-on or the WebRTC Camera integration is not changed.
  On Home Assistant Core with no go2rtc program these cameras get no live
  view. See [Installation](Installation#requirements).
- **Sensible defaults** - most users never change a configuration option.

> This integration is not affiliated with or endorsed by AiDot or Leedarson.
> It is community-maintained and provided as-is under the MIT license.
