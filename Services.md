# Services reference

The integration registers six camera services. All target an `aidot` camera
entity. `aidot.ptz` requires the camera to be **streaming** - open the live
view first. `aidot.talk` does not: it reuses the live session when one is open
and otherwise opens its own temporary session and closes it afterwards.

From **2.47.1** the six are registered once when the integration starts, so
they stay available while the entry is retrying its setup (the cloud
unreachable) or waiting for you to sign in again. Before that an automation
calling one at such a time failed with "action not found". Names, fields and
behaviour are unchanged.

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

From **2.50.0** (library 1.5.12) a clip ends when the session carrying it
closes, instead of the action waiting out the clip's full length. From
**2.50.1** a clip played through a battery or PTZ camera plays in one piece.

See [Two-way audio](Two-way-audio) for details and supported formats, and for
the two other ways to talk through a camera: its speaker media player
(`tts.speak`, announcements; 2.49.0) and the live view's microphone button
(2.50.0, experimental).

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
nothing to stop. Needs integration 2.38.0 or later.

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

From **2.49.4** one hold runs per camera: a later `aidot.wake` replaces the
hold of an earlier one, and `aidot.sleep` ends it. Before that each wake
started its own keep-alive renewals, so repeated wakes renewed the camera
several times over, a shorter hold changed nothing, and the renewals went on
after a sleep request.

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

## `aidot.sleep` - ask a battery camera to sleep

The request the app sends when its live view closes. The cloud accepts it, but
**it does not make the camera sleep any sooner**: measured on three A001513
cameras, the camera sleeps on its own about 28 seconds after its last
keep-alive whether the sleep is sent or not. Earlier text here said the camera
sleeps at once; that was corrected in **2.47.0**, with no change in behaviour.
To save battery, wake the camera less often. From **2.49.4** it does end the
hold of an earlier `aidot.wake`. Refused while the camera is streaming or
fetching a card recording, and on a mains camera. Needs integration 2.41.0 or
later.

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

## Home Assistant's own actions on a camera

These are not `aidot.*` services, but the integration answers them:

| Action | What it does | From |
|---|---|---|
| `camera.turn_off` / `camera.turn_on` | The switch the AiDot app shows on its live screen: off, the camera stops streaming and recording until turned on. See [Cameras](Cameras#switching-a-camera-off). | 2.40.0 |
| `camera.enable_motion_detection` / `camera.disable_motion_detection` | Drive the same setting as the **Motion detection** switch. The camera entity's `motion_detection` attribute shows the camera's real setting, and a camera that refuses the change says so. | 2.49.0 |
| `tts.speak`, Assist announcements and the media browser, on `media_player.<camera>_speaker` | Play through the camera's speaker, by the same path as `aidot.talk`. See [Two-way audio](Two-way-audio#the-speaker-as-a-media-player). | 2.49.0 |
