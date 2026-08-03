# PTZ control (pan / tilt / zoom)

PTZ cameras (model **A001064**) expose two ways to move the camera.

> **PTZ commands ride the active stream session**, so the camera must be
> streaming - open the live view first. Use `stop` to halt continuous motion.

## 1. Button entities

Only the buttons the camera actually supports are created (and they are
**disabled by default** - enable them from the device page):

- A pan-only camera gets `_left` / `_right` / `_stop`.
- A full pan-tilt camera also gets `_up` / `_down`.
- Zoom buttons appear only if the camera advertises zoom capability.

Good for automations and quick taps.

## 2. The `aidot.ptz` service

One call for any direction; handy in scripts and as a dashboard card's tap target.

```yaml
service: aidot.ptz
target:
  entity_id: camera.outdoor_ptz
data:
  direction: left      # up/down/left/right/left_up/left_down/right_up/right_down/zoom_in/zoom_out/stop
  speed: 4             # 1 (slow) - 8 (fast)
```

See the [Services reference](Services) for the full field list.

## Overlay the controls on the live view (no custom cards)

Home Assistant has no built-in PTZ overlay (neither does ONVIF/Reolink - it's a
core limitation), but you can put the arrows **on top of the live feed** with the
built-in **Picture Elements** card - no HACS required. Tapping an arrow moves the
camera instead of opening a dialog.

`camera_view: live` is important: it keeps the WebRTC session open so PTZ
commands have an active channel. While the stream is connecting the card shows
the camera's latest event thumbnail as a poster (no blank tile).

```yaml
type: picture-elements
camera_image: camera.outdoor_ptz
camera_view: live
elements:
  # D-pad
  - type: icon
    icon: mdi:arrow-up-bold
    style: {top: 12%, left: 50%, transform: translate(-50%,-50%), color: white}
    tap_action: {action: perform-action, perform_action: button.press,
                 target: {entity_id: button.outdoor_ptz_ptz_up}}
  - type: icon
    icon: mdi:arrow-down-bold
    style: {top: 88%, left: 50%, transform: translate(-50%,-50%), color: white}
    tap_action: {action: perform-action, perform_action: button.press,
                 target: {entity_id: button.outdoor_ptz_ptz_down}}
  - type: icon
    icon: mdi:arrow-left-bold
    style: {top: 50%, left: 8%, transform: translate(-50%,-50%), color: white}
    tap_action: {action: perform-action, perform_action: button.press,
                 target: {entity_id: button.outdoor_ptz_ptz_left}}
  - type: icon
    icon: mdi:arrow-right-bold
    style: {top: 50%, left: 92%, transform: translate(-50%,-50%), color: white}
    tap_action: {action: perform-action, perform_action: button.press,
                 target: {entity_id: button.outdoor_ptz_ptz_right}}
  # Zoom
  - type: icon
    icon: mdi:magnify-plus
    style: {bottom: 8%, left: 38%, transform: translate(-50%,50%), color: white}
    tap_action: {action: perform-action, perform_action: button.press,
                 target: {entity_id: button.outdoor_ptz_ptz_zoom_in}}
  - type: icon
    icon: mdi:magnify-minus
    style: {bottom: 8%, left: 62%, transform: translate(-50%,50%), color: white}
    tap_action: {action: perform-action, perform_action: button.press,
                 target: {entity_id: button.outdoor_ptz_ptz_zoom_out}}
```

For a polished joystick/D-pad in the fullscreen view, the HACS **Advanced Camera
Card** can bind its PTZ controls to these same buttons - optional, for the best
experience.

See [Automation examples](Automation-examples) for a scheduled PTZ patrol.
