---
title: "OBS Record Screen Audio Mac: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS on Mac when the audio meter moves but the recorded file has no source audio. Step-by-step checks for separate track recordings."
seo_title: "OBS Record Screen Audio Mac: Fix Meter Moves But No Audio in Recording"
seo_description: "Fix OBS on Mac when the audio meter moves but the recorded file has no source audio. Step-by-step checks for separate track recordings."
keywords:
  - "obs record screen audio mac"
date: 2026-12-16T11:02:59+08:00
publishDate: 2026-12-16T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks in OBS on Mac, and the meter moves but the recorded file has no source audio. Before you reinstall anything, let's run a controlled diagnosis.

## Check the Track Assignment First

Open Edit > Advanced Audio Properties. For each source, confirm the track checkboxes match your plan. A common trap: the source is checked on Track 2, but Output > Recording only has Track 1 enabled. If only Track 1 is active, any source not assigned to Track 1 will be silent in the file even though the meter moves. Enable the tracks you assigned, or move the source to an active track.

## Verify the Recording Format

In Settings > Output > Recording, check the recording format. If you are recording to a format that does not support multiple audio tracks, OBS may write only one track. Switch to MKV or MOV for multi-track recordings. Also confirm the audio encoder is set correctly and not disabled.

## Run a Verification Test

Record 15 seconds with the game and mic active. Stop, then play the file in a player that lets you select audio tracks, such as VLC under Audio > Audio Track. If Track 1 is silent but Track 2 has audio, your track assignment is the cause. If all tracks are silent, the issue is upstream in the source or output settings.

## Rollback and Recovery

If a recent change caused this, revert your Output settings to the last known working configuration and re-test. Keep a backup of your scene collection before further edits.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves but the file stays silent after these checks, this is the point to get a second set of eyes on your exact configuration for **obs record screen audio mac**. [Ask for help](/#consult) with your Advanced Audio Properties and Output settings screenshots.
