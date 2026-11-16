# Automation examples

A cookbook of common patterns. Adjust entity ids to match your devices.

## Use cases at a glance

- **Security notifications** - combine `event.motion` with a `notify` action and
  `camera.snapshot` to get a push notification with a still image whenever someone
  approaches, even while you're away.
- **Doorbell-and-announce** - when a front-door camera detects a person, announce
  "Someone is at the door" through a speaker and flash the living-room lights.
- **PTZ patrol** - step through a sequence of pan/tilt positions on a schedule or
  when a zone becomes occupied.
- **Occupancy-triggered lighting** - use `binary_sensor.occupancy` to turn on
  outdoor lights when the camera detects presence, off a fixed time after it
  clears.
- **Recording review in HA** - browse and replay cloud clips in the Media panel
  (see [Cloud recordings](Cloud-recordings)).
- **Scheduled recording from a battery camera** and **snapshot notifications
  with your own conditions** - ready-made [blueprints](#blueprints).

## Blueprints

From **2.44.0** two automation blueprints ship with the integration's
repository. HACS installs the integration only, not blueprints, so import the
ones you want by URL: **Settings -> Automations & scenes -> Blueprints ->
Import blueprint**, paste the URL, **Preview**, then **Import blueprint**. They
need Home Assistant 2024.10 or newer. An imported blueprint is not updated with
the integration; use **Re-import blueprint** in its menu after an update that
changes it.

- **Wake a battery camera, then record**:
  `https://github.com/cbrightly/hass-aidot-cameras/blob/main/blueprints/automation/aidot/prewake_record.yaml`

  On a trigger of your choice (a time by default) it calls `aidot.wake`, waits
  a lead time (45 s by default), records with `camera.record` for a set length
  to a set file, and then optionally waits for the stream to close and calls
  `aidot.sleep`. The camera is woken at the trigger and the recording starts
  one lead time later, so set the time that much earlier than the moment you
  want recorded. For battery cameras; on a mains camera the wake and the sleep
  are refused and logged, and the recording is still made. The folder of the
  file must be one Home Assistant may write to (the media folder, or one under
  `allowlist_external_dirs`).
- **Notify with a snapshot on detection**:
  `https://github.com/cbrightly/hass-aidot-cameras/blob/main/blueprints/automation/aidot/detection_snapshot_notify.yaml`

  When a camera's **Motion** event entity fires for a kind you chose (motion,
  person, vehicle, package, pet), it saves a `camera.snapshot` and sends it to
  a notify action with your title and message, with a cooldown and optional
  extra conditions. The built-in **Motion notifications**
  ([Configuration options](Configuration-options#motion-notifications)) need
  no automation, carry the camera's own picture of the event and open the clip
  on a tap, so prefer them unless you need a condition (only when away, only
  at night), a kind they do not offer, or extra notification data. Use one or
  the other per camera, or each detection is announced twice. The snapshot is
  a live frame only while the camera is streaming; otherwise it is the
  camera's latest cloud event picture, refreshed at most every 5 minutes, so
  it can be the picture of an earlier event.

## Motion alert with a snapshot

Send a mobile notification with a camera still when motion is detected.

```yaml
alias: Camera motion alert
triggers:
  - trigger: state
    entity_id: binary_sensor.front_door_occupancy
    to: "on"
actions:
  - action: camera.snapshot
    target:
      entity_id: camera.front_door
    data:
      filename: /config/www/snapshots/front_door_latest.jpg
  - action: notify.mobile_app_my_phone
    data:
      title: Motion detected
      message: Someone is at the front door.
      data:
        image: /local/snapshots/front_door_latest.jpg
```

## Floodlight on for 60 seconds when a person is detected

The `event.motion` entity fires with an `event_type` of `person` for person
detections and `motion` for general motion. Filter on `person` to avoid
triggering on animals or branches. From **2.44.0** the **Person detected**
binary sensor (disabled by default; enable it on the device page) does the same
with a plain state trigger: it turns on for a person event and off 120 s after
the last one.

```yaml
alias: Floodlight on person
triggers:
  - trigger: event
    event_type: state_changed
    event_data:
      entity_id: event.backyard_motion
actions:
  - condition: template
    value_template: >
      {{ trigger.event.data.new_state.attributes.event_type == 'person' }}
  - action: light.turn_on
    target:
      entity_id: light.backyard_floodlight
  - delay:
      seconds: 60
  - action: light.turn_off
    target:
      entity_id: light.backyard_floodlight
```

## PTZ preset patrol

Step through positions in sequence. Each `button.press` nudges the camera; adjust
the delay to control dwell time. **The camera must be streaming** for PTZ
commands to reach it. `camera.turn_on` is the camera's power switch (from
2.40.0) and does not open a live view on a camera that is already on; keep a
`camera_view: live` card open on a dashboard so the session is up when the
patrol runs.

The PTZ buttons are disabled by default (enable them on the device page) and
are named after the camera's device: for a camera called *Outdoor PTZ* they are
`button.outdoor_ptz_move_left`, `_move_right`, `_stop`, and, on a camera that
advertises them, `_move_up`, `_move_down`, `_zoom_in` and `_zoom_out`.

```yaml
alias: PTZ patrol
triggers:
  - trigger: time_pattern
    minutes: /30
actions:
  - action: button.press
    target:
      entity_id: button.outdoor_ptz_move_left
  - delay:
      seconds: 5
  - action: button.press
    target:
      entity_id: button.outdoor_ptz_stop
  - delay:
      seconds: 10
  - action: button.press
    target:
      entity_id: button.outdoor_ptz_move_right
  - delay:
      seconds: 5
  - action: button.press
    target:
      entity_id: button.outdoor_ptz_stop
```

## Doorbell announce through the camera speaker

```yaml
alias: Announce at the door
triggers:
  - trigger: state
    entity_id: binary_sensor.front_door_occupancy
    to: "on"
actions:
  - action: aidot.talk
    target:
      entity_id: camera.front_door
    data:
      media: "media-source://media_source/local/please_wait.mp3"
      max_seconds: 10
```

> PTZ requires an active stream, and `camera.turn_on` does not start one on a
> camera that is already on: it is the camera's power switch. Run PTZ
> automations while a live view is open,
> and allow for the cold-start delay described in [Cameras](Cameras) if it was
> only just opened. `aidot.talk` does not need
> one - it reuses the live session when there is one and otherwise opens its
> own temporary session - but an idle camera still pays that cold start before
> the clip plays.
