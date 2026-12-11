---
title: "OBS Record Audio Only: When the Meter Moves but the File Has No Source Audio"
description: "Troubleshoot OBS when the audio meter moves but the recorded file has no source audio. Check track assignments, advanced audio settings, and recording format to restore your separate tracks."
seo_title: "OBS Record Audio Only: Fixing a Source That Shows Meters but Records Silence"
seo_description: "Troubleshoot OBS when the audio meter moves but the recorded file has no source audio. Check track assignments, advanced audio settings, and recording format to restore your separate tracks."
keywords:
  - "obs record audio only"
date: 2026-12-11T11:02:59+08:00
publishDate: 2026-12-11T11:02:59+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You're recording game and mic on separate tracks, and at the audio source is not captured step you notice the meter moving but the saved file has no source audio.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Check Track Assignments First

Open the Audio Mixer, click the gear next to the affected source, and choose Advanced Audio Properties. In the Tracks row for that source, confirm the track you intend to record is checked. If only track 1 is enabled for the game and mic but your recording format expects separate tracks, the meter still moves because monitoring is live, yet the file can end up without that source. Interpretation: a checked box means the source is routed to that track; an unchecked box means it is monitored but not written.

## Confirm the Recording Format

Go to Settings > Output and check the Recording tab. If the format is set to a container that does not preserve multiple tracks, switch to MKV or MOV, then remux to MP4 afterward if needed. A format mismatch can produce a file that plays only one track, making it look like the source was never captured.

## Verification Test

Record ten seconds with the game and mic both active, then open the file in a player that exposes track selection, such as VLC under Audio > Audio Track. If the missing source appears on its own track, routing is fixed. If it is still absent, recheck Advanced Audio Properties for that exact source.

## Rollback Note

If a change makes things worse, revert the last Output or Advanced Audio Properties edit before testing again. For a controlled diagnosis of your **obs record audio only** setup, [ask for help](/#consult).
