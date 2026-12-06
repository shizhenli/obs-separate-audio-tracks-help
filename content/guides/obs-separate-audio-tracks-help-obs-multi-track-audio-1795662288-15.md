---
title: "OBS Multi Track Audio: Source Meter Moves but Recording Has No Audio"
description: "Fix OBS multi track audio when the meter moves but the recorded file has no source audio. Check track assignments, advanced output settings, and run a verification test."
seo_title: "OBS Multi Track Audio: Meter Moves but No Source Audio Recorded"
seo_description: "Fix OBS multi track audio when the meter moves but the recorded file has no source audio. Check track assignments, advanced output settings, and run a verification test."
keywords:
  - "obs multi track audio"
date: 2026-12-06T11:02:59+08:00
publishDate: 2026-12-06T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and OBS shows a moving meter for the source, but the finished file has no audio from that source.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Check Track Assignments First

Open the source's properties and look at the Audio section. Under Tracks, confirm the source is assigned to the track you expect. A source can meter correctly while being assigned only to a track that your recording output does not include. If the source is on Track 2 but your recording only writes Track 1, the meter will still move and the file will be silent for that source. Assign the source to the intended track and keep a note of the original assignment so you can roll back if needed.

## Confirm the Output Track Selection

Go to Settings, then Output, and switch to Advanced mode if you are using it. In the Recording tab, check the Track selection. The tracks enabled here must match the tracks your sources are assigned to. If Track 2 is unchecked in the output, no source on Track 2 will be written. Enable the needed tracks, then apply the change.

## Run a Verification Test

Record 15 seconds with the game audio and mic both active. Stop the recording and inspect the file in a player that shows track information, or reimport it into OBS. Confirm each expected track contains audio. If a track is still empty, revisit the source assignment and output track selection together, since a mismatch between them is the usual cause of this **obs multi track audio** failure.

## Recovery Note

If you changed assignments and the result is worse, restore the original track numbers and output selections before continuing. For a guided diagnosis, [ask for help](/#consult).
