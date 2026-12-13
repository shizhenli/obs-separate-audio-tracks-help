---
title: "OBS Record Discord Audio: Meter Moves but Recording Has No Source Audio"
description: "Fix OBS recording Discord audio when the meter moves but the recorded file has no source audio. Check track assignments, source routing, and verify with a test recording."
seo_title: "OBS Record Discord Audio: Meter Moves but No Source Audio"
seo_description: "Fix OBS recording Discord audio when the meter moves but the recorded file has no source audio. Check track assignments, source routing, and verify with a test recording."
keywords:
  - "obs record discord audio"
date: 2026-12-13T11:02:59+08:00
publishDate: 2026-12-13T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording game and mic on separate tracks, and when you try to **obs record discord audio**, the meter moves but the recorded file has no source audio. This points to a track-routing problem, not a dead source. Work through these checks in order.

## Check Track Assignments

Open the Advanced Audio Properties window (click the gear icon in the Audio Mixer). For your Discord audio source, look at the Track columns. Confirm at least one track is checked, and note which one. If no track is checked, the meter still moves but nothing is written to the file. Check the box for the track you intend to use, then click Close.

## Check Source Routing

In the same window, verify the source is not set to Monitor Only or Monitor and Output in a way that bypasses recording. For a normal capture, leave it on Monitor Off unless you need monitoring. Also confirm the source is not muted at the source level in Discord itself; the OBS meter can move from system audio while Discord outputs to a device OBS cannot capture.

## Verification Test

Record a 10-second clip while speaking in Discord and playing game audio. Stop recording, then open the file in a player that shows track selection. If the track you assigned in Advanced Audio Properties contains the Discord audio, routing is fixed. If the file still has silence on that track, recheck that the correct track number matches your recording output settings under Settings > Output > Recording.

## Rollback and Recovery

If changes make things worse, revert the track checkboxes to their previous state and re-test with a short clip before recording anything long. Keep a backup of your OBS profile so you can restore it if needed.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves but the file stays silent after these checks, [ask for help](/#consult) with your Advanced Audio Properties screenshot and a short test file.
