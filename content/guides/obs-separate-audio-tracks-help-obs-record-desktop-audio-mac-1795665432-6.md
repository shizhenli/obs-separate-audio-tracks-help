---
title: "OBS Record Desktop Audio Mac: Fixing a Meter That Moves but Records Silence"
description: "Fix OBS on Mac when the desktop audio meter moves but the recording has no source audio. Step-by-step checks, verification test, and rollback note."
seo_title: "OBS Record Desktop Audio Mac: Meter Moves but No Sound in File"
seo_description: "Fix OBS on Mac when the desktop audio meter moves but the recording has no source audio. Step-by-step checks, verification test, and rollback note."
keywords:
  - "obs record desktop audio mac"
date: 2026-12-13T09:03:15+08:00
publishDate: 2026-12-13T09:03:15+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks in OBS on Mac, and the desktop audio meter bounces during the session, yet the saved file plays back with no source audio.

## Confirm the track assignment before changing anything

Open Settings > Output, set Output Mode to Advanced, and look at the Recording tab. Under Audio Track, note which track is ticked. Then open Edit > Advanced Audio Properties. Find your desktop audio source and check the Track column. The track ticked for recording must also be ticked for that source. If the meter moves in the mixer but the source's track box is empty, OBS is monitoring it but not writing it. Tick the matching track and leave the others as they were.

## Check the Mac capture path

On macOS, desktop audio is captured through ScreenCaptureKit or a virtual device, not a native loopback. In Sources, confirm the desktop audio source is active and not muted. In System Settings > Privacy & Security > Screen Recording, make sure OBS is allowed; if it was recently toggled, quit OBS fully and reopen it. A meter can move from cached routing while the capture permission is stale.

## Verification test

Record 20 seconds with game sound and speech. Stop, then open the file in QuickTime and use Window > Show Audio Track to inspect each track. If the desktop track is silent while the mic track has audio, revisit the Advanced Audio Properties tick boxes. This is the exact result that tells you whether **obs record desktop audio mac** is writing to the wrong track.

## Rollback note

If a change makes things worse, revert the track tick boxes and permission toggle to their previous state, then restart OBS. Keep a copy of the original recording before re-encoding.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the track still records silence after these checks, [ask for help](/#consult).
