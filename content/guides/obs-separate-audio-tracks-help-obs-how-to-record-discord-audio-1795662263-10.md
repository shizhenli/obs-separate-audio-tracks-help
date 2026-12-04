---
title: "OBS Discord Audio Not Captured: Fixing a Meter That Moves but Records Silence"
description: "Fix OBS recording silence when Discord's meter moves: check source routing, track assignment, and run a quick verification test."
seo_title: "OBS Discord Audio Not Captured: Meter Moves, File Silent"
seo_description: "Fix OBS recording silence when Discord's meter moves: check source routing, track assignment, and run a quick verification test."
keywords:
  - "obs how to record discord audio"
date: 2026-12-04T09:03:12+08:00
publishDate: 2026-12-04T09:03:12+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording game and mic on separate tracks, and Discord's meter moves in OBS, but the recorded file has no Discord audio.

## Check the source is actually routed to a recorded track

Open the Advanced Audio Properties window (the gear icon in the Audio Mixer). Find your Discord source and look at its Track checkboxes. At least one track must be checked, and that track must be one OBS actually records. If Discord is only on a track you have excluded from recording, the meter will still move because OBS is monitoring the source, but the file will not contain it. Check Track 2 or whichever track you keep for Discord, then confirm that track is enabled in Settings > Output > Recording > Audio Track.

## Check the source type and device

If Discord is captured through Desktop Audio, make sure the correct output device is selected in Settings > Audio. If you use an application capture source, confirm it points at Discord's process and that Discord is actually playing through that device. A meter can move from a different source than the one you think is selected.

## Verification test

Record 20 seconds while a friend speaks in Discord. Stop, open the file in a player, and solo the Discord track. If you hear the voice, routing is fixed. If the track is silent, note which track was checked and repeat the Advanced Audio Properties check.

## Rollback note

If you changed track assignments, restore your previous track layout before recording anything important, then re-test. For a guided diagnosis of your exact setup, [ask for help](/#consult).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

This is the practical fix for **obs how to record discord audio** when the meter lies.
