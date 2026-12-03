---
title: "OBS Window Audio Not Recorded: Meter Moves but File Is Silent"
description: "Fix OBS recording window audio when the meter moves but the file has no source audio. Step-by-step checks for track assignment, monitoring, and verification."
seo_title: "OBS Window Audio Not Recording: Fix Meter Moves, File Silent"
seo_description: "Fix OBS recording window audio when the meter moves but the file has no source audio. Step-by-step checks for track assignment, monitoring, and verification."
keywords:
  - "obs how to record audio from window only"
date: 2026-12-03T11:03:03+08:00
publishDate: 2026-12-03T11:03:03+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and after setting up window capture, the audio meter moves but the recorded file has no source audio. This is a track-routing issue, not a capture failure.

## Check Track Assignment First
Open the Advanced Audio Properties for your window audio source. Confirm the source is assigned to a track other than Track 1, or that Track 1 is enabled for that source. If the source is only on Track 2 but your recording output is set to Track 1, the meter will move while the file stays silent. Result interpretation: if the source has no checkmark under any track, that is the cause.

## Verify Output Track Selection
Go to Settings > Output > Recording and check the audio track boxes. If only Track 1 is selected and your window source is on Track 2, the recording will not include it. Enable the track that matches your source assignment. If you use multiple tracks, confirm every source you need is on at least one enabled output track.

## Check Monitoring and Device Routing
In Advanced Audio Properties, set the window source to Monitor Off unless you need to hear it. Monitoring On can route audio away from the recording in some configurations. Also confirm the source is not muted and its volume slider is above zero.

## Verification Test
Record a 10-second clip with a known sound from the window. Stop recording, open the file in a player that shows track selection, and confirm the window audio is present on the expected track. If it is still silent, re-check track assignment before changing anything else.

## Rollback Note
If you changed track assignments and the result worsens, revert to your previous Advanced Audio Properties settings and test one change at a time. For a controlled diagnosis of **obs how to record audio from window only**, keep a backup of your scene collection before further edits. If the meter still moves but the file is silent after these checks,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult).
