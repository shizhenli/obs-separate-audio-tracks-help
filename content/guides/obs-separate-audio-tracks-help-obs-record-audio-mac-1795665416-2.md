---
title: "OBS Record Audio Mac: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS on Mac when the audio meter moves but your recording has no source audio. Step-by-step checks for track routing, output settings, and a verification test."
seo_title: "OBS Record Audio Mac: Meter Moves but No Source Audio in File"
seo_description: "Fix OBS on Mac when the audio meter moves but your recording has no source audio. Step-by-step checks for track routing, output settings, and a verification test."
keywords:
  - "obs record audio mac"
date: 2026-12-11T09:03:16+08:00
publishDate: 2026-12-11T09:03:16+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks in OBS on Mac, and at the audio source is not captured step the meter moves but the saved file has no source audio.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Check track routing first
Open the Advanced Audio Properties window (the gear icon in the Audio Mixer). For each source, confirm the correct track is checked under Tracks. A source can show activity in the meter while being assigned to a track you are not recording. If the game is on Track 2 and the mic on Track 3, make sure those boxes are ticked. Untick any track you do not need to avoid confusion.

## Confirm output track selection
Go to Settings > Output. In the Recording section, check the Track selection. If only Track 1 is enabled, sources assigned to other tracks will be silent in the file. Enable every track you assigned in the previous step. On Mac, also verify the recording format supports multiple tracks; MKV and MOV do, while some compressed formats do not.

## Verify with a short test recording
Record ten seconds while speaking and playing game audio. Stop, then open the file in a player that shows track information, or remux it to MP4 in OBS (File > Remux Recordings). If the meter moved but the file is silent, the track assignment is still wrong. If audio appears now, the issue was output track selection.

## Rollback note
If you changed several settings, revert to your last working profile via Profile > Duplicate before testing again, so a single variable changes at a time.

For a controlled diagnosis of your **obs record audio mac** setup, [ask for help](/#consult).
