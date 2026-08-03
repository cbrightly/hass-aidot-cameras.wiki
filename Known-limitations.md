# Known limitations

- **Resolution select is a no-op on some models.** The M3 Pro (A000088) and other
  fixed-resolution cameras stream a single resolution (720p on the M3 Pro)
  regardless of the HD/SD setting. The control exists for parity with the AiDot
  app and works as expected on multi-resolution models. See [Resolution](Resolution).
- **PTZ commands, resolution changes, and two-way audio require an active
  stream.** The camera must be streaming for these to reach it — open the live
  camera card first, then retry.
- **Cloud recordings require a subscription.** The Media Browser integration for
  recorded clips only works when the camera has an active AiDot cloud storage
  plan.
- **Off-LAN streaming uses STUN/TURN.** When Home Assistant and the camera are on
  different networks, media is relayed through the AiDot cloud TURN servers.
  Latency and reliability depend on the relay; LAN-direct is always preferable.
- **Battery cameras skip local control.** The optional LAN-direct discovery uses a
  UDP subnet sweep that battery cameras do not respond to, so they fall back to
  cloud-only control even when local control is enabled.
- **Motion event delivery can lag.** Motion is cloud-polled roughly every 30
  seconds, so an event can arrive up to ~30 seconds after the camera detects
  movement.
- **DTLS camera connections are retried automatically.** Connections to DTLS-mode
  cameras are probabilistic per attempt; the integration retries silently, so a
  brief delay before a stream loads is normal.
- **First view of an idle camera has a connection delay.** The proprietary
  handshake runs before video appears — measured at 1.4–6.7 s for mains cameras,
  0.9–2.1 s for SDES models, and around 9 s for battery (L2) models from idle.
  Once connected the stream is low-latency over go2rtc WebRTC; subsequent and
  motion-pre-warmed views are quicker. The mains warm-hold option keeps
  recently-viewed mains cameras warm. See
  [Cameras](Cameras).
- **One live viewer per camera (AiDot-app contention).** Each camera serves a
  single live session at a time; the AiDot app and Home Assistant cannot both
  hold the live view. Recorded clips and snapshots are unaffected.
