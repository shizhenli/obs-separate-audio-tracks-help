---
title: "OBS Record Only Audio: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS recording only audio when the meter moves but the file has no source audio. Step-by-step checks for track routing, monitoring, and verification."
seo_title: "OBS Record Only Audio: Fix Meter Moves but No Source Audio"
seo_description: "Fix OBS recording only audio when the meter moves but the file has no source audio. Step-by-step checks for track routing, monitoring, and verification."
keywords:
  - "obs record only audio"
date: 2026-12-14T11:02:59+08:00
publishDate: 2026-12-14T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks in OBS Studio, and you are stuck at the audio source is not captured step: the meter moves, but the recorded file has no source audio. This is a routing problem, not a level problem.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Check the source's track assignment

Open the Advanced Audio Properties window (the gear icon in the Audio Mixer). Find the row for the source that shows movement. Under Tracks, confirm the box for the track you expect is checked. If no track is checked, OBS monitors the source but writes nothing to the file. Check the box, then close the window. Result: the source now has at least one track assigned.

## Confirm the recording track is enabled

In Settings > Output > Recording, look at the Track list. The track number you assigned must be enabled there. If Track 2 is unchecked, audio routed to Track 2 is discarded. Enable it and apply. Result: the assigned track is active for recording.

## Check monitoring versus output

In Advanced Audio Properties, set Monitoring to Monitor Off for sources you only need in the recording. Monitoring On does not write audio to the file; it only routes it to your speakers. Result: monitoring no longer masks the real output path.

## Verification test

Record 15 seconds with speech and game sound. Stop, then open the file in a player or editor and inspect each track. If the expected track now contains audio, the fix holds. If it is still silent, note which track is empty and recheck that source's assignment.

## Rollback and recovery

If a change makes things worse, reopen Advanced Audio Properties and restore the previous track checkboxes, then re-enable the original output track. Keep a screenshot of the working layout before further edits. For a controlled diagnosis of your exact setup, [ask for help](/#consult). This **obs record only audio** issue is almost always a track checkbox, not a broken source.
