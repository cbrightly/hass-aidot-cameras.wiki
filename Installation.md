# Installation

## Install via HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=cbrightly&repository=hass-aidot-cameras&category=integration)
[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=aidot)

The first button adds this repository to HACS as a custom repository; the
second starts adding the integration once it is installed and Home Assistant
has restarted. Or do both by hand:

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

Home Assistant **2026.2.3** or newer. The integration depends on
`python-aidot-cameras[webrtc]`, which Home Assistant installs automatically
from the integration's manifest. For **camera streaming** you additionally
need:

| Component | Why | Where it comes from |
|---|---|---|
| **ffmpeg** | Transcoding for snapshots, cloud-recording playback, and two-way audio | Ships with Home Assistant OS / Container |
| **go2rtc** | Sub-second WebRTC browser playback | Ships with Home Assistant OS / Container; from **2.50.0** nothing more needs installing there (below) |

> Lights work without ffmpeg or go2rtc - those are camera-only requirements.

### Which go2rtc the cameras use

Each camera's video and audio go straight into a go2rtc (direct publish, the
default). The battery and PTZ cameras (SDES: the L2 battery models and the
A001064 PTZ) can only publish their stream, and Home Assistant's built-in
go2rtc cannot take a published stream, so they need another go2rtc to publish
into. Which one is used depends on what is installed:

1. **`AIDOT_GO2RTC_API`** names a go2rtc to publish into. It comes first.
2. **A go2rtc answering on port 1984** (the **go2rtc** add-on or the **WebRTC
   Camera** integration) is published into.
3. **Otherwise, from 2.50.0, the integration runs its own.** It starts the
   go2rtc program Home Assistant OS and Container already ship (nothing is
   downloaded) as a second, private server that listens on this machine's
   loopback only, on two free ports. The cameras publish into it and Home
   Assistant's go2rtc pulls each camera from it. It is started once Home
   Assistant is running, restarted if it exits, and stopped with Home
   Assistant.

Home Assistant's built-in go2rtc is never published into. The log line
`go2rtc: publishing to ...` says which of the three is in use.

So on a stock Home Assistant OS or Container, battery and PTZ cameras get a
live view with no go2rtc add-on. Before 2.50.0 they had none there, and a
repair said so.

**An install that has a go2rtc on port 1984 is not changed.** That server is
still used first, and after a restart the integration waits five minutes for
it before starting its own, so an add-on that is slow to come up does not lose
the cameras. If one appears on port 1984 while the integration's own is in
use, the cameras move to it at the next restart of Home Assistant. On the
first start after the update to 2.50.0 the integration does not yet know which
kind of install it is on and waits about a minute, once, from when Home
Assistant has started; a battery or PTZ camera viewed in that minute says in
the log that it is waiting.

**The integration's own server answers this machine only.** To read the
cameras from Frigate, an NVR or VLC, keep or install the go2rtc add-on or the
WebRTC Camera integration; see [What go2rtc exposes](What-go2rtc-exposes).

**Home Assistant Core** has no go2rtc program unless you install one. With
none on the `PATH` and nothing on port 1984, standard (DTLS) cameras (the M3
Pro family) keep a local serve that Home Assistant pulls, the battery and PTZ
cameras get no live view and open no session, and **Settings -> Repairs**
shows *No go2rtc to publish SDES cameras into*. Put a go2rtc on the `PATH`, or
set `AIDOT_GO2RTC_API` to one you run.

`AIDOT_GO2RTC_MANAGED=0` in Home Assistant's environment switches the
integration's own go2rtc off; see
[Configuration options](Configuration-options#environment-overrides).

## Updating

Update through HACS as you would any custom integration, then restart Home
Assistant. The bundled `python-aidot-cameras` library is upgraded automatically
when its pinned version changes.

## Next steps

- [Configuration options](Configuration-options) - tune behaviour after setup.
- [Supported devices](Supported-devices) - confirm your model and its entities.
- [Troubleshooting](Troubleshooting) - if something doesn't appear or stream.
