# Lights

Any AiDot / Leedarson RGB, RGBW, CCT, or dimmable-white bulb is exposed as a
standard Home Assistant `light` entity:

- **On / off**
- **Brightness**
- **Color** (RGBW)
- **Color temperature**

The exact controls available depend on the bulb - a CCT bulb gets color
temperature but not RGB, a dimmable-white bulb gets brightness only, and so on.

## State updates

Light state is **pushed over TCP** and arrives almost instantly - there is no
polling interval for lights. Changes made in the AiDot app or by a physical
switch are reflected in Home Assistant promptly.

## Tips

- Lights work without ffmpeg or go2rtc - those are camera-only requirements (see
  [Installation](Installation)).
- Standard Home Assistant light features apply: include them in scenes, use
  transitions, and group them as you would any other light.
