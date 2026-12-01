---
title: "OBS Doesn't Record Audio: Meter Moves but the File Has No Source Audio"
description: "Fix OBS not recording audio when the meter moves but the recorded file has no source audio. Check track assignments, advanced audio settings, and run a quick verification test."
seo_title: "OBS Doesn't Record Audio: Meter Moves but File Is Silent"
seo_description: "Fix OBS not recording audio when the meter moves but the recorded file has no source audio. Check track assignments, advanced audio settings, and run a quick verification test."
keywords:
  - "obs doesn t record audio"
date: 2026-12-01T09:03:05+08:00
publishDate: 2026-12-01T09:03:05+08:00
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You are recording a game and mic on separate tracks, the meter moves, but the recorded file has no source audio, and you are stuck at the audio source is not captured step before a controlled diagnosis is complete.

## Confirm the meter is the right meter

Watch the source meter in the Audio Mixer while the game and mic are active. If it moves, OBS is receiving the signal. The failure is downstream: the source is not being written to a track. Do not adjust volume or filters yet.

## Check track assignments

Open Settings, then Output, and confirm the recording format is one that supports multiple tracks. In Advanced Audio Properties, verify each source has a checkmark under a track you actually record. A common cause of **obs doesn t record audio** is a source checked only on a track that is not enabled in the recording output. Enable the matching track and apply.

## Check the output track list

In Output settings, confirm the recording track list includes the tracks you assigned. If the list is empty or limited to track 1, sources on other tracks will be silent in the file even though the meter moves. Set the list to include every track in use.

## Verification test

Record ten seconds with the game and mic active. Stop, open the file in a player that shows track selection, and confirm both tracks contain audio. If one is silent, recheck that source's track checkboxes and the output track list.

## Rollback and recovery

Before changing more settings, export your current profile so you can restore it. If a change makes things worse, reimport that profile and retest one variable at a time. For a guided diagnosis,

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

[Ask for help](/#consult).
