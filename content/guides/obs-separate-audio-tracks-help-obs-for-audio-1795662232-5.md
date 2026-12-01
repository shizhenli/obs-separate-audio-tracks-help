---
title: "OBS for Audio: Meter Moves but Recorded File Has No Source Audio"
description: "Fix OBS recordings where the audio meter moves but the file has no source audio. Step-by-step checks for track assignment, monitoring, and output routing."
seo_title: "OBS for Audio: Fix Meter Moves but No Source Audio in Recording"
seo_description: "Fix OBS recordings where the audio meter moves but the file has no source audio. Step-by-step checks for track assignment, monitoring, and output routing."
keywords:
  - "obs for audio"
date: 2026-12-01T11:02:59+08:00
publishDate: 2026-12-01T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording gameplay and mic on separate tracks, and the meter moves, but the saved file has no source audio. That points to a routing or track-assignment issue, not a dead microphone. Here is a controlled diagnosis.

## Check Track Assignment in Advanced Audio Properties
Open Edit > Advanced Audio Properties. For each source, confirm the correct track is checked under Tracks. If your mic is on Track 2, the file must contain Track 2. A meter can move while the source is assigned to a track your recording format does not include. Result to interpret: if only Track 1 is checked for all sources, your separate-track goal is not active.

## Confirm Recording Format Includes Multiple Tracks
Go to Settings > Output > Recording. Under Recording Format, choose MKV or MP4, then set Audio Track to include the tracks you assigned (for example, 1 and 2). If Audio Track is set to 1 only, sources on Track 2 will be silent in the file. Result: the meter moves, but the file lacks that source.

## Verify Monitoring and Output Routing
In Advanced Audio Properties, check that Monitoring is set to Monitor Off or Monitor and Output as needed. A source set to Monitor Only will meter but not record. Also confirm the source is not muted in the mixer.

## Verification Test
Record 20 seconds while speaking and playing game audio. Stop, then open the file in a player that shows track selection, or import it into OBS and inspect the tracks. If the mic appears only on Track 2, your assignment is correct. If both sources appear on Track 1, revisit the first check.

## Rollback and Recovery
Before changing settings, duplicate your scene collection (Scene Collection > Duplicate) so you can restore it. If a test fails, reload the duplicate and adjust one setting at a time. For persistent routing issues,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult).

A single **obs for audio** setting mismatch usually explains this symptom; verify track assignment first.
