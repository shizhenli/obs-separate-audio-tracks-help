---
title: "OBS Record Audio from One Window: Fixing a Source That Shows Meter but Records Silence"
description: "Fix OBS recording silence from a single window when the meter moves but the file has no source audio. Step-by-step checks for track routing, source assignment, and verification."
seo_title: "OBS Record Audio from One Window: Meter Moves but No Audio in File"
seo_description: "Fix OBS recording silence from a single window when the meter moves but the file has no source audio. Step-by-step checks for track routing, source assignment, and verification."
keywords:
  - "obs record audio from one window"
date: 2026-12-10T11:01:53+08:00
publishDate: 2026-12-10T11:01:53+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and when you try to **obs record audio from one window**, the meter moves but the recorded file has no source audio. This points to a routing or track-assignment issue rather than a dead source. Work through these checks in order.

## Confirm the source is actually assigned to a track

Open the Advanced Audio Properties window (click the gear icon in the Audio Mixer). For the window source, look at the Track columns. A moving meter only proves the source is receiving signal; it does not prove that signal is written to any track. If none of the Track 1–6 boxes are checked for that source, the recording will be silent for it. Check at least one track box and note which number it is.

## Verify the recording track layout

Go to Settings > Output > Recording. Confirm the recording format and that the track count matches what you expect. If you are recording multiple tracks, ensure the window source’s checked track is included in the output. A common mistake is checking Track 2 in Advanced Audio Properties but recording only Track 1 in the output settings.

## Run a short verification test

Record 10 seconds with the window source active and speaking or playing sound. Stop, then open the file in a player that shows track selection, or inspect it with a media tool. If the window source is now audible on its assigned track, the fix is confirmed. If the meter still moves but the file is silent, re-check that the correct track number is enabled in both places.

## Rollback note

If you changed multiple track boxes, revert to your previous layout before retesting so you can isolate which change fixed the issue. Keep a note of the working track assignment.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the source still will not record after these checks, [ask for help](/#consult).
