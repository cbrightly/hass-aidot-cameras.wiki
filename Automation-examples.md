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
triggering on animals or branches.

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
commands to reach it. The camera entity supports streaming only - it has no
on/off - so `camera.turn_on` does not start a stream; keep a `camera_view: live`
card open on a dashboard so the session is up when the patrol runs.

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

> PTZ requires an active stream, and `camera.turn_on` does not start one: the
> camera entity has no on/off. Run PTZ automations while a live view is open,
> and allow for the cold-start delay described in [Cameras](Cameras) if it was
> only just opened. `aidot.talk` does not need
> one - it reuses the live session when there is one and otherwise opens its
> own temporary session - but an idle camera still pays that cold start before
> the clip plays.
