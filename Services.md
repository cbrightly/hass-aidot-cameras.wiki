# Services reference

The integration registers three camera services. All target an `aidot` camera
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
