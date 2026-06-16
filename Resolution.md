# Resolution (HD / SD)

Cameras get a **Resolution** select (`select.<camera>_resolution`) with **HD** and
**SD** options. Selecting one sends the camera's stream-quality command (the same
one the official app's HD/SD toggle uses) over the **active stream session**, so
the camera must be streaming for it to apply.

## Caveat: a no-op on some models

Some models stream a **single fixed resolution** and ignore the toggle. This has
been verified as a no-op on the **M3 Pro (A000088)**, which always streams 720p
regardless of the setting.

The control is provided for parity with the app and for models that expose
multiple resolutions; on a fixed-resolution camera it changes nothing visible.

> If the toggle appears to do nothing on your camera, it most likely streams a
> single fixed resolution — this is expected, not a bug.
