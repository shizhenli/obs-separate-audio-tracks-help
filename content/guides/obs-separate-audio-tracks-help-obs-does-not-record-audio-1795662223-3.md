---
title: "OBS Does Not Record Audio: Fixing a Source That Shows a Meter but Records Silence"
description: "Fix OBS not recording audio when the meter moves but the file has no source audio. Check track assignment, advanced audio settings, and run a quick verification test."
seo_title: "OBS Does Not Record Audio: Meter Moves but File Is Silent"
seo_description: "Fix OBS not recording audio when the meter moves but the file has no source audio. Check track assignment, advanced audio settings, and run a quick verification test."
keywords:
  - "obs does not record audio"
date: 2026-11-30T11:02:56+08:00
publishDate: 2026-11-30T11:02:56+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, the meter moves, but the saved file contains no audio from that source.

## Check the source's track assignment

In the Audio Mixer, click the gear next to the silent source and open Advanced Audio Properties. Confirm the source has a checkmark in the track you expect. If it is only on a track your recording output does not include, the meter still moves but the file stays silent. Result to expect: the source is checked on at least one enabled recording track.

## Confirm the recording output tracks

Open Settings, then Output, and select the Recording tab. Under the recording format, check which audio tracks are enabled. A source assigned to track 3 will not appear if only track 1 is recorded. Enable the matching track, then click Apply.

## Verify with a short test recording

Record ten seconds while speaking and playing game audio. Stop, open the file in a player that shows track selection, and confirm each source appears on its own track. If the meter moves but the file is still silent, the source is not reaching the encoder, which is the core reason **obs does not record audio** in this setup.

## Rollback and recovery

If a change makes things worse, reopen Advanced Audio Properties and restore the previous track checkmarks, then re-enable the original output tracks. Keep a note of the working combination before experimenting further.

If the meter still moves while the file stays silent after these checks, stop guessing and get a focused review:

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult).
