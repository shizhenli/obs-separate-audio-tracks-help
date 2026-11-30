---
title: "OBS Did Not Record Audio: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS not recording a source's audio even though its meter moves. Check track assignments, Advanced Audio Properties, and verify with a short test recording."
seo_title: "OBS Did Not Record Audio: Fix Meter-Moves-No-Sound"
seo_description: "Fix OBS not recording a source's audio even though its meter moves. Check track assignments, Advanced Audio Properties, and verify with a short test recording."
keywords:
  - "obs did not record audio"
date: 2026-11-30T09:02:57+08:00
publishDate: 2026-11-30T09:02:57+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You're recording a game and mic on separate tracks, the meter moves, but the recorded file has no source audio, and you're stuck at the audio source is not captured step before completing a controlled diagnosis.

## Confirm which track the source is assigned to
Open the mixer, click the gear next to the source, and choose Advanced Audio Properties. Under Tracks, note which numbered boxes are checked for that source. If none are checked, the source is monitored but never written. Check at least one track and note the number. In Settings > Output > Recording, confirm the track count includes that number. If the source is on track 4 but recording is set to tracks 1-2, it will be silent in the file. This is the most common reason **obs did not record audio** from a source whose meter clearly moves.

## Rule out monitoring and mute states
In the same Advanced Audio Properties window, check that the source is not set to Monitor Off with no track selected, and that the mixer fader is up and not muted. A moving meter with a muted or unassigned track still produces silence. Also confirm the correct audio device is selected in the source properties, not a duplicate device with no signal.

## Run a verification test
Create a short 10-second recording while speaking and playing game audio. Stop, then open the file in a player and inspect each track, or load it back into OBS as a media source and check the meter per track. Expected result: the track you assigned shows movement and audible sound. If it is still silent, the track assignment or output track count is wrong, not the source.

## Rollback and recovery
If a change makes things worse, revert the Advanced Audio Properties track checkboxes and the Output track count to their previous values before testing again. Keep a note of the working combination so you can restore it quickly.

If the verification still fails,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult) with your track numbers and output settings.
