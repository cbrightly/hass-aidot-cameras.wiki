# Supported devices

| Type | Confirmed models | Entities / features |
|---|---|---|
| **Wi-Fi light** | Any AiDot / Leedarson RGB, RGBW, CCT, or dimmable-white bulb | `light` - on/off, brightness, color, color temperature |
| **IPC camera** | M3 Pro (LK.IPC.A000088), L2 battery (LK.IPC.A001513), PTZ model (LK.IPC.A001064). The battery models LK.IPC.A001108 and LK.IPC.A001360 are recognised only: handled as the A001513 is, with no unit to test on | See camera entities below |

| **Gateway / hub** | A BLE hub on the account (a B1 Plus, say) | Listed by the account but gets **no device and no entities** here, and the lights behind it are not reachable through this integration (BLE-mesh support was dropped); the hub still works from the AiDot app. From 2.36.0 it is listed under `unclaimed` in the integration's Diagnostics, with why |

In Home Assistant the cameras and lights nest under one **AiDot account**
device; that is the only hub-shaped device the integration creates. It carries
one entity until 2.39.0, **Reload** (`button.aidot_reload`), which reloaded the integration;
it is gone from **2.39.0**, because Home Assistant's own entry reload (the
integration's menu, or the `homeassistant.reload_config_entry` action) does
the same. Each camera's device page shows its **firmware version** from 2.39.0,
and from 2.44.0 a **Firmware** update entity says whether the AiDot cloud has a
newer one on offer (it reports only; install from the AiDot app).

Any AiDot or Leedarson device not listed here should still work - the table
reflects only what has been **explicitly confirmed**. If you have a working model
that isn't listed, please [open an issue](https://github.com/cbrightly/hass-aidot-cameras/issues)
so it can be added.

## Camera entities

