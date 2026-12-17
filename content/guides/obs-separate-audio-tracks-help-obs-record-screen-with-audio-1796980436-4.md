---
title: "OBS Record Screen with Audio: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS recording silence when the meter moves but the file has no source audio. Check track assignments, advanced output settings, and verify with a short test recording."
seo_title: "OBS Record Screen with Audio: Meter Moves but No Source Audio"
seo_description: "Fix OBS recording silence when the meter moves but the file has no source audio. Check track assignments, advanced output settings, and verify with a short test recording."
keywords:
  - "obs record screen with audio"
date: 2026-12-17T09:03:18+08:00
publishDate: 2026-12-17T09:03:18+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and the meter moves, but the saved file has no source audio. That points to a track-routing mismatch, not a dead source. Work through this before changing anything else.

## Check Track Assignments in Advanced Audio Properties

Open the mixer, click the gear, and choose Advanced Audio Properties. For each source, confirm the track boxes match your intended layout. A common trap is leaving a source on track 1 while recording only track 2. If the meter moves but the file is silent, uncheck stray boxes and assign the source to the track you actually record.

## Confirm the Output Track Selection

Go to Settings, Output, and switch to Advanced mode if needed. Under Recording, check the track number selected for output. If it is set to a track that no source feeds, the file will be silent even though meters move. Set it to the track that contains your sources, or enable multiple tracks if you need separate files.

## Verify with a Short Test

Record ten seconds while speaking and playing game audio. Stop, then open the file in a player that shows channel activity. If the waveform is flat, recheck the track boxes and output track. If it is present, your **obs record screen with audio** setup is working.

## Rollback Note

If you changed several settings, revert to your last known-good profile before retesting, so one bad toggle does not mask the real cause.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves and the file stays silent, [Ask for help](/#consult) with your Advanced Audio Properties and Output screenshots.
