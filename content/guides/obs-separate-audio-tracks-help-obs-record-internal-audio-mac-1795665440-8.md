---
title: "OBS Record Internal Audio Mac: Meter Moves but the File Has No Source Audio"
description: "Fix OBS on Mac when the meter moves but the recorded file has no source audio. Step-by-step checks for track routing, macOS capture permissions, and a verification test."
seo_title: "OBS Record Internal Audio Mac: Fix Meter Moves but No Source Audio"
seo_description: "Fix OBS on Mac when the meter moves but the recorded file has no source audio. Step-by-step checks for track routing, macOS capture permissions, and a verification test."
keywords:
  - "obs record internal audio mac"
date: 2026-12-14T09:03:19+08:00
publishDate: 2026-12-14T09:03:19+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks in OBS on Mac, the meter moves, but the saved file has no source audio.

## Check the track assignment first

Open Settings > Output, set Output Mode to Advanced, and look at Recording. Confirm the recording format is MKV or MOV and note the Audio Track checkboxes. Then open Edit > Advanced Audio Properties. Each source has a Track column. If your game or mic is assigned only to Track 2 but the recording only writes Track 1, the meter still moves while the file stays silent. Assign each source to a track that is enabled in Output, or enable the track it already uses. Click OK, then restart the recording rather than appending to the old file.

## Confirm macOS capture permission

On Mac, internal audio usually comes through a capture source such as ScreenCaptureKit or a virtual audio device. Open System Settings > Privacy & Security > Screen & System Audio Recording and confirm OBS is allowed. If you use a virtual device, check its own installer and volume. A source can show activity in OBS while the operating system blocks the actual samples.

## Run a verification test

Record 20 seconds with the game sound and mic both active. Stop, then play the file in QuickTime and inspect each track with a tool such as Audacity. If Track 1 is silent but Track 2 has audio, the routing is wrong. If both are silent, revisit the capture permission. If only the mic is missing, check the mic track assignment.

## Rollback and recovery

Before changing settings, duplicate your scene collection. If a change makes things worse, restore the duplicate and re-enable the previous track layout. Keep the old recording; do not overwrite it while testing.

If the meter still moves and the file stays silent after these checks, this is the point to stop guessing about **obs record internal audio mac** behavior and get a second look at your exact track map.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult).
