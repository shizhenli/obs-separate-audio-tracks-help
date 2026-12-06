---
title: "OBS Mac Desktop Audio: Meter Moves but the Recording Is Silent"
description: "On macOS, OBS can show a moving desktop audio meter while the recorded file contains no source audio. Work through these targeted checks to isolate the cause and restore capture."
seo_title: "OBS Mac Capture Desktop Audio: Fix a Silent Recording Track"
seo_description: "On macOS, OBS can show a moving desktop audio meter while the recorded file contains no source audio. Work through these targeted checks to isolate the cause and restore capture."
keywords:
  - "obs mac capture desktop audio"
date: 2026-12-06T09:03:13+08:00
publishDate: 2026-12-06T09:03:13+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and your mic on separate tracks in OBS Studio on a Mac, and at the audio source is not captured step you see the desktop audio meter moving, yet the finished recording has no source audio.

## Confirm what the meter is actually showing

First, separate monitoring from recording. In the Audio Mixer, click the gear next to Desktop Audio and open Advanced Audio Properties. Check that the source is assigned to a track that is enabled in Settings > Output > Recording. If the source sits on a track that is not ticked there, the meter still moves because monitoring is live, but nothing is written to the file. Tick the correct track and note the exact track number.

## Check the macOS capture path

On macOS, desktop audio depends on ScreenCaptureKit or a virtual audio device, depending on your OBS version. In Settings > Audio, confirm Desktop Audio is set to the intended device rather than Disabled. Then in Settings > Output > Recording, verify the recording format and that the track list matches what you enabled above. If you recently changed audio devices, re-select the desktop audio device and apply.

## Verification test

Record ten seconds with the game audible. Stop, then open the file in a player that lets you select audio tracks, or re-import it into OBS as a media source and inspect each track. If the desktop track is now audible, capture is restored. If the meter still moves but the file is silent, the source is being monitored but not routed to the recorded track.

## Rollback note

If a recent change caused this, revert your last audio device or track assignment in Settings and re-test before making further edits, so you keep a known working state.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the track still records silence after these checks, [ask for help](/#consult) with your OBS version and track layout, and we can walk through **obs mac capture desktop audio** step by step.
