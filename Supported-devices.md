# Supported devices

| Type | Confirmed models | Entities / features |
|---|---|---|
| **Wi-Fi light** | Any AiDot / Leedarson RGB, RGBW, CCT, or dimmable-white bulb | `light` - on/off, brightness, color, color temperature |
| **IPC camera** | M3 Pro (LK.IPC.A000088), L2 battery (LK.IPC.A001513), PTZ model (LK.IPC.A001064) | See camera entities below |
| **Gateway / hub** | AiDot Smart Home Hub (G152US, Mini Hub) | Appears as a device; no standalone entities |

Any AiDot or Leedarson device not listed here should still work - the table
reflects only what has been **explicitly confirmed**. If you have a working model
that isn't listed, please [open an issue](https://github.com/cbrightly/hass-aidot-cameras/issues)
so it can be added.

## Camera entities

| Entity | Description | Default |
|---|---|---|
| `camera` | Live WebRTC stream and snapshots | Enabled |
| `event.motion` | Fires on motion or person detection (`motion` / `person` event types) | Enabled |
| `binary_sensor.occupancy` | True while the most recent motion event is recent | Enabled |
| `sensor.battery` | Battery percentage (battery-powered models) | Disabled |
| `sensor.sd_card_status` | SD card health | Disabled |
| `sensor.wifi_rssi` | Camera Wi-Fi signal strength (dBm) - handy for diagnosing a buffering/jittery camera | Disabled |
| `switch.motion_detection` | Enable / disable motion detection | Enabled |
| `switch.status_led` | Camera status LED | Enabled |
| `switch.microphone` | **Microphone (audio privacy)** - OFF disables ALL camera audio (recordings + two-way talk), camera-wide | Enabled |
| `switch.<camera>_camera_audio` | **Camera audio (in HA stream)** - SDES (battery) cameras; toggles whether this camera's HA live stream includes audio, overriding the global option. Only affects HA's stream (not recordings/app); applies on the next view | Enabled |
| `light.<camera>_floodlight` | White floodlight/spotlight (models with one) - a **light** entity (config), off the switch domain | Enabled |
| `siren.<camera>_siren` | Siren - a **siren** entity (config), off the switch domain | Enabled |
| `switch.<camera>_timestamp_overlay` | Timestamp burned into the video (`OSDEnable`) | Enabled |
| `switch.<camera>_hdr` | HDR | Enabled |
| `switch.<camera>_floodlight_automation` | Let the camera work its own floodlight | Enabled |
| `switch.<camera>_voice_prompts` | Spoken prompts from the camera speaker | Enabled |
| `switch.ptz_tracking` | Auto-tracking toggle (PTZ models) | Enabled |
| `number.motion_sensitivity` | Motion sensitivity 1-10 | Enabled |
| `number.speaker_volume` | Speaker volume 0-100 | Enabled |
| `select.night_vision` | Auto / on / off | Enabled |
| PTZ buttons | Move stop plus only the directions the camera advertises - a pan-only model such as the A001064 spotlight gets left/right and no tilt or zoom | Disabled |

**Removed in 2.15.0: `switch.<camera>_ir_light`.** The camera acknowledged every write to it and kept its own value - confirmed by reading the value back on two M3 Pro units - so it was a control that did nothing and reported success. Night vision still drives the IR cut filter via `select.<camera>_night_vision`.

> Entities marked **Disabled** are created but not enabled by default. Enable
> them from the device page if you need them (e.g. `sensor.battery` on a
> battery model, or the PTZ buttons on a pan/tilt camera).

## Data updates

- **Lights** - state is pushed over TCP and arrives almost instantly; there is no
  polling interval.
- **Camera attributes** (battery, SD card status, occupancy, motion-detection
  state, night-vision mode, IR state) - refreshed from the AiDot cloud every
 **5 minutes**.
- **Device list** (to detect newly added / removed devices without a restart) -
  refreshed every **6 hours**.
- **Motion events** - cloud-polled roughly every **30 seconds**.
