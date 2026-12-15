---
title: "OBS Record Only Game Audio: Fixing a Source That Shows Meters but Records Silence"
description: "Fix OBS recording only game audio when the meter moves but the file has no game sound. Check track assignment, advanced audio settings, and run a short verification test."
seo_title: "OBS Record Only Game Audio: Meter Moves but No Game Audio in File"
seo_description: "Fix OBS recording only game audio when the meter moves but the file has no game sound. Check track assignment, advanced audio settings, and run a short verification test."
keywords:
  - "obs record only game audio"
date: 2026-12-15T09:03:15+08:00
publishDate: 2026-12-15T09:03:15+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You set OBS to record game and mic on separate tracks, but the game audio meter moves while the recorded file has no game sound.

## Confirm the source is actually assigned to a recorded track

Open the Advanced Audio Properties window (the gear icon in the Audio Mixer). Find your game capture source and look at the Track columns. A moving meter only proves the source is live; it does not prove the source is routed to a track that the recording writes. If none of the Track boxes are checked for that source, OBS records silence for it. Check Track 1 for the game source, then check the matching track for your mic source so they stay separate. Click Close to apply.

## Check the output track selection

Go to Settings, then Output. In Recording, confirm the audio track selection includes the track you just enabled. If the recording only writes Track 1 and your game source sits on Track 2, the meter will still move but the file will contain no game audio. Set the recorded tracks to include every track you assigned.

## Run a verification test

Record ten seconds of gameplay with the mic muted. Stop, open the file in a player that shows audio channels, and confirm the game track has a waveform. If it is still flat, reopen Advanced Audio Properties and re-check the Track boxes, because a source can be re-added without them.

## Rollback note

If a change makes things worse, revert the last Output setting first, then the track checkboxes, and retest one change at a time. This keeps the diagnosis controlled.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves while the file stays silent, the issue is likely track routing rather than the source itself, and this is where **obs record only game audio** problems usually hide. For a guided check, [ask for help](/#consult).
