---
title: "OBS Not Recording Mic Audio: When the Meter Moves but Your Mic Track Is Silent"
description: "Fix OBS not recording mic audio when the meter moves but the recorded file has no source audio. Step-by-step checks, verification test, and rollback note."
seo_title: "OBS Not Recording Mic Audio: Fix the Silent Mic Track"
seo_description: "Fix OBS not recording mic audio when the meter moves but the recorded file has no source audio. Step-by-step checks, verification test, and rollback note."
keywords:
  - "obs not recording mic audio"
date: 2026-12-09T09:03:10+08:00
publishDate: 2026-12-09T09:03:10+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You're recording gameplay and your mic on separate tracks, but at the audio source is not captured step you notice the meter moves while the recorded file contains no mic audio. Let's diagnose this in a controlled way.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Confirm the track assignment
Open the Advanced Audio Properties for your microphone source and note which track number has the checkmark. In Settings > Output > Recording, ensure the same track is enabled in the Track list. If the mic is checked on Track 3 but Track 3 is unchecked in output settings, the meter will still move but nothing will be written. Result interpretation: if the track numbers match, move on; if not, align them and retest.

## Check the recording format
Under Output > Recording, confirm the format. Some formats and containers handle multiple tracks differently. If you're using a format that doesn't preserve separate tracks, switch to a compatible one like MKV or MOV, then remux if needed. This is a common cause of **obs not recording mic audio** even when meters look healthy.

## Verify with a short test
Record 10 seconds while speaking continuously. Stop, then open the file in a player that lets you select audio tracks (VLC works well). Switch between tracks. If your voice appears on the expected track, the issue is resolved. If the track is silent, recheck the Advanced Audio Properties and output track list once more.

## Rollback note
If a recent change caused this, revert your last output or audio settings before making further adjustments. Keep a note of the original track configuration so you can restore it quickly.

If the meter still moves but the mic track stays silent after these checks, [ask for help](/#consult) with your track layout and recording format.
