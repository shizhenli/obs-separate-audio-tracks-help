---
title: "OBS Recording Audio Delay: When the Meter Moves but the File Has No Source Audio"
description: "Fix OBS recording audio delay where the meter moves but the recorded file has no source audio. Step-by-step checks for track routing, sync offset, and verification."
seo_title: "OBS Recording Audio Delay: Fix Meter Moves but No Source Audio"
seo_description: "Fix OBS recording audio delay where the meter moves but the recorded file has no source audio. Step-by-step checks for track routing, sync offset, and verification."
keywords:
  - "obs recording audio delay"
date: 2026-12-18T09:03:15+08:00
publishDate: 2026-12-18T09:03:15+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording game and mic on separate tracks in OBS, and the meter moves during recording, but the saved file has no source audio. This is a track-routing or sync-offset issue, not a dead source. Follow these checks in order and stop at the first result that matches.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Check track assignment and output mode
Open Settings > Output. Confirm Output Mode is Advanced, then open the Recording tab. Under Audio Track, note which track number is selected. Now go to Edit > Advanced Audio Properties. For each source (game and mic), verify the Track column has the same number checked as the recording track. If a source has no track checked, OBS meters it but writes nothing. Result: if no box is checked for a source, that is your cause. Check it, then re-record a ten-second test.

## Check sync offset and filter order
In Advanced Audio Properties, look at the Sync Offset column for each source. A large positive or negative value can push audio outside the recorded segment, which can appear as missing audio and contribute to an **obs recording audio delay** in playback. Set both sources to 0 ms for this test. Also open the Filters dialog for each source and temporarily disable any VST or noise-suppression filter. Result: if audio returns with filters off, re-enable them one at a time to find the culprit.

## Verification test
Record fifteen seconds with the game and mic both active. Play the file in a player that shows track selection, such as VLC under Audio > Audio Track. Confirm each track contains its source. If a track is silent, return to Advanced Audio Properties and recheck that source's track box.

## Rollback and recovery
Before changing more settings, export your current profile via Profile > Export. If a change makes things worse, import that profile to restore the previous state. If the source still records silence after these checks, [Ask for help](/#consult) with your OBS log and a sample file.
