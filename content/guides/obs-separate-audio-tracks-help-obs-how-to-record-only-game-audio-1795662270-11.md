---
title: "OBS How to Record Only Game Audio: Fixing a Source That Shows Meters but Records Silence"
description: "Fix OBS recording silence when the meter moves: check track assignments, advanced audio properties, and run a quick verification test to restore game audio capture."
seo_title: "OBS How to Record Only Game Audio: Meter Moves but No Sound in File"
seo_description: "Fix OBS recording silence when the meter moves: check track assignments, advanced audio properties, and run a quick verification test to restore game audio capture."
keywords:
  - "obs how to record only game audio"
date: 2026-12-04T11:03:01+08:00
publishDate: 2026-12-04T11:03:01+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, and at the audio source is not captured step the meter moves but the recorded file has no source audio, so you need a controlled diagnosis before changing anything else.

## Check track assignments first
Open the mixer, click the gear next to your game source, and choose Advanced Audio Properties. In the Tracks row for that source, confirm at least one track is checked and that it matches the track enabled in Settings > Output > Recording. If the source has no track checked, OBS meters it but writes nothing. Interpretation: no checkmark equals silent file; a checkmark on a track not enabled in output also equals silence.

## Confirm the output track setting
In Settings > Output > Recording, note which track or tracks are enabled. A common trap is enabling Track 1 only while the game source sits on Track 2. Enable the track that holds the game source, or move the source to the enabled track. Do not enable every track just to test; keep mic and game separate as intended.

## Run a verification test
Record ten seconds of gameplay with the mic muted. Stop, open the file in a player or editor, and inspect the audio channels. Expected result: the game track contains audible game sound and the mic track is silent. If the game track is still silent, recheck the source's track checkboxes and the output track setting together.

## Rollback note
If you changed multiple track settings, revert to your previous configuration before retesting so you can isolate which change fixed or broke capture. This keeps your separate-track layout intact.

For a guided check of your exact setup, see

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult). Following these steps restores the expected outcome: the audio source is captured, and your **obs how to record only game audio** workflow records game sound on its own track.
