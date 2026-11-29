---
title: "OBS Computer Audio: When the Meter Moves but the Recording Has No Source Audio"
description: "Fix OBS computer audio when the meter moves but the recording has no source audio. Check track assignments, monitoring, and output settings with a controlled test."
seo_title: "OBS Computer Audio Not Captured: Meter Moves, File Silent"
seo_description: "Fix OBS computer audio when the meter moves but the recording has no source audio. Check track assignments, monitoring, and output settings with a controlled test."
keywords:
  - "obs computer audio"
date: 2026-11-29T09:02:37+08:00
publishDate: 2026-11-29T09:02:37+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording game and mic on separate tracks, the meter moves, but the saved file has no source audio.

## Check the Track Assignment First

Open the Advanced Audio Properties for the source (the gear icon in the Audio Mixer). Confirm the source is checked on the track you actually record to. If it is checked on Track 2 but you record only Track 1, the meter still moves because monitoring is independent of track assignment. Result: the meter moves, the file is silent. Fix: check the correct track, or enable that track in Settings > Output > Recording.

## Confirm the Recording Output Mode

In Settings > Output, set the recording format to a container that keeps multiple tracks (MKV or MP4 with multiple audio tracks). If you record to a format that flattens or drops tracks, the source audio never reaches the file. Result: the file plays with only one track or none. Fix: switch to MKV, record a short clip, and inspect the track list.

## Rule Out Monitoring vs. Output

Monitoring lets you hear a source without recording it. If monitoring is on but the source is not assigned to a recorded track, the meter moves and the file is silent. Result: you hear it live, the file does not contain it. Fix: assign the source to a recorded track and disable unnecessary monitoring.

## Verification Test

Record 10 seconds with the game and mic active. Open the file in a player that lists audio tracks (or remux to MP4). Confirm each expected track contains audio. If a track is empty, recheck its assignment.

## Rollback Note

Before changing output settings, export your scene collection. If a change makes things worse, re-import the export to restore the previous state.

If the **obs computer audio** still does not appear in the file after these checks,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult) with your output settings and a track listing.
