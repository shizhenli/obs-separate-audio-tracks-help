---
title: "OBS Record Screen Audio: Meter Moves but Source Audio Is Missing"
description: "Fix OBS recording where the meter moves but the file has no source audio. Check track assignments, advanced audio settings, and run a verification test."
seo_title: "OBS Record Screen Audio: Fix Meter Moves, No Source Audio"
seo_description: "Fix OBS recording where the meter moves but the file has no source audio. Check track assignments, advanced audio settings, and run a verification test."
keywords:
  - "obs record screen audio"
date: 2026-12-16T09:03:16+08:00
publishDate: 2026-12-16T09:03:16+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and at the audio source is not captured step the meter moves but the recorded file has no source audio.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Confirm the track assignment
Open the Advanced Audio Properties window and look at the Tracks row for each source. A moving meter only proves the source is live, not that it is written to a track. If the game or mic has no checkmark under the track you expect, that source is excluded from the recording. Check the box for the intended track, then close the window. Result interpretation: a checked box means the source is routed; an unchecked box means it will be silent in the file even while the meter moves.

## Check the output track count
In Settings, Output, Recording, confirm the audio track count is greater than one when you need separate tracks. If it is set to one, only track 1 is written and other checked tracks are dropped. Set it to two or more, then apply.

## Run a verification test
Record ten seconds with the game and mic active. Stop, then open the file in a player that shows track selection, or inspect it in OBS. Confirm each expected track contains audio. If a track is still empty, recheck its Advanced Audio Properties box and the output track count before changing anything else.

## Rollback note
If you changed track checkboxes or the track count and the result worsens, restore the previous settings exactly and retest one variable at a time. Keep a note of the original values so you can revert cleanly.

If the source still is not captured after these checks, [Ask for help](/#consult) with your Advanced Audio Properties screenshot and output settings. This is the practical path to fix **obs record screen audio** when the meter moves but the file is silent.
