# What go2rtc exposes

The integration registers each camera with go2rtc so Home Assistant can serve a
fast WebRTC live view. That is what makes the camera reachable outside Home
Assistant too, and this page says exactly how far.

## The stream name

Each camera becomes a go2rtc stream called `aidot_` plus the first twelve
characters of its device id:

```
rtsp://<host running go2rtc>:8554/aidot_<id12>
```

You can read the exact list from go2rtc itself at `/api/streams`.

## What you can do with it

Point **Frigate**, an NVR, or a player such as VLC straight at that RTSP URL.
It costs the camera nothing extra: these cameras serve a single live viewer at
a time, and everything pulling from go2rtc shares the one session the
integration already holds. A second direct connection to the camera would not.

## What it means for access

**go2rtc does not ask for a Home Assistant login.** Anyone who can reach its
RTSP or API port can list the streams and watch any camera on them. Verified on
a live install: from a different machine on the same network, with no
credentials at all, the API answered and every camera pulled.

Three things follow:

- **The reach is go2rtc's setting, not this integration's.** go2rtc binds its
  RTSP port on all interfaces unless configured otherwise, and Home
  Assistant's bundled go2rtc and a standalone one differ. If your network is
  not one you would hand a camera feed to, restrict go2rtc: bind it to
  loopback, firewall the port, or enable its own authentication.
- **A stream carries media only while the camera has a live session.** With the
  default **Mains camera warm-hold** of `0` (always warm) a mains camera holds
  one continuously, so its stream is pullable around the clock. Give it a
  positive warm-hold, and it carries media while someone is watching plus that
  window afterwards. Battery cameras are only live on demand.
- **The integration's own serve is loopback only.** It listens on `127.0.0.1`,
  and the underlying library warns if decrypted media is ever served on an
  address that is not loopback. go2rtc is the part that reaches the network.

## Is this new?

No. Registering the camera with go2rtc is how the WebRTC live view has always
worked here, whichever streaming mode is in use - it predates the
[direct publish](Configuration-options) option. It had simply never been
documented, which is the only thing that changed.
