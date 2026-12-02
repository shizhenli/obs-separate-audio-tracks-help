---
title: "OBS Audio Source Not Captured: Meter Moves but Recording Is Silent"
description: "Fix OBS recording silence when the audio meter moves but the file has no source audio. Step-by-step checks for track routing, source assignment, and verification."
seo_title: "OBS Audio Source Not Captured: Meter Moves, File Silent"
seo_description: "Fix OBS recording silence when the audio meter moves but the file has no source audio. Step-by-step checks for track routing, source assignment, and verification."
keywords:
  - "obs how to record audio"
date: 2026-12-02T11:02:54+08:00
publishDate: 2026-12-02T11:02:54+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

## Troubleshooting

You are recording a game and mic on separate tracks, and the meter moves, but the recorded file has no source audio. That points to a routing or track-assignment mismatch, not a dead microphone. Before changing anything, open Settings > Output and confirm the recording path and format, then check the Audio tab: each source should have at least one track enabled, and the track numbers must match what you expect. Next, open the Advanced Audio Properties window and verify the source's track checkboxes. A meter can move while the source is assigned only to a track that the output format does not carry, or the source may be routed to a track that is muted in the mix. Interpret results precisely: if the meter moves in the mixer but the file is silent, the source is live but not written to the recorded track. If the meter is flat, the problem is upstream at the source, not the track map. Run a verification test: record ten seconds with the game audio and mic active, stop, and play the file in a player that shows channel activity. If the file is silent, re-open Advanced Audio Properties and enable the correct track for that source, then repeat the test. As a rollback, note your original track checkboxes and output settings before editing so you can restore them if the new map causes overlap or missing channels. For a controlled diagnosis of your exact track layout,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult). This is the practical way to handle **obs how to record audio** when the meter and the file disagree.
