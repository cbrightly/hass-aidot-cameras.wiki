# On-device recordings (SD card)

Cameras with an SD card list what is on it in the Home Assistant **Media** panel,
under **AiDot -> \<camera name\> -> On device**. This works with no cloud storage
plan and no internet - it asks the camera directly.

Recordings on the **PTZ (A001064), L2 (A001513) and M3 Pro (A000088)** play in
the Media panel, like [cloud clips](Cloud-recordings) do. On any other model they
are listed only, and tapping one tells you to open it in the AiDot app.

Playback needs integration **2.38.0** or later. On 2.37.x the recordings are
listed only.

From **2.41.0** one recording can be deleted off the card with the
`aidot.delete_sd_recording` service (see [Services](Services)). From **2.44.0**
the clip page has a button for it - see
[Deleting a recording](#deleting-a-recording).

From **2.43.0** the newest card recordings show a **thumbnail** in the media
browser. A listing taken over a live session (the refresh button, or a camera
whose session is warm) asks the camera for the pictures it holds of its newest
recordings - a screenful, the ones it has pictures for, which are usually the
most recent handful - and the browser shows them. A recording the camera has
no picture for simply shows none. (This shipped broken in 2.41.0 and was
removed in 2.42.0; the cause was a one-value bug - the request named each
recording in milliseconds where the camera wanted seconds - fixed in library
1.3.3.) From **2.49.4** a picture already held for a recording still on the
card is kept when a refresh brings none: before that, pressing **Refresh
on-device recordings** replaced the pictures shown with whatever that listing
got, which is nothing when the thumbnail request times out.

## Playing a recording

The first time a recording is played it is **fetched off the card**, which
takes about as long as the clip itself. From **2.54.0** it plays while it is
being fetched: it starts 10 to 20 seconds after you open it, and you can go back
to any part that has arrived. (Before that nothing was shown until all of it was
there.) After that it plays at once, and replays cost the camera nothing: they
get an ordinary video file, with the camera's sound. Safari and the iOS/macOS app
get the camera's HEVC as it is. Other browsers get H.264, which Home Assistant
converts on the first play in that browser. Cast devices, and the clip page in a
browser that cannot play a clip as it arrives, still wait for the whole file.

While a recording is being fetched it uses the camera's **only video stream**:

- the live view stops and shows *Playing a recording from the SD card*;
- no live view opens until the fetch is done (at most 2 minutes);
- afterwards the live view is started again if it was running before - on
  mains cameras only; a battery camera is left asleep.

To end a fetch early, call the [`aidot.stop_sd_playback`](Services) service on
the camera, or use the **Stop fetching** button on the clip page
(`/aidot-clip/<device id>/<recording>`) when a recording was opened there. What
was fetched so far is played.

A fetch also ends short if the camera stops sending for 20 seconds before the
clip is complete (seen now and then over the cloud relay). Either way the part
that arrived is played for 10 minutes; the next play after that fetches the
whole recording again, even if Home Assistant restarted in between.

**Night recordings** are often made at a low frame rate, and the camera sends
their picture faster than it plays and only a quarter of their sound with it.
From **2.53.0** Home Assistant goes back for the rest, so on the PTZ they play
with their sound, and the first play takes about as long to fetch as a daytime
clip's. The first 2 seconds have no sound (a few more before 2.54.0), and there
are short gaps near the end. Before 2.53.0 the sound stopped a quarter of the way in; a clip played then
keeps that copy for up to 7 days. Night recordings on the M3 Pro have not been
checked yet.

Before **2.54.0** the picture of a PTZ or battery camera's recording could stand
still for up to 4 seconds, several times in the first half minute, as if the
camera had missed something. It had not: the pictures are on the card. Play the
recording again after the update and it is fetched afresh.

A battery camera below **20%** charge is not woken to play a recording, and no
recording is ever fetched in the background.

A recording that played in full is kept for **7 days**, so replays in that time
need no camera at all.

From **2.47.0** the clip page has a **Download** button that saves the
recording as an H.264 MP4, named after the camera and the time it was recorded
(see [Cloud recordings](Cloud-recordings#saving-a-clip)). A download never
fetches a recording from the camera's card: one that is no longer cached
answers "play it again, then download it".

## Deleting a recording

From **2.44.0** the page that plays a card recording
(`/aidot-clip/<device id>/sd-...`) has a **Delete from card** button. It is
shown to administrators only, and asks for confirmation first: the delete
**cannot be undone**. Cloud clips have no such button.

The button calls [`aidot.delete_sd_recording`](Services), so the same
conditions apply - the camera must be streaming, and not fetching a recording -
and when the delete is refused the page shows the service's own error. Open
the camera's live view first if it says the camera is not streaming.

Deleting also removes the copy Home Assistant fetched for playback (before
2.44.0 that copy kept playing from the cache until the cache was swept), so a
play link made before the delete answers that the recording is gone.

## What the folder is called tells you the state

The folder name carries the answer, so you do not have to open it:

| Folder reads | What it means |
| --- | --- |
| **On device - as of 14:32** | A listing was taken at that time. Open it for day folders. |
| **On device - no card** | The camera reports there is no SD card in the slot. |
| **On device** | Nothing has been listed yet, or the camera did not answer. Open it for which. |

The time is shown because **browsing never refreshes the list** - see the cost
below - so a list you are looking at may be old, and a folder that could not say
how old would be worse than one that says nothing.

## Why browsing does not refresh

Reading the card requires an **open connection to the camera**: 15-21 seconds on
a mains camera, up to 70 on a battery one, and it wakes the camera. Reading the
cloud, by contrast, is a fraction of a second.

So the listing is taken only when a pre-warm opens a connection for some other
reason - the start-up warm-up, the re-warm after a card playback, or a motion
event with **Pre-connect on motion** on (off by default from 2.38.0) - and the
cached list is at least 15 minutes old. A mains camera held warm opens no new
pre-warm, so after the start-up listing its list is refreshed by the button
below. Opening the folder just shows you the last one taken.

### Battery cameras: listing while you watch

A battery camera is never pre-warmed, so until 2.44.0 its folder stayed empty
until the Refresh button was pressed, which wakes the camera for that alone.
From **2.44.0** the option **List the SD card when a battery camera is viewed**
([Configuration options](Configuration-options), Live view and connection; off
by default) takes the listing, and the thumbnails of the newest recordings,
over the session a live view or a `camera.record` already holds:

- it opens no session and sends no wake of its own, and does not keep the
  camera awake after the viewer leaves;
- at most one listing per camera every 5 minutes, and none while the list is
  under 15 minutes old, a card recording is being fetched, or another listing
  is running;
- a view that lasts only a few seconds gets no listing;
- a listing the camera did not answer, or one cut short because the view
  closed, leaves the previous list in place. With no previous list the folder
  says what happened (the camera did not answer, or a partial list).

It is off by default because the listing shares the camera's Wi-Fi link with
the live picture. Changing it needs no reload. Mains cameras are unchanged.

### Getting it now

Every camera has a **Refresh on-device recordings** button. That one path is
allowed to open a connection on purpose, because a person asked for it. Expect it
to take as long as a cold live view on that camera.

## An empty folder always says which kind of empty

Four situations produce no recordings and they call for different actions, so
each says which:

- **"There is no SD card in this camera."** The camera reports an empty slot.
  Nothing to do but put a card in.
- **"Not listed yet - press the 'Refresh on-device recordings' button."** No
  listing has been taken. The button takes one; so does viewing a battery
  camera with **List the SD card when a battery camera is viewed** on.
- **"The camera did not answer when asked what it holds."** The request went out
  and the camera said nothing; it may have been offline or busy. Try Refresh
  again - and if it never answers, see below.
- **"The camera reports nothing recorded on its card in this window."** The
  camera answered, and the answer was an empty card for the last 7 days.

A camera that did **not** answer is never reported as an empty card. Those are
different facts and only one of them is something the camera actually said.

## Known limitations

- ~~**Some models never report their card.**~~ **Fixed in library 1.0.0b34**, which the
  integration picks up automatically. Cameras on the SDES transport send a long listing in several
  fragments, and the integration used to read each fragment as a complete reply:
  the first was rejected as truncated and the rest decoded as noise, so a reply
  that had arrived was reported as silence. Every camera tested now returns its
  listing. If you still see "The camera did not answer", it now means what it
  says - the request went out and nothing came back.
- **"No card" is only shown when the camera says so.** Most cameras report
  nothing at all about their slot, and those keep the neutral wording. An absent
  reading is not evidence a model cannot report.
- **A listing can still arrive incomplete.** The camera answers in pages, all
  from one request, and every page is read (before 2.38.0 only the first was,
  so the newest days could be missing). If the end of the listing never
  arrives, the list says "The camera sent a partial
  list - there may be more on the card than is shown" rather than silently
  looking complete.
- **Playback on three models only** - the ones that have played a recording end
  to end. Others keep the listing.
- **A fetch holds the live view.** The camera has a single video stream, so while
  a recording is fetched (about its own length, at most 2 minutes) the live view
  is paused.
