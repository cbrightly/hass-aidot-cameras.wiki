# FAQ

**Is this the official AiDot integration?**
No. It is a community-maintained, camera-capable fork of the upstream
[AiDot-Development-Team/hass-AiDot](https://github.com/AiDot-Development-Team/hass-AiDot)
(which is lights-only). It is not affiliated with or endorsed by AiDot or
Leedarson.

**What's the difference between this fork and upstream?**
Upstream supports lights only. This fork adds full **camera** support - WebRTC
live streaming, motion/person events, two-way audio, PTZ, cloud-recording
playback, and the camera control entities.

**Do I need go2rtc?**
Yes, but on Home Assistant OS or Container there is nothing to install: both
ship the go2rtc program. SDES cameras (the L2 battery models and the A001064
PTZ) can only publish their stream, which Home Assistant's built-in go2rtc
cannot take. From **2.50.0** the integration starts a second, private go2rtc
of its own for them when no other one is there; before that they needed the
go2rtc add-on or the WebRTC Camera integration and were not streamed without
one. An install that has one of those is not changed: it is still used first.
On Home Assistant Core with no go2rtc program these cameras are not streamed,
and **Settings -> Repairs** says so. Lights need neither go2rtc nor ffmpeg.
See [Installation](Installation#requirements).

Registering a camera with a go2rtc other machines can reach (the add-on's, the
WebRTC Camera integration's) also makes it pullable as plain RTSP by anything
that can reach that go2rtc, with no Home Assistant login. The integration's
own go2rtc listens on loopback only and cannot be reached from another
machine. See [What go2rtc exposes](What-go2rtc-exposes).

**Do I still need the go2rtc add-on?**
Only to read the cameras from another machine: Frigate, an NVR or VLC. The
go2rtc the integration runs itself answers this machine only. If you have the
add-on or the WebRTC Camera integration, keep it; the cameras go on using it.

**Can I talk through a camera?**
Yes, three ways: the `aidot.talk` action plays a clip; from 2.49.0 each
camera's speaker is a media player, so `tts.speak` and Assist announcements
play through it; and from 2.50.0 the live view's microphone button speaks
through the camera (experimental, and it needs Home Assistant 2026.12 or
newer with its **Two-way audio** preview feature on). See
[Two-way audio](Two-way-audio).

**Why does the first view of a camera take so long?**
A cold (idle) camera runs a proprietary handshake before video appears. The
camera starts sending video in about 2.4-3.3 s on a mains standard model,
2.3-2.8 s on a mains SDES model (PTZ / spotlight), and 3-6 s on a battery model,
where nearly all of it is the camera waking. A warm view starts immediately.
What you see on a dashboard adds Home Assistant's own stream pipeline on top -
see [Cameras](Cameras#connection-timing-cold-start).

A battery camera's figure is almost all camera wake-up time, and it varies - an
occasional first view takes considerably longer than the range above. The view
waits it out rather than failing. See
[Cameras](Cameras#connection-timing-cold-start).

**Why can't Home Assistant connect while the AiDot app is open?**
A camera serves a **limited number of viewers at once**, across every app and
device, and a session Home Assistant holds is one of them. With all of them
taken (the AiDot app, an Alexa screen) the camera refuses one more as busy.
Close the live view in the app first. Snapshots and recorded clips are
unaffected. From **2.51.0** a camera that keeps refusing Home Assistant's
stream as busy says so under **Settings -> Repairs**; see
[Troubleshooting](Troubleshooting#a-repair-says-a-camera-is-busy-and-refuses-its-live-view).

It works the other way too. Until 2.47.0 Home Assistant held a session on
every mains camera around the clock, which could keep the AiDot app or an
Alexa screen (Fire TV, Echo Show) from connecting. From **2.47.0** an
unwatched mains camera is let go 30 s after its last viewer leaves; see
**Mains camera warm-hold** in [Configuration options](Configuration-options).

**Where did the HD/SD toggle go?**
Removed in 2.11.9. Cameras accept the command and report the new value back, but
the video is identical either way - same 1280x720, same bitrate - so the control
was reporting a setting that changed nothing. 2.12.0 clears the leftover
`select.<camera>_resolution` entity when you upgrade. See
[Resolution](Resolution).

**I still see an unavailable `select.<camera>_resolution`.**
Upgrade to 2.12.0 and reload the integration once; the cleanup runs at setup.

**My PTZ buttons / battery sensor are missing.**
Some entities are **disabled by default** (PTZ buttons,
`sensor.sd_card_status`, and from 2.44.0 the Person / Vehicle / Package / Pet
detected sensors and Last connect time). Enable them from the device page. The
Battery sensor is on by default from 2.39.0; one an earlier release created
disabled stays disabled until you enable it. See
[Supported devices](Supported-devices#camera-entities).

**The camera card is blank. How do I tell why?**
From 2.44.0, look at the camera's **Stream status** sensor on its device page:
it says whether the camera is being woken, connecting, waiting to retry,
dormant, switched off or idle, and why the last session ended. See
[Troubleshooting](Troubleshooting#a-camera-card-is-blank-and-nothing-says-why).

**Can I update a camera's firmware from Home Assistant?**
No. From 2.44.0 the **Firmware** entity shows the installed version and whether
the AiDot cloud has a newer one on offer, but it has no install button;
install the update from the AiDot app.

**Is the integration available in my language?**
From 2.44.0 it is translated into German, Spanish, French, Italian, Dutch and
Portuguese as well as English: the setup and options pages, entity names and
states, service errors and Repairs issues. Home Assistant picks by your
language setting. Service names and descriptions in the Actions UI, the media
browser folder titles, the default notification wording and the clip page are
still English only.

**Why don't I see recorded clips in the Media panel?**
Cloud recordings require an **active AiDot cloud storage subscription** on the
camera. See [Cloud recordings](Cloud-recordings).

**Can I use a device that isn't in the supported list?**
Most likely yes - the list reflects only what's been explicitly confirmed. If a
device works (or doesn't), please
[open an issue](https://github.com/cbrightly/hass-aidot-cameras/issues) so the
list can be updated.

**Where do I report a bug or request a feature?**
On the [issue tracker](https://github.com/cbrightly/hass-aidot-cameras/issues).
