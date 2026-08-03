# Services reference

The integration registers two camera services. Both target an `aidot` camera
entity and both require the camera to be **streaming** - open the live view
first.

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

Move a PTZ camera (model A001064).

| Field | Required | Default | Description |
|---|---|---|---|
| `direction` | yes | - | One of `up`, `down`, `left`, `right`, `left_up`, `left_down`, `right_up`, `right_down`, `zoom_in`, `zoom_out`, `stop`. |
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
