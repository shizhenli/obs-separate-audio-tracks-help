---
title: "OBS Desktop Audio Not Captured: Meter Moves but Recording Is Silent"
description: "Fix OBS desktop audio that shows a moving meter but records silence, with track routing checks, a verification test, and a rollback note."
seo_title: "OBS Desktop Audio Not Captured: Meter Moves but Recording Is Silent"
seo_description: "Fix OBS desktop audio that shows a moving meter but records silence, with track routing checks, a verification test, and a rollback note."
keywords:
  - "obs desktop audio"
date: 2026-11-29T11:02:34+08:00
lastmod: 2026-11-29T21:23:22+08:00
publishDate: 2026-11-29T11:02:34+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and your mic on separate tracks, and at the audio source is not captured step the meter moves but the saved file has no source audio.

## Check the source's track assignment

Open the mixer, click the gear next to the desktop audio source, and choose Advanced Audio Properties. Confirm the source has at least one track enabled that is also enabled in Settings > Output > Recording. If the source is on track 2 but recording only writes track 1, the meter still moves while the file stays silent. Exact result: a checkmark under a track number that matches an active recording track means routing is correct; no checkmark or a mismatch means the source is not being written.

## Check the recording format and track selection

In Settings > Output > Recording, note whether the format is mkv or mp4 and which tracks are ticked. If you record multiple tracks, the player must support them. Do not conclude that a source was never written just because one player outputs one track: first inspect the file's track list in the player's audio-track menu or with `ffprobe`, then switch to each track. A player can default to track 1 while other tracks exist. Also confirm no filter on the source is set to mute or monitor only.

## Verification test

Record ten seconds with the desktop source playing a known sound. Stop, open the file in a player that lists audio tracks, and switch tracks. If the desktop audio appears on its own track, routing is fixed. If it is absent everywhere, the source is not captured.

## Rollback note

Before changing Advanced Audio Properties, screenshot the track grid. If the fix fails, restore the original checkmarks and re-enable the previous format so your existing workflow keeps recording.

If the meter still moves without source audio after these checks, include the OBS version, output format, a screenshot of Advanced Audio Properties, and the `ffprobe` audio-stream list in your request. [Ask for help](/#consult) with your track grid and output settings so the **obs desktop audio** path can be diagnosed precisely.
