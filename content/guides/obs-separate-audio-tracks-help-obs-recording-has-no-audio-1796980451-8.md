---
title: "OBS Recording Has No Audio: Meter Moves but the File Is Silent"
description: "Fix OBS recording with no audio when the meter moves but the file is silent. Check track assignments, source capture, and run a quick verification test."
seo_title: "OBS Recording Has No Audio: Fix the Silent File When Meters Move"
seo_description: "Fix OBS recording with no audio when the meter moves but the file is silent. Check track assignments, source capture, and run a quick verification test."
keywords:
  - "obs recording has no audio"
date: 2026-12-19T09:03:22+08:00
publishDate: 2026-12-19T09:03:22+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, the meters move, but the saved file has no source audio.

## Confirm the source is actually captured

First, verify the source is not muted and is assigned to a track that is recorded. In the Audio Mixer, check the mute icon and the track number under each source. A moving meter only proves the source is being monitored, not that it is written to the file. Open Settings > Output, set Recording to Advanced, and inspect the Track list. Ensure the source's track is enabled there and that the recording format is not set to a container that drops tracks.

Interpretation: if the source shows a track that is disabled in Output, that is your cause. If it shows no track at all, assign one before recording.

## Check the recording path and format

Confirm the output file type. Some formats do not carry multiple audio tracks cleanly. Use a format that supports multitrack audio, then recheck the track mapping. Also confirm the recording output path is writable; a failed write can leave a file with video but no audio.

## Verification test

Record ten seconds with the game and mic active. Stop, open the file in a player that shows audio tracks, and confirm each track has signal. If the file is silent, note which track is empty and compare it to the Output track list.

## Rollback and recovery

If a change made things worse, revert the Output track settings to the previous configuration and re-record a short clip before continuing. Keep the original file untouched so you can compare.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves while the file stays silent, this is the classic **obs recording has no audio** case, and a controlled track-by-track check will isolate it. [Ask for help](/#consult) if you want a second pass over your settings.
