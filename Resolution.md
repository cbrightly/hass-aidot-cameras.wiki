# Resolution (HD / SD)

**There is no resolution control.** The `select.<camera>_resolution` entity was
removed in **2.11.9**, and **2.12.0** clears the leftover entity from Home
Assistant's registry when you upgrade.

If you still see an unavailable `select.<camera>_resolution` after upgrading,
reload the integration once - the cleanup runs at setup.

## Why it was removed

Not because the cameras ignore the command. They do not.

The library can now read the replies cameras send back, and measured on
2026-08-07 an M3 Pro (A000088):

- acknowledges the stream-quality command within **0.03 s**, and
- reports the **new value back** when asked - it reads MIDDLE at session start,
  MIDDLE after selecting SD, and MAX after selecting HD.

So the camera accepts the command and remembers it. What does not change is the
video. With the setting confirmed by reading it back first, then recorded and
inspected frame by frame:

| setting confirmed on the camera | frames | resolution | bytes per frame |
|---|---|---|---|
| MAX (HD) | 728 | 1280x720 | 2592 |
| MIDDLE (SD) | 651 | 1280x720 | 2682 |

Same picture, same bitrate, either way.

The entity accepted a value, restored it across restarts, and reported a setting
that had no effect on the stream. A control that reports success while changing
nothing is worse than no control, because it is what people reason from when
something else looks wrong.

> **An earlier version of this page, and the 2.11.9 release note, said the
> cameras "ignore" the command.** That was wrong, and it was wrong in a way
> worth explaining: every check had been made in the SD direction, and SD sends
> the value the camera is already on. Those checks only ever showed that setting
> a camera to its current value changes nothing. Measuring the direction that
> actually moves the camera gave the answer above.

## Is it coming back?

Only with evidence that a camera's encode actually changes. The command itself
is still in the library and is still correct, so a future firmware could act on
it - but the control will not return on the strength of the command being
accepted, which it already is.

## What you can still change

Nothing about the stream is configurable per camera today. Streaming behaviour
is tuned in the integration's options - see
[Configuration options](Configuration-options).
