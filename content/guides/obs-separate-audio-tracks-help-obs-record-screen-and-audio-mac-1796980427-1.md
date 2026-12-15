---
title: "OBS Record Screen and Audio Mac: Why the Meter Moves but the File Has No Source Audio"
description: "Fix OBS on Mac when the audio meter moves but the recorded file has no source audio. Check track assignments, macOS permissions, and run a quick verification test."
seo_title: "OBS Record Screen and Audio Mac: Meter Moves, No Audio in File"
seo_description: "Fix OBS on Mac when the audio meter moves but the recorded file has no source audio. Check track assignments, macOS permissions, and run a quick verification test."
keywords:
  - "obs record screen and audio mac"
date: 2026-12-15T11:02:59+08:00
publishDate: 2026-12-15T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks in OBS on Mac, and the meter moves but the saved file has no source audio. Let's isolate the cause before changing anything else.

## Check Track Assignments First

Open the Advanced Audio Properties for your audio source. Confirm the source is assigned to a track other than Track 1, or that Track 1 is enabled for that source if you expect it in the main mix. In the Output settings, verify the recording track selection includes the track your source uses. If the meter moves but the file is silent, the source is likely routed to a track that is not being written. After changing assignments, note your original settings so you can roll back if the result worsens.

## Verify macOS Audio Capture Permission

On Mac, OBS needs Screen Recording permission to capture desktop audio. Go to System Settings, Privacy & Security, Screen Recording, and confirm OBS is enabled. If it is not, enable it and restart OBS. Then check the source properties: for desktop audio, ensure the correct output device is selected. For your mic, confirm the device is not muted at the OS level and that the input level is above zero.

## Run a Controlled Verification Test

Record 15 seconds while speaking and playing game audio. Stop the recording and open the file in a player that shows track information. If the meter moved during recording but the file is silent, the issue is track routing or permission, not the source itself. If the file now has audio, the fix worked. If not, revert your track changes and test one variable at a time.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

For a guided diagnosis of your exact OBS setup on Mac, [Ask for help](/#consult). This workflow also applies when you **obs record screen and audio mac** and need separate tracks preserved.
