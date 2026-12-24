# Two-way audio

There are three ways to talk through a camera's speaker:

| Way | What it does | From |
|---|---|---|
| The [`aidot.talk`](#the-aidottalk-service) service | Plays an audio clip or URL through the speaker. | - |
| The camera's [speaker media player](#the-speaker-as-a-media-player) | `tts.speak`, Assist announcements and the media browser play through the camera. | 2.49.0 |
| The live view's [microphone button](#the-live-views-microphone-button-experimental) | What you say plays through the camera you are watching. Experimental. | 2.50.0 |

## The `aidot.talk` service

The `aidot.talk` service plays an audio clip through a camera's speaker
(push-to-talk / announce).

```yaml
service: aidot.talk
target:
  entity_id: camera.front_door
data:
  media: "media-source://media_source/local/doorbell.mp3"
  max_seconds: 30
```

| Field | Required | Default | Description |
|---|---|---|---|
| `media` | yes | - | A media-source id or `http(s)` URL pointing to an audio file. |
| `max_seconds` | no | 30 | Maximum talk duration (safety cap), 1-300. |

### Audio format support

The service decodes audio **server-side using ffmpeg**, so it accepts any format
ffmpeg can handle - MP3, WAV, OGG, AAC, FLAC, and others. The camera speaker
receives the decoded PCM stream.

### Notes

- The camera does **not** have to be streaming: `aidot.talk` reuses the live
  session when one is open, and otherwise opens its own temporary session and
  closes it afterwards. On an idle camera allow for the cold-start delay
  described in [Cameras](Cameras); a battery camera has to wake first.
- `max_seconds` is a safety cap; the clip stops at whichever comes first, the end
  of the audio or the cap.
- From **2.50.0** (library 1.5.12) a clip also ends when the session carrying
  it closes. Before that `aidot.talk`, `tts.speak` and an announcement waited
  out the clip's full length, up to 5 minutes, and held the camera's speaker
  for that long.

See [Automation examples](Automation-examples) for a doorbell-announce pattern.

## The speaker as a media player

From **2.49.0** each camera's speaker is a media player
(`media_player.<camera>_speaker`). `tts.speak`, Assist announcements and the
media browser (filtered to audio) play through it, by the same path as
`aidot.talk`: the media is resolved, transcoded to 8 kHz mono and streamed over
the camera's audio channel. `aidot.talk` is unchanged.

| What | How it reads |
|---|---|
| State | **Playing** while it speaks, **Off** while the camera is switched off. |
| Volume | The camera's speaker volume, on cameras that report one. |

From **2.49.4** cameras speak at the same time. Before that, one camera playing
a clip made every other speaker's actions, and volume changes, wait until the
clip ended, up to 5 minutes. Two clips sent to the same camera still play one
after the other.

## The live view's microphone button (experimental)

From **2.50.0**. Home Assistant 2026.12 has two-way audio for cameras as a
preview feature, and with it a camera's WebRTC live view gets a microphone
button: what you say plays through the camera's speaker over the session you
are watching, the way an `aidot.talk` clip does. The button is a switch:
press it to talk, and again to stop.

To get the button:

1. Use Home Assistant **2026.12** or newer.
2. Switch on **Two-way audio** under **Settings -> System -> Labs**.
3. Reload the integration, or restart Home Assistant.
4. Open Home Assistant over **HTTPS**: a browser gives a plain `http://` page
   no microphone.

What to know:

- **It goes through the integration's own go2rtc** (see
  [Installation](Installation#which-go2rtc-the-cameras-use)), so it takes the
  go2rtc program Home Assistant OS and Container ship. Where the cameras
  publish into another go2rtc (the add-on's, the WebRTC Camera
  integration's), the integration starts its own beside it just for this:
  whoever can open a stream that takes a microphone can speak through the
  camera, and those servers usually answer the whole network, so the part
  that takes the audio is kept on a server only this machine can reach.
  Nothing changes on the other server.
- **The button is shown and plays nothing where that cannot be done:** no
  go2rtc program on the machine (Home Assistant Core),
  `AIDOT_GO2RTC_MANAGED=0`, a camera with an **orientation** set in its
  settings, a standard camera that Home Assistant pulls with no go2rtc in
  between, or Home Assistant's `go2rtc:` `url:` pointing at the server the
  cameras use.
- **The HLS dialog has no button.** Home Assistant offers it over WebRTC only.
- A talk whose audio is no longer being played (the session carrying it went
  away) is ended after 3 s, so the next press starts a new one.
- With the preview feature off, nothing about a camera's stream changes.
  `AIDOT_CARD_TALK=0` keeps the cameras out of it with the feature on.

**What has been measured so far is test tones and one recorded sentence.** An A000088 plays them, as
picked up by its own microphone. A battery A001513 plays every one in one
piece, as heard by a second camera in earshot; the tone is first heard about
two seconds after it begins. So does the PTZ A001064, apart from breaks of
about a tenth of a second. The button itself has been pressed in Chromium
with a recorded sentence as the microphone: a second camera heard it whole
from both, 1.7 to 2.7 s after it was spoken. Nobody has yet stood at a camera
and listened.

## Battery and PTZ cameras: talk in one piece

From **2.50.1** (library 1.5.13) what is said through a battery or PTZ camera
plays in one piece. That covers every way of speaking through these cameras:
the microphone button, `aidot.talk` and the speaker media player. On a battery
camera a steady tone can still come back to the viewer; speech did not (see
below).

The camera was sent audio only while something was being said; the vendor's
app sends silence the rest of the time, and the camera turns out to need that.
Once a view has been talked through, the integration now keeps that silence
going until the view's session ends. Views nobody talks through are unchanged.

Measured with test tones of 2 s, three to a view, with a second camera in
earshot as the listener:

| | Each test tone | Sent back to the viewer |
|---|---|---|
| A001513, before 2.50.1 | Played, with a hole of 0.2 to 0.5 s in it | Two of three tones |
| A001513, 2.50.1, microphone button | Played in one piece | None at the tone's own pitch |
| A001513, 2.51.0, `aidot.talk` | Played in one piece | All three, one of them only as an overtone |
| A001513 and A001064, 2.51.0, microphone button, a spoken sentence | Heard whole | Not from either |
| A001064 (PTZ), 2.51.0, `aidot.talk` | Played, with one or two breaks of about 0.1 s | None: its microphone does not pick up its own speaker |

> **A correction.** This page and the 2.50.1 release note said a talk no
> longer comes back as an echo. A second run did not bear that out for tones:
> a battery A001513 cancels its own speaker on some and not on others. The first
> run also looked only at each tone's own pitch, so it could have missed
> overtones.

> **A correction to the 2.50.0 release note.** It said a battery A001513
> played one of two short talks. That was wrong: it was read from the camera's
> own microphone, and that camera cancels what its own speaker plays out of
> what its microphone sends. Heard by a second camera, every talk was played.

## A talk that did not start is no longer reported as started

From **2.51.0** (library 1.5.14), on a battery or PTZ camera, for the
microphone button, `aidot.talk` and the speaker media player alike. The command
that opens the camera's speaker could fail to go out, and the talk was still
reported as started, its audio sent at a speaker that never opened. The command
is now sent again, and a talk whose command never goes is reported as failed.
From **2.51.1** (library 1.5.15) a talk also reaches a camera whose media
comes through the library's own relay (2.51.0 fixed only half of that), a
command that failed to leave Home Assistant no longer holds back the ones after
it, and a talk cancelled while it is starting is stopped.

These were found by reading the code and tested on loopback; none of the faults
has been seen on a camera. Ordinary talks were played on 2.51.0 through one battery
A001513 and the PTZ A001064, and every one started and was heard.
