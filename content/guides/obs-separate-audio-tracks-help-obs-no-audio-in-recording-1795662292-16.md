---
title: "OBS No Audio in Recording: When the Meter Moves but the File Is Silent"
description: "Fix OBS no audio in recording when the meter moves but the saved file has no source audio. Check track assignments, advanced audio settings, and verify with a short test recording."
seo_title: "OBS No Audio in Recording: Fix a Moving Meter With Silent File"
seo_description: "Fix OBS no audio in recording when the meter moves but the saved file has no source audio. Check track assignments, advanced audio settings, and verify with a short test recording."
keywords:
  - "obs no audio in recording"
date: 2026-12-07T09:03:15+08:00
publishDate: 2026-12-07T09:03:15+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, the meter moves in OBS, but the saved file has no source audio.

## Check the track assignment first

Open the Advanced Audio Properties panel (the gear next to the Audio Mixer). For each source, confirm the track boxes match your intended layout. A common cause is a source routed only to Track 2 while your recording output captures Track 1. If the meter moves but the file is silent, the source is reaching the mixer but not the track being written. Set the source to the track you actually record, then apply.

## Confirm the recording output tracks

In Settings, Output, Recording, check the audio track selection. If only Track 1 is enabled there, any source assigned elsewhere will be missing from the file. Enable the tracks you assigned in Advanced Audio Properties. This is the step where **obs no audio in recording** usually resolves, because the meter and the file are finally reading the same track.

## Run a verification test

Record 10 seconds while speaking and playing game audio. Stop, then play the file in a player that shows channel meters. If the meter moves and you hear both sources, the track mapping is correct. If the file is still silent, re-open Advanced Audio Properties and confirm no source is muted or set to Monitor Only.

## Rollback note

If a change makes things worse, revert the track boxes and output track selection to their previous values before testing again. Keep a note of the original layout so you can restore it.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves while the file stays silent after these checks, [ask for help](/#consult) with your track layout and output settings.
