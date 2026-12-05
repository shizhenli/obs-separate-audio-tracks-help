---
title: "OBS Screen Recording With Audio: When the Meter Moves but the File Is Silent"
description: "Fix OBS screen recordings where the audio meter moves but the file has no source audio. Step-by-step checks for track routing, monitoring, and a verification test."
seo_title: "OBS How to Record Screen With Audio: Fix Silent Source Audio"
seo_description: "Fix OBS screen recordings where the audio meter moves but the file has no source audio. Step-by-step checks for track routing, monitoring, and a verification test."
keywords:
  - "obs how to record screen with audio"
date: 2026-12-05T09:03:07+08:00
publishDate: 2026-12-05T09:03:07+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and OBS meters move, but the saved file has no source audio. This is a routing or track-assignment problem, not a capture problem. Here is a controlled diagnosis.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Check the track assignment first
Open Settings > Output > Recording and confirm the recording format and encoder. Then open the Advanced Audio Properties (gear icon in the Audio Mixer). For each source, verify the track columns. A source can meter on the mixer while being written to a track you are not listening to. If your game is on track 2 and mic on track 3, but your player only plays track 1, the file will sound silent even though tracks exist. Set the tracks you need to the same numbered columns you intend to use, and note which track is which.

## Check monitoring and output routing
In Advanced Audio Properties, confirm monitoring is off for sources you do not want to hear, and that no source is set to "Monitor Only." A source set to monitor-only will meter but not record. Also confirm the correct audio device is selected under Settings > Audio for each source.

## Run a verification test
Record 15 seconds while speaking and playing game audio. Stop, then open the file in a player that shows track selection, such as VLC under Audio > Audio Track. If tracks exist but are silent, your track mapping is wrong. If only one track exists, the encoder is mixing down. Adjust and re-record.

## Rollback and recovery
Before changing more settings, export your current profile (Profile > Export) so you can restore it. If a test recording fails, re-import the profile and change one setting at a time. For persistent cases, [ask for help](/#consult) with your track layout and file details. Following this order restores the expected outcome for **obs how to record screen with audio** without guessing.
