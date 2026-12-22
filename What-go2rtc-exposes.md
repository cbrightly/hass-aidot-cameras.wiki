# What go2rtc exposes

The integration registers each camera with go2rtc so Home Assistant can serve a
fast WebRTC live view. That is what makes the camera reachable outside Home
Assistant too, and this page says exactly how far.

## There is no RTSP URL for the camera itself

These cameras do not run an RTSP server, so there is no
`rtsp://user:pass@camera:554/stream` for them the way there is for a generic IP
camera. They hand out media over WebRTC after a cloud handshake - which is the
reason this integration exists at all.

What you *can* point other software at is **go2rtc**, which re-serves what the
integration has already decrypted.

## The stream name

Each camera becomes a go2rtc stream called `aidot_` plus the first twelve
characters of its device id:

```
rtsp://<host running go2rtc>:8554/aidot_<id12>
```

Read the exact list from go2rtc itself at `/api/streams`.

## It needs a go2rtc other machines can reach

That URL works against the **go2rtc** add-on, the **WebRTC Camera**
integration's go2rtc, or one named by `AIDOT_GO2RTC_API`.

From **2.50.0**, an install with none of those has the cameras on a go2rtc the
integration runs itself (see
[Installation](Installation#which-go2rtc-the-cameras-use)). That server
listens on loopback only, so it cannot be reached from another machine: to
read the cameras from Frigate, an NVR or VLC, keep or install the go2rtc
add-on or the WebRTC Camera integration.

Other programs on the same machine cannot use the integration's own server
either. Its API asks for a user name and password that the integration makes
up at each start, serves only the two paths the integration calls, and takes
no stream that runs a program; its files are under the configuration directory
(`.cache/aidot/`). go2rtc 1.9.14, 1.9.15 and 1.10.0 enforce those settings. A
go2rtc ignores settings it does not know, so after each start the integration
tests the lock; one that does not hold is stopped again, said once in the log,
and not used.

## What you can do with it

Point **Frigate**, an NVR, or a player such as VLC straight at that URL. You
get the camera without a second cloud connection or a second session on the
camera: a camera serves a limited number of viewers at once, and everything
pulling from go2rtc shares the one session the integration already holds.

## It has no password until you give it one

By default go2rtc serves that URL to anyone who can reach it. Measured on a
live install: from a different machine on the same network, with no credentials
at all, `/api/streams` answered and every camera pulled.

go2rtc can require credentials. In `go2rtc.yaml`:

```yaml
rtsp:
  listen: ":8554"
  username: "someone"
  password: "something-long"
api:
  listen: ":1984"
  username: "someone"
  password: "something-long"
```

and the URL then takes the form you would expect:

```
rtsp://someone:something-long@<host>:8554/aidot_<id12>
```

Verified against go2rtc 1.9.14 (the version Home Assistant 2026.9 and 2026.10
ship; later versions were not re-checked for this). With a live publisher on
the stream, from another machine:

| Request | Result |
| --- | --- |
| no credentials | `401 Unauthorized` |
| correct credentials | `200 OK` |
| wrong credentials | `401 Unauthorized` |

**One trap worth knowing.** go2rtc exempts loopback from that check. Run the
same unauthenticated request *on the machine go2rtc runs on* and it succeeds,
whether or not you have set a password - so a check from there tells you
nothing. Test from a different machine.

## The rest of the exposure

- **How far it reaches is go2rtc's setting, not this integration's.** go2rtc
  binds its RTSP port on all interfaces unless configured otherwise, and Home
  Assistant's bundled go2rtc and a standalone one differ. If you would rather
  not use credentials, bind it to loopback or firewall the port.
- **A stream carries media only while the camera has a live session.** That
  is while something reads it and for the **Mains camera warm-hold** window
  after (30 s by default from **2.47.0**). Frigate or an NVR pulling from
  go2rtc counts as a viewer, so it keeps the camera streaming for as long as
  it reads. With a warm-hold of `0` (the default before 2.47.0, and still what
  an install that saved it has) a mains camera holds a session continuously,
  so its stream is pullable around the clock. Battery cameras are only live on
  demand.
- **Nothing on a go2rtc other machines can reach takes a microphone.** The
  live view's microphone button (2.50.0, see [Two-way audio](Two-way-audio))
  needs a stream source that takes audio, and whoever can open a stream that
  has it can speak through the camera. That source is only ever put on the
  integration's own, loopback-only go2rtc; the add-on's or the WebRTC Camera
  integration's server, and whatever else reads it, sees no change.
- **The integration's own serve is loopback only.** It listens on `127.0.0.1`,
  and the underlying library warns if decrypted media is ever served on an
  address that is not loopback. go2rtc is the part that reaches the network.

## Is this new?

No. Registering the camera with go2rtc is how the WebRTC live view has always
worked here, whichever streaming mode is in use - it predates the
[direct publish](Configuration-options) option. It had simply never been
documented, which is the only thing that changed.
