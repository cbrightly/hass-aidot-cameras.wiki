# Services reference

The integration registers six camera services. All target an `aidot` camera
entity. `aidot.ptz` requires the camera to be **streaming** - open the live
view first. `aidot.talk` does not: it reuses the live session when one is open
and otherwise opens its own temporary session and closes it afterwards.

## `aidot.talk` - two-way audio

Play an audio clip through a camera's speaker (push-to-talk / announce).

| Field | Required | Default | Description |
|---|---|---|---|
| `media` | yes | - | A media-source id or `http(s)` URL pointing to an audio file. |
| `max_seconds` | no | 30 | Maximum talk duration (1-300 s). |

```yaml
service: aidot.talk
target:
  entity_id: camera.front_door
data:
  media: "media-source://media_source/local/doorbell.mp3"
  max_seconds: 30
```

See [Two-way audio](Two-way-audio) for details and supported formats.

## `aidot.ptz` - pan / tilt / zoom

Move a PTZ camera. The service accepts every direction; which ones the camera
acts on depends on what it advertises - the reference model (A001064)
advertises pan only, so `left`, `right` and `stop` are the ones that move it.

| Field | Required | Default | Description |
|---|---|---|---|
| `direction` | yes | - | One of `up`, `down`, `left`, `right`, `left_up`, `left_down`, `right_up`, `right_down`, `zoom_in`, `zoom_out`, `stop`. Tilt and zoom only move a camera that advertises them. |
| `speed` | no | 4 | Movement speed, 1 (slow) - 8 (fast). |

```yaml
service: aidot.ptz
target:
  entity_id: camera.outdoor_ptz
data:
  direction: left
  speed: 4
```

Use `direction: stop` to halt continuous motion. See [PTZ control](PTZ-control)
for the button-entity alternative and a Picture Elements overlay.

## `aidot.stop_sd_playback` - stop fetching a card recording

Playing a recording off the camera's SD card fetches it first, which holds the
camera's only video stream for about the clip's length (2 minutes at most). This
ends the fetch early and frees the camera for the live view, which is started
again if it was running before (mains cameras only). What was fetched so far is
played; a play after 10 minutes fetches the whole recording again. The call
fails with "No SD card recording is being fetched on this camera" when there is
nothing to stop. Needs integration 2.38.0b1 or later.

```yaml
service: aidot.stop_sd_playback
target:
  entity_id: camera.outdoor_ptz
```

See [On-device recordings](On-device-recordings).

## `aidot.wake` - wake a battery camera ahead of a view

A battery camera sleeps between views and can take 40 seconds or more to wake
and send its first picture; a 60-second `camera.record` scheduled on a
sleeping camera spends most of its window waiting. `aidot.wake` sends the wake
request the AiDot app sends when its live view opens, and then keeps the camera
awake with the keep-alive renewals the app sends, for `hold` seconds or until a
view opens, whichever comes first (the wake alone would let the camera sleep
again about 25 seconds later). Call it about 45 seconds before the recording.
Refused on a mains camera, which never sleeps. Needs integration 2.41.0 or
later.

| Field | Required | Default | Description |
|---|---|---|---|
| `hold` | no | 60 | Seconds to keep the camera awake after the wake, until a view opens (0-300; 0 sends the wake alone). |

```yaml
# 45 s before a scheduled recording
service: aidot.wake
target:
  entity_id: camera.kitchen
data:
  hold: 90
```

## `aidot.sleep` - send a battery camera back to sleep

The request the app sends when its live view closes: the camera sleeps at
once instead of about 25 seconds after its last keep-alive. Useful after a
scheduled recording. Refused while the camera is streaming or fetching a card
recording (the stream's own keep-alive would undo it), and on a mains camera.
Needs integration 2.41.0 or later.

```yaml
service: aidot.sleep
target:
  entity_id: camera.kitchen
```

## `aidot.delete_sd_recording` - delete one recording off the card

Deletes one recording from the camera's SD card, as the app's delete does.
Name it by its media-browser `key` (the last part of the recording's media
id in the **On device** folder) or by its `started_at` time (the recording
whose start is in that second; if two share the second, the call is refused
and asks for the key). The camera must be streaming, because the request
travels on the live session; it is refused while a card recording is being
fetched. **Cannot be undone.** Needs integration 2.41.0 or later. From
**2.44.0** an administrator can also delete the recording open on the clip
page with its **Delete from card** button, which calls this service, and a
delete also removes the copy Home Assistant fetched for playback.

| Field | Required | Default | Description |
|---|---|---|---|
| `key` | one of the two | - | The recording's key from the media browser. |
| `started_at` | one of the two | - | The recording's start time (a datetime). |

```yaml
service: aidot.delete_sd_recording
target:
  entity_id: camera.outdoor_ptz
data:
  started_at: "2026-11-10 14:05:00"
```

See [On-device recordings](On-device-recordings).
