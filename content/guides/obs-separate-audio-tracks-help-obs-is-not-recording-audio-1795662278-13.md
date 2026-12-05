---
title: "OBS Is Not Recording Audio: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS recording silence when the audio meter moves but the recorded file has no source audio. Check track assignments, advanced audio settings, and verify with a short test."
seo_title: "OBS Is Not Recording Audio: Meter Moves, File Silent — Fix"
seo_description: "Fix OBS recording silence when the audio meter moves but the recorded file has no source audio. Check track assignments, advanced audio settings, and verify with a short test."
keywords:
  - "obs is not recording audio"
date: 2026-12-05T11:02:56+08:00
publishDate: 2026-12-05T11:02:56+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, the meter moves, but the recorded file has no source audio. Let's isolate this without changing everything at once.

## Check Track Assignments First

Open the Advanced Audio Properties window (the gear icon in the Audio Mixer). For each source—game and mic—confirm the correct track is checked under Tracks. A common cause of **obs is not recording audio** is a source assigned to a track that is not enabled in Output settings. If the game is on Track 2 but Track 2 is unchecked in Settings > Output > Recording, the file will be silent for that source even though the meter moves.

## Confirm Output Track Selection

In Settings > Output, set Output Mode to Advanced if needed, then open the Recording tab. Under Audio Track, ensure the tracks you assigned are enabled. If only Track 1 is checked, any source on Track 2 or higher will be dropped. Match these checkboxes to your Advanced Audio Properties assignments.

## Verification Test

Record 15 seconds with the game and mic both active. Stop, then open the file in a player that shows track selection (VLC or similar). Confirm each track contains its expected source. If a track is silent, recheck its assignment and the Output track checkbox before recording again.

## Rollback Note

If you changed multiple settings, revert to your last working configuration and adjust one setting at a time. This prevents masking which change restored audio.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the meter still moves while the file stays silent after these checks, [ask for help](/#consult) with your OBS log and a short sample recording.
