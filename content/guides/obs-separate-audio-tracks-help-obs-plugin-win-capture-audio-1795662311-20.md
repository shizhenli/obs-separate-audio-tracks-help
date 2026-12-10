---
title: "OBS Plugin Win Capture Audio: Meter Moves but the Recording Has No Source Audio"
description: "Fix the OBS plugin win capture audio failure where the meter moves but the recorded file has no source audio, using track routing and a short verification recording."
seo_title: "OBS Plugin Win Capture Audio: Fixing a Source That Records Silence"
seo_description: "Fix the OBS plugin win capture audio failure where the meter moves but the recorded file has no source audio, using track routing and a short verification recording."
keywords:
  - "obs plugin win capture audio"
date: 2026-12-10T09:01:48+08:00
publishDate: 2026-12-10T09:01:48+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and your mic on separate tracks, and at the audio source is not captured step the meter moves but the recorded file has no source audio.

## Confirm the meter is showing the right source

Click the source in the Audio Mixer and watch which meter responds. If the game meter moves but the mic meter stays flat, the wrong device is assigned. Open the source properties and check the device name matches the one you actually speak into or play through. A moving meter only proves OBS receives signal, not that the signal reaches the track.

## Check track assignment before anything else

Open Settings, then Output, then Recording, and look at the track list. In the Advanced Audio Properties window, confirm the source has a checkmark in the track you record to. A source can show activity while being assigned to a track that is not written to the file. If the source is checked only on track 2 and you record track 1, the file will be silent for that source.

## Rule out the plugin path

If you rely on a capture plugin, confirm it is the active capture method and that its audio device is not muted at the Windows level. A plugin can pass video while its audio route stays disconnected. This is the usual place where **obs plugin win capture audio** problems hide, so verify the plugin's own audio setting before changing OBS tracks.

## Verification test

Record 20 seconds while speaking and playing sound. Stop, open the file in a player, and solo each track. If the source appears on the expected track, routing is fixed. If it is still silent, note which track is empty and recheck that single assignment.

## Rollback note

Before changing more settings, export your current profile so you can restore it. If a change makes things worse, reimport that profile and return to the last known state.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the track stays silent after these checks, [ask for help](/#consult).
