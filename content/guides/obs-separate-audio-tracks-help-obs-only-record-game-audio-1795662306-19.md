---
title: "OBS Only Record Game Audio: Why the Meter Moves but the File Has No Source Audio"
description: "Fix OBS recording game audio when the meter moves but the file has no source audio. Step-by-step checks for track routing, monitoring, and output settings."
seo_title: "OBS Only Record Game Audio: Meter Moves but File Is Silent"
seo_description: "Fix OBS recording game audio when the meter moves but the file has no source audio. Step-by-step checks for track routing, monitoring, and output settings."
keywords:
  - "obs only record game audio"
date: 2026-12-09T11:03:02+08:00
publishDate: 2026-12-09T11:03:02+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

## Troubleshooting

You are recording a game and mic on separate tracks, and OBS shows a moving meter for the game source, but the recorded file contains no game audio. Before changing anything, confirm which stage is failing: capture, routing, or encoding. First, check the Audio Mixer: does the game source meter move while the game is playing? If yes, capture is working. Next, open Settings > Output, set Output Mode to Advanced, and look at the Recording tab. Under Audio Track, note which track is selected for recording. Then open Edit > Advanced Audio Properties and confirm the game source has a checkmark in that same track column. If the game source is only checked on Track 2 while recording uses Track 1, the meter moves but the file gets silence. A common cause of **obs only record game audio** issues is exactly this mismatch between the source's track assignment and the recording track. Also verify the game source is not set to Monitor Off with a muted output device, and that no filter is silencing it. Run a verification test: record 15 seconds of gameplay with the mic muted, stop, and play the file in a player that shows track selection. If the file has audio, routing is fixed. If it is still silent, switch the recording track to the one the game source uses and repeat. Before editing Advanced Audio Properties, screenshot your track matrix so you can restore it if another source goes missing. If these checks do not isolate the cause, [ask for help](/#consult) with your Output settings and track matrix.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")
