---
title: "OBS Record Computer Audio: Meter Moves but Recorded File Has No Source Audio"
description: "Fix OBS recording where the computer audio meter moves but the recorded file has no source audio. Step-by-step checks, verification test, and rollback note."
seo_title: "OBS Record Computer Audio: Fix Meter Moves But No Source Audio"
seo_description: "Fix OBS recording where the computer audio meter moves but the recorded file has no source audio. Step-by-step checks, verification test, and rollback note."
keywords:
  - "obs record computer audio"
date: 2026-12-12T09:04:46+08:00
publishDate: 2026-12-12T09:04:46+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording gameplay and mic on separate tracks, and at the audio source is not captured step the meter moves but the recorded file has no source audio. Let's diagnose this in a controlled way.

## Check track assignment for the source

Open OBS Settings > Output > Recording and note which tracks are enabled. Then in the Audio Mixer, click the gear next to your computer audio source and open Advanced Audio Properties. Confirm the source is assigned to at least one enabled track. If the meter moves but the file is silent, the source is often assigned only to a track that is not being recorded. Result interpretation: if the source has no checkmark under any enabled track, that is your cause.

## Check the recording format

If you record to a format that does not support multiple tracks, OBS may flatten or drop tracks. Use MKV or MP4 with multiple audio tracks. Result interpretation: if the file opens with only one audio stream, the format or track setup is the issue.

## Check monitoring and output routing

In Advanced Audio Properties, set the computer audio source to Monitor Off and ensure it is not muted. A muted source can still show a meter in some setups. Result interpretation: if the source is muted, unmute it and re-test.

## Verification test

Record 15 seconds of game audio with the mic muted. Open the file in a player that lets you select audio tracks, or inspect it with a media tool. You should see the computer audio track with a moving waveform. If it is silent, re-check track assignment first.

## Rollback note

Before changing settings, export your OBS profile and scene collection. If a change makes things worse, re-import the backup to restore your previous setup.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

For a guided diagnosis of your **obs record computer audio** setup, [ask for help](/#consult).
