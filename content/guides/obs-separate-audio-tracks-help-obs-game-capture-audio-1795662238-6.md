---
title: "OBS Game Capture Audio: Why the Meter Moves but the Recording Has No Source Audio"
description: "Fix OBS game capture audio when the meter moves but the recorded file has no source audio. Check track assignment, advanced audio settings, and verify with a short test recording."
seo_title: "OBS Game Capture Audio Not Recorded: Meter Moves but File Silent"
seo_description: "Fix OBS game capture audio when the meter moves but the recorded file has no source audio. Check track assignment, advanced audio settings, and verify with a short test recording."
keywords:
  - "obs game capture audio"
date: 2026-12-02T09:03:06+08:00
publishDate: 2026-12-02T09:03:06+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and at the audio source is not captured step the meter moves but the recorded file has no source audio. Let's diagnose this in a controlled way.

## Check the source's track assignment

Open the Advanced Audio Properties window (the gear icon in the Audio Mixer). Find your game capture source and look at the Track columns. The meter can move while the source is assigned only to a track you are not recording. Confirm the source has a checkmark on the track you expect, typically Track 1. If it is unchecked everywhere, enable the correct track and apply.

## Confirm the recording track selection

In Settings, Output, Recording, check which tracks are enabled for recording. If only Track 1 is recorded but your game capture is on Track 2, the file will be silent for that source. Match the recorded tracks to the tracks your sources use.

## Verify with a short test

Record ten seconds of gameplay with the meter visible. Stop, open the file in a player that shows track selection, and confirm the game capture track contains audio. If it does not, recheck the two settings above before changing anything else.

## Rollback note

If you changed track assignments and the result is worse, restore your previous Advanced Audio Properties settings and recorded-track selection, then retest one change at a time.

If the meter still moves but the file stays silent, the issue is likely in how the **obs game capture audio** route is assigned rather than the source itself. For a guided review,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult).
