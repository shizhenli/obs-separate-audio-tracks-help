---
title: "OBS Record Video and Audio: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS recording video and audio when the meter moves but the file has no source audio. Step-by-step checks for track routing, mixer settings, and a verification test."
seo_title: "OBS Record Video and Audio: Meter Moves but No Source Audio"
seo_description: "Fix OBS recording video and audio when the meter moves but the file has no source audio. Step-by-step checks for track routing, mixer settings, and a verification test."
keywords:
  - "obs record video and audio"
date: 2026-12-17T11:03:01+08:00
publishDate: 2026-12-17T11:03:01+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording gameplay and mic on separate tracks, and the meter moves, but the recorded file has no source audio. That points to a routing or track-assignment issue, not a dead microphone. Let's diagnose it in order.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Check the source's track assignment
Open the advanced audio properties for the source (the gear icon in the audio mixer). Confirm the source is assigned to a track other than the one you expect, and that at least one track is checked. If no track is checked, the meter still moves but nothing is written. Interpretation: an unchecked track means silence in the file.

## Check the recording track selection
In Settings > Output > Recording, look at the track checkboxes. If only Track 1 is enabled but your source is routed to Track 2, the file will lack that source. Enable the track that matches your source assignment. Interpretation: mismatched track numbers produce a silent file even with active meters.

## Check the mixer and monitoring
Confirm the source is not muted and its fader is up. Also check that you are not monitoring only, with the source excluded from the output mix. Interpretation: a muted or zero-fader source can still show meter activity in some configurations.

## Verification test
Record a short 10-second clip while speaking and playing game audio. Stop recording, then open the file in a player that shows track selection, or inspect it with a media tool. Confirm each expected track contains audio. If a track is silent, revisit the assignment above.

## Rollback and recovery
Before changing more settings, export your current profile and scene collection. If a change makes things worse, reimport the backup to return to a known state. For a controlled diagnosis of your **obs record video and audio** setup, [Ask for help](/#consult).