| Entity | Description | Default |
|---|---|---|
| `camera` | Live WebRTC stream and snapshots | Enabled |
| `event.motion` | Fires on a detection event; the event type is `motion`, `person`, `vehicle`, `package` or `pet` | Enabled |
| `binary_sensor.occupancy` | True while the most recent motion event is recent | Enabled |
| `binary_sensor.<camera>_person_detected` / `_vehicle_detected` / `_package_detected` / `_pet_detected` | **Person / Vehicle / Package / Pet detected** - on when the camera records an event of that kind, off 120 s after the last one (the hold Occupancy uses). A mains camera gets the ones it has the matching detection switch for; a battery camera is not asked for its detection types (that would wake it), so it gets all four, and one for a kind it does not detect stays off. From **2.44.0** | Disabled |
| `image.<camera>_last_event` | **Last event** - the picture the cloud stored for the camera's most recent detection event, with the event's time as its state. Fetched once when the event arrives and served by Home Assistant itself; no camera is woken and no stream is opened for it. Unknown until the camera has an event with a picture. From **2.44.0** | Enabled |
| `sensor.<camera>_stream_status` | **Stream status** (diagnostic) - streaming, connecting, waking, retrying, dormant, off or idle, with **Last end reason** and **Failed attempts** as attributes. Stays available while the camera is offline or asleep. See [Troubleshooting](Troubleshooting#a-camera-card-is-blank-and-nothing-says-why). From **2.44.0** | Enabled |
| `sensor.<camera>_last_connect_time` | **Last connect time** (diagnostic) - seconds the last successful open took from its start to first media. From **2.44.0** | Disabled |
| `update.<camera>_firmware` | **Firmware** (diagnostic) - the installed firmware version and the one the AiDot cloud has on offer, checked every 12 hours; reads *update available* when they differ. **Read-only: there is no install button**, firmware is still installed from the AiDot app. The cloud answers the check, so a sleeping battery camera is not woken for it and the entity stays available while the camera is offline or asleep. From **2.44.0** | Enabled |
| `binary_sensor.<camera>_online` | **Online** (diagnostic) - connected while the AiDot cloud reports the camera online, disconnected while it reports it offline (when the camera's other entities read unavailable), so an automation can act on a camera dropping off. It reads the flag the camera's regular 5-minute cloud poll already fetches, so it adds no requests, and it stays available while the camera is offline. From **2.48.0** | Enabled |
| `sensor.battery` | Battery percentage (battery-powered models). On by default from 2.39.0; one an earlier release created disabled stays disabled until you enable it | Enabled |
| `binary_sensor.<camera>_charging` | **Charging** - on while a battery camera reports it is charging, as the app's charging icon does. It comes from the cloud device list the integration already refreshes, so it never wakes the camera. It appears on cameras that report charging (the A001513), once they have, and never on mains cameras. From **2.49.0** | Enabled |
| `sensor.sd_card_status` | **SD card** - whether a card is fitted: `Card in slot` / `Slot empty` | Disabled |
| `sensor.wifi_rssi` | Camera Wi-Fi signal strength (dBm) - handy for diagnosing a buffering/jittery camera | Disabled |
| `switch.motion_detection` | Enable / disable motion detection. From **2.49.0** the `camera.enable_motion_detection` and `camera.disable_motion_detection` actions drive the same setting, the camera entity's `motion_detection` attribute shows the camera's real setting, and a camera that refuses the change says so | Enabled |
| `switch.status_led` | Camera status LED | Enabled |
| `switch.microphone` | **Microphone (audio privacy)** - OFF disables ALL camera audio (recordings + two-way talk), camera-wide | Enabled |
| `switch.<camera>_human_detection` | **Person detection** (called Human detection before 2.39.0; the entity id is unchanged) -- the camera reports a person rather than plain motion. Mains cameras. |
| `switch.<camera>_vehicle_detection` | **Vehicle detection.** Mains cameras. |
| `switch.<camera>_package_detection` | **Package detection.** Mains cameras. |
| `switch.<camera>_pet_detection` | **Pet detection.** Mains cameras. |
| `switch.<camera>_auto_siren` | **Auto alarm** (Automatic siren before 2.39.0; the entity id is unchanged) -- whether the camera sounds its own siren by itself. Separate from `siren.<camera>_siren`, which sounds it now. |
| `switch.<camera>_auto_siren_on_motion` | Fire the auto alarm on motion. Inert while **Auto alarm** is off. |
| `switch.<camera>_auto_siren_on_person` | Fire the auto alarm only on a person. Inert while **Auto alarm** is off. |
| `switch.<camera>_auto_alarm_on_glass_break` | Fire the auto alarm on glass break, on a camera that reports it (the app's "Glass Break Detected"). From **2.39.0**. |
| `switch.<camera>_camera_audio_in_ha_stream` | **Camera audio (in HA stream)** - SDES cameras (battery models and the mains PTZ); toggles whether this camera's HA live stream includes audio (the global option it used to override is gone from 2.39.0). Only affects HA's stream (not recordings/app); applies on the next view | Enabled |
| `light.<camera>_floodlight` | White floodlight/spotlight (models with one) - a **light** entity (config), off the switch domain | Enabled |
| `siren.<camera>_siren` | Siren - a **siren** entity (config), off the switch domain | Enabled |
| `switch.<camera>_timestamp_overlay` | **Watermark** (Timestamp overlay before 2.39.0): the timestamp burned into the video (`OSDEnable`). Only on a model whose profile declares it. | Enabled |
| `switch.<camera>_hdr` | **WDR** (HDR before 2.39.0). Only on a model whose profile declares it: the L2 battery line does not, so it has no WDR, as in the app. | Enabled |
| `camera.<camera>` on/off | From **2.40.0** each camera takes `camera.turn_off` and `camera.turn_on`, the switch the AiDot app shows on its live screen. Off, the camera stops streaming and recording; on, it streams again within about 15 s. The camera entity stays available and keeps reading **idle** while off, because Home Assistant's camera state has no "off"; the camera's **Stream status** sensor and its speaker media player read off, so use one of those in an automation or a dashboard condition. While a camera is off the integration pauses its reconnects instead of retrying. | - |
| `media_player.<camera>_speaker` | **Speaker** - the camera's speaker as a media player. `tts.speak`, Assist announcements and the media browser (audio only) play through it, by the same path as `aidot.talk`. It reads Playing while it speaks and Off while the camera is switched off; its volume is the camera's speaker volume, on cameras that report one. See [Two-way audio](Two-way-audio#the-speaker-as-a-media-player). From **2.49.0** | Enabled |
| `number.<camera>_warm_hold` | **Warm-hold** (configuration; mains cameras only) - seconds this camera's session stays open after its last viewer, overriding the integration-wide **Mains camera warm-hold** option for this camera alone; `0` keeps it always warm. Until it is changed it follows the option (its `follows_integration_option` attribute says which). See [Configuration options](Configuration-options#warm-hold-for-one-camera). From **2.48.0** | Enabled |
| `button.<camera>_reboot` | **Reboot**, as the app's "Reboot Device". A press means the request was sent; the camera is gone for about a minute. Refused while the cloud reports the camera offline. From **2.39.0**. | Enabled |
| `switch.<camera>_floodlight_automation` | **Light when someone appears** -- the camera works its own floodlight on a detection. Renamed in 2.23.0; the entity ID is unchanged | Enabled |
| `select.<camera>_light_stays_on_for` | **Linger duration** (Light stays on for before 2.39.0; the entity id is unchanged) - how long a person must stay before the camera triggers: 20 / 30 / 40 / 50 seconds. It is not the light's on-time. Only on models that DECLARE the setting (the battery L2 line) - the M3 Pro line reports a value it then ignores. From 2.23.0, corrected in 2.23.1 | Enabled |
| `number.<camera>_light_brightness` | Floodlight brightness 10-100. The floor is 10, not 0: zero is outside the camera's range, and off is the floodlight itself. On every camera that reports it, which was verified on the camera rather than assumed - from 2.23.0 | Enabled |
| `select.<camera>_light_behavior` | Constant or Flash when the floodlight triggers. Only on models that DECLARE the setting (the battery L2 line) - from 2.24.0 | Enabled |
| `switch.<camera>_voice_prompts` | Spoken prompts from the camera speaker | Enabled |
| `switch.ptz_tracking` | Auto-tracking toggle (PTZ models) | Enabled |
| `number.motion_sensitivity` | Motion sensitivity 1-5 (1 lowest) | Enabled |
| `number.speaker_volume` | Speaker volume 0-100 | Enabled |
| `select.night_vision` | Auto / on / off | Enabled |
| `switch.<camera>_sound_detection` | Master sound detection (`sound_enable`) - from 2.19.8 | Enabled |
| `switch.<camera>_all_sound_detection` | All-sound detection (`all_sound`) - from 2.19.8 | Enabled |
| `switch.<camera>_glass_break_detection` | Glass-break detection - from 2.19.8 | Enabled |
| `switch.<camera>_smoke_alarm_detection_t3` / `_t4` | Smoke-alarm detection - from 2.19.8 | Enabled |
| `switch.<camera>_baby_cry_detection` | Baby-cry detection - from 2.19.8 | Enabled |
| `switch.<camera>_dog_bark_detection` | Dog-bark detection (`dog_bark`) | Enabled |
| `sensor.<camera>_wifi_network` | The Wi-Fi network the camera is joined to - from 2.19.8 | Disabled |
| `sensor.<camera>_sd_card_total` / `_sd_card_used` | SD card capacity as the camera reports it, **without a unit** - from 2.19.8 | Disabled |
| `button.<camera>_refresh_on_device_recordings` | **Refresh on-device recordings** - takes a fresh listing of the camera's SD card. It opens a session to the camera (and wakes a battery camera), which browsing never does. See [On-device recordings](On-device-recordings) | Enabled |
| PTZ buttons | Stop plus only the directions the camera advertises - the A001064 advertises pan only, so it gets left / right / stop and no tilt or zoom buttons. See [PTZ control](PTZ-control) | Disabled |

### Sound detection (2.19.8)

The cameras listen for glass breaking, a smoke alarm, a baby crying and a dog
barking. A switch is created for each detector **the camera itself reports**,
so a model that lists something not named above still gets one, and a model
that lists fewer gets fewer.

Three things worth knowing:

- **A camera that has not answered reads as *unknown*, not off.** Battery
  cameras are asleep between views and answer none of this, so they get no
  switches rather than a row of switched-off ones claiming a state they never
  reported. They are never woken to ask.
- **These refresh slowly** (about half-hourly once populated). They change when
  somebody edits a setting, so they are not worth a request every poll. After a
  restart they fill in over the first few minutes.
- **The SD-card figures carry no unit on purpose.** The camera reports bare
  numbers and does not say what they count. Labelling them bytes would render a
  confident number that could be wrong by a factor of a million. One camera
  here reports 29838 total and 28848 used on a 32 GB card, which looks like
  megabytes -- but "looks like" is not confirmation.

**Removed in 2.15.0: `switch.<camera>_ir_light`.** The camera acknowledged every write to it and kept its own value - confirmed by reading the value back on two M3 Pro units - so it was a control that did nothing and reported success. Night vision still drives the IR cut filter via `select.<camera>_night_vision`.

> Entities marked **Disabled** are created but not enabled by default. Enable
> them from the device page if you need them (e.g. `sensor.wifi_rssi`, or
> the PTZ buttons on a PTZ camera).

## Data updates

- **Lights** - state is pushed over TCP and arrives almost instantly; there is no
  polling interval.
- **Camera attributes** (battery, SD card status, occupancy, motion-detection
  state, night-vision mode, IR state) - refreshed from the AiDot cloud every
 **5 minutes**.
- **Device list** (to detect newly added / removed devices without a restart) -
  refreshed every **6 hours** when the account has a camera. From **2.48.0** a
  device added to the account appears within about **5 minutes** on such an
  account (each camera's regular cloud poll fetches the account's device list
  and notices it), and an account with no camera refreshes its device list
  every **30 minutes** instead. A device removed from the account goes at the
  next full refresh or at once on a reload (a camera as soon as the cloud
  announces the removal).
- **Motion events** - cloud-polled roughly every **30 seconds**.

From **2.39.0** the per-model controls follow the camera model's cloud profile,
as the app's settings pages do: Status LED, Voice prompts, WDR, Watermark,
Microphone, Light when someone appears and the Floodlight exist only on a model
whose profile declares the property behind them, and an entity an earlier
release made for a model that does not is removed, registry row and all (the
L2 loses WDR, the M3 Pro loses Voice prompts). A camera whose profile cannot be
read keeps every control. The Siren is not gated.
