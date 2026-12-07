---
title: "OBS Not Recording Audio: When the Meter Moves but the File Is Silent"
description: "Your OBS meter moves but the recording has no source audio? Follow these checks to confirm track routing, encoder settings, and file playback before changing your scene."
seo_title: "OBS Not Recording Audio: Meter Moves but File Silent? Fix It"
seo_description: "Your OBS meter moves but the recording has no source audio? Follow these checks to confirm track routing, encoder settings, and file playback before changing your scene."
keywords:
  - "obs not recording audio"
date: 2026-12-07T11:02:58+08:00
publishDate: 2026-12-07T11:02:58+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, the meters bounce during the session, but the finished file plays back with no source audio. That points to a routing or encoder mismatch rather than a dead microphone, so pause before rebuilding your scene and run one controlled diagnosis.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Confirm the source is actually routed to a recorded track

Open the Advanced Audio Properties window for your scene. For each source you expect to hear, check the Track column. A source can show a healthy meter and still be excluded from every recorded track. If a source has no track ticked, tick the track you intend to record it on, then close the window. Do not tick every track just to test; keep your separate-track layout intact.

## Check the recording encoder and track selection

In Settings, open Output and switch to the Recording tab. Confirm the recording format and encoder you normally use. If you record to a format that does not carry multiple tracks, your separate sources may collapse or drop. Also check that the track selection in the recording settings matches the tracks you ticked. If you recently changed either setting, revert to your previous working configuration before testing again.

## Verification test

Record ten seconds while speaking and playing game audio. Stop the recording, then open the file in a player that exposes track selection, such as VLC, and switch between audio tracks. If the meter moved but a track is silent, the source is still not routed to that track; if all tracks are silent, revisit the encoder and format. This is the point where most people conclude **obs not recording audio**, but the test tells you which layer failed.

## Rollback and recovery

If a settings change caused the silence, restore your prior Output settings and re-tick only the tracks you need. Keep a note of the working configuration so a future change is easy to reverse. If the verification still fails, [ask for help](/#consult) with your track layout and file format.
