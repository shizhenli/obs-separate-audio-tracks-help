---
title: "OBS Recording Audio Out of Sync: Fixing a Source That Shows Meters but Records Silence"
description: "Fix OBS recording audio out of sync when the meter moves but your recorded file has no source audio. Step-by-step checks for separate track recordings."
seo_title: "OBS Recording Audio Out of Sync: Meter Moves, File Silent?"
seo_description: "Fix OBS recording audio out of sync when the meter moves but your recorded file has no source audio. Step-by-step checks for separate track recordings."
keywords:
  - "obs recording audio out of sync"
date: 2026-12-18T11:02:59+08:00
publishDate: 2026-12-18T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You're recording game and mic on separate tracks, and the meter moves for a source, but the recorded file has no audio from it—so you're stuck before finishing a controlled diagnosis. Here's how to isolate the failure.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Confirm the track is actually being recorded
Open Settings > Output > Recording and check the Recording Format. If it's set to a container that doesn't support multiple audio tracks (like some MP4 configurations), switch to MKV or MOV. Then inspect the Audio tab: ensure each source has a checkmark under the track you expect (e.g., Track 2 for mic). A meter moving only proves the source is live, not that its track is written.

## Check the source's track assignment
Right-click the source in the Audio Mixer, choose Advanced Audio Properties, and verify the correct track boxes are ticked. If the mic is on Track 1 but you're only monitoring Track 2 in your editor, you'll hear silence. Also confirm no source is set to "Monitor Off" if you're relying on monitoring to judge capture.

## Run a verification test
Record 10 seconds while speaking and playing game audio. Stop, then open the file in a player that shows track selection (VLC: Audio > Audio Track). If the mic track exists but is silent, the issue is track routing; if no track appears, the container dropped it. This is the same class of fault behind many reports of **obs recording audio out of sync** when tracks are misrouted.

## Rollback and recovery
Before changing settings, export your scene collection (Scene Collection > Export). If a change makes things worse, re-import it to restore the previous state. Keep a short test recording as a baseline.

If the track still won't capture after these checks, [Ask for help](/#consult) with your OBS log and a sample file.
