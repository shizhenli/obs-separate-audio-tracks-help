---
title: "OBS Meter Moves but Recording Has No Source Audio: Fixing the Track Mapping"
description: "Meter moves but recorded file has no source audio? Fix OBS track mapping so your game and mic are captured in the recording."
seo_title: "OBS Meter Moves but No Audio in Recording: Track Mapping Fix"
seo_description: "Meter moves but recorded file has no source audio? Fix OBS track mapping so your game and mic are captured in the recording."
keywords:
  - "obs how to record audio from computer"
date: 2026-12-03T09:03:07+08:00
publishDate: 2026-12-03T09:03:07+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You're recording gameplay and mic on separate tracks, the meter moves, but the file plays back with no source audio. Let's check the track mapping before you re-record.

## Check the Track Assignment

Open Settings > Output. Under Recording, confirm the recording format is MKV or MP4 and that the audio track count matches your setup (usually 2 for game and mic). Then go to Advanced > Audio and verify each source's track checkboxes. The meter shows the source is live, but the file only contains tracks that are both enabled and assigned. If your game source is on Track 1 and mic on Track 2, both must be checked in the mixer's Advanced Audio Properties. A source with no track checked will show a meter but write silence.

## Verify the File's Actual Tracks

Record a 10-second test with both sources active. Open the file in a player that lists audio tracks, such as VLC's Audio > Audio Track menu. If you see only one track, or a track labeled with no audio, the mapping is wrong. If both tracks appear but one is silent, the source is muted or routed incorrectly in the mixer.

## Rollback and Recovery

If you changed track assignments and the recording still fails, revert to a single track for both sources as a safe baseline, confirm audio is present, then split tracks again one at a time. Keep a backup of your scene collection before editing Advanced Audio Properties.

## Verification Test

After fixing the mapping, record 10 seconds and confirm both tracks appear and contain audio in VLC. This confirms **obs how to record audio from computer** is working as expected.

If the meter still moves but the file stays silent,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult) with your OBS log and a sample file.
