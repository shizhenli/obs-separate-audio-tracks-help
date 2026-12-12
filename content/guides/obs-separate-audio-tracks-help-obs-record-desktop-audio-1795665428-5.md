---
title: "OBS Record Desktop Audio: Why the Meter Moves but the File Has No Source Audio"
description: "Fix OBS desktop audio that shows a moving meter but records silence. Step-by-step checks for track routing, monitoring, and output settings."
seo_title: "OBS Record Desktop Audio: Meter Moves but No Sound in File"
seo_description: "Fix OBS desktop audio that shows a moving meter but records silence. Step-by-step checks for track routing, monitoring, and output settings."
keywords:
  - "obs record desktop audio"
date: 2026-12-12T11:04:00+08:00
publishDate: 2026-12-12T11:04:00+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and the desktop audio meter moves, but the recorded file has no source audio.

## Confirm the track is actually routed

Open the Advanced Audio Properties window (the gear icon in the Audio Mixer). Find your desktop audio source and look at the Track columns. A moving meter only proves the source is receiving sound; it does not prove that track is being written. If the track you expect (for example Track 2) has no checkmark next to the desktop source, OBS will record silence on that track. Check the box for the correct track and close the window.

## Check the recording output mode

Go to Settings > Output. Under Recording, confirm the output mode is Advanced, then open the Recording tab. Verify that the track selection matches the tracks you enabled in Advanced Audio Properties. If you are using a custom output or a remuxed file, confirm the container supports multiple audio tracks. A single-track container can drop the extra tracks.

## Verification test

Record ten seconds of game audio with the meter visible. Stop the recording, then open the file in a player that lets you switch audio tracks, such as VLC (Audio > Audio Track). If the desktop track now plays, the routing was the cause. If it is still silent, note which track number is silent and recheck that source's checkboxes.

## Rollback and recovery

Before changing more settings, export your current profile (Profile > Export) so you can restore it if a change makes things worse. If a recording was already made with the wrong track routing, the missing audio cannot be recovered from that file; re-record after fixing the routing. For a controlled diagnosis of your specific setup, [ask for help](/#consult).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

A quick reminder: when you **obs record desktop audio**, the meter is not the same as the track assignment, so always verify both.
