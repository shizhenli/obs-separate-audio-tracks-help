---
title: "OBS Recording No Audio: When the Meter Moves but the File Is Silent"
description: "Fix OBS recording no audio when meters move but the recorded file has no source audio. Step-by-step checks for track routing, source assignment, and a verification test."
seo_title: "OBS Recording No Audio: Meter Moves but File Silent — Fix"
seo_description: "Fix OBS recording no audio when meters move but the recorded file has no source audio. Step-by-step checks for track routing, source assignment, and a verification test."
keywords:
  - "obs recording no audio"
date: 2026-12-19T11:03:01+08:00
publishDate: 2026-12-19T11:03:01+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks in OBS Studio, the meters bounce, but the saved file plays back with no source audio—and you are stuck at the audio source is not captured step.

## Check the recording track assignment

Open Settings > Output, set Output Mode to Advanced, and look at the Recording tab. Under Audio Track, confirm at least one track is ticked. Then open Edit > Advanced Audio Properties and verify each source has a checkmark in the track column you record to. Result interpretation: if a source has no tick in the recorded track, OBS will not write it to the file even though the meter moves.

## Confirm the source is not muted or filtered

In the Audio Mixer, check that no source is muted (speaker icon) and that no filter is set to mute or gate the signal. A meter can still move before a filter, so a muted output after filtering looks identical to a routing error.

## Verify with a short test recording

Record ten seconds while speaking and playing game audio. Play the file back in a media player and inspect the waveform. If the waveform is flat, the track routing is still wrong; if it shows audio, the issue was the track assignment.

## Rollback and recovery

If you changed track settings, note your original configuration before saving. To recover, reset Advanced Audio Properties to your previous track ticks and re-record a test clip rather than editing the old file.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves but the file stays silent, this is a common **obs recording no audio** routing fault, and a controlled diagnosis of your track layout will isolate it. [Ask for help](/#consult) with your Advanced Audio Properties screenshot and output settings.
