---
title: "OBS Discord Audio: Meter Moves but Recording Is Silent"
description: "Diagnose why OBS meters move for Discord audio while the recording stays silent, then fix track routing, monitor-only sources, and encoder settings safely."
seo_title: "OBS Discord Audio Silent in Recording: Track Routing Fix"
seo_description: "Diagnose why OBS meters move for Discord audio while the recording stays silent, then fix track routing, monitor-only sources, and encoder settings safely."
keywords:
  - "obs how to record discord audio"
date: "2026-12-04T09:03:12+08:00"
publishDate: "2026-12-04T09:03:12+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

## Why Discord Audio Shows on the Meter but Not in the File

If you are working out **obs how to record discord audio** and the mixer meter bounces during a call while the finished file plays back silent, the most common root cause is track routing: the Discord source is assigned to an audio track that the recording encoder is not writing, or it is set to Monitor Only so it never reaches the output at all. The meter reflects the source's live signal, not what the encoder receives, which is why the two can disagree.

This guide walks through the checks in the order that resolves the problem fastest, from the mixer and Advanced Audio Properties to the encoder track selection and the log file.

## Quick Triage: Match the Symptom to the Cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Discord meter moves, file is fully silent | Source set to Monitor Only, or assigned to a track the encoder does not record | Advanced Audio Properties: Tracks column and Audio Monitoring dropdown |
| Discord audible in your headphones but missing from the file | Monitoring enabled, output track unchecked | Right-click source > Advanced Audio Properties > Tracks |
| Other sources record fine, only Discord is missing | Discord source on Track 2+ while encoder records Track 1 only | Settings > Output > Recording > Audio Track |
| File has audio but Discord is very quiet | Source fader low, or Discord output volume low in Windows/macOS mixer | Mixer fader and OS volume mixer |
| Discord missing only on some recordings | Scene or profile switched, source not in the active scene | Scene list and source visibility |

## Diagnostic Steps: Confirm Where the Signal Stops

Work through these in order. Each step narrows the fault to one layer: source, routing, or encoder.

1. **Confirm the source type.** In OBS, open the Sources list. Discord audio is usually captured by Application Audio Capture (Windows 10 2004+), Audio Output Capture (desktop audio), or a virtual cable. Note the exact source name.
2. **Open Advanced Audio Properties.** Right-click the source and choose *Advanced Audio Properties*, or use the mixer's three-dot menu. Check two columns: **Tracks** (which numbered tracks the source feeds) and **Audio Monitoring** (should be *Monitor Off* for recording).
3. **Check the encoder's track selection.** Go to *Settings > Output*, set Output Mode to *Advanced* if needed, then under the *Recording* tab look at **Audio Track**. If it reads *Track 1* and Discord is only checked on Track 2, the file will not contain Discord.
4. **Verify the source is in the active scene.** A source that exists in the Sources dock but is not in the current scene will not be captured. Check the eye icon and scene selection.
5. **Inspect the log.** OBS writes a log per session. On Windows it lives at `%APPDATA%\obs-studio\logs\`; on macOS at `~/Library/Application Support/obs-studio/logs/`; on Linux at `~/.config/obs-studio/logs/`. Search for the source name and track assignments:

```bash
# macOS / Linux: find the newest log and grep for audio routing
grep -iE "audio|track|discord|monitor" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)

# Windows PowerShell
Select-String -Path "$env:APPDATA\obs-studio\logs\*.txt" -Pattern "audio|track|discord|monitor" | Select-Object -Last 40
```

6. **Reproduce in isolation.** Mute every source except Discord, record 15 seconds, and play the file back. If the file is silent, the fault is routing or monitoring, not the Discord client.

If the source is Application Audio Capture specifically, the [OBS Application Audio Capture troubleshooting guide](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/) covers capture-hook failures that look identical to routing faults.

## Safe Repair Steps and Verification

Make one change at a time so you can tell which fix worked.

1. **Set monitoring to off.** In Advanced Audio Properties, set Discord's *Audio Monitoring* to *Monitor Off*. Monitoring routes audio to your speakers, not necessarily to the recording.
2. **Enable the correct track.** Tick the track the encoder records (usually Track 1). If you want separate Discord audio for editing, tick Track 1 and Track 2, then set the encoder to record both.
3. **Align the encoder.** In *Settings > Output > Recording*, confirm **Audio Track** matches the track you ticked. For multi-track files, choose *Tracks 1,2* or the equivalent.
4. **Raise the fader if needed.** Bring the Discord fader to 0 dB and check the OS volume mixer for the Discord app.
5. **Re-add the source if it is stale.** Remove and re-add the Application Audio Capture source, then re-select Discord from the dropdown.

**Verification pass condition:** Record a 20-second clip with Discord active. Play it back in a player that shows per-channel audio, or open it in an editor. The Discord track must show a moving waveform and audible speech. If the file is still silent, revert to the previous settings and re-check the log.

**Backup and rollback:** Before editing, copy your profile and scene collection. They live in `%APPDATA%\obs-studio\basic\profiles\` and `%APPDATA%\obs-studio\basic\scenes\` on Windows, and in `~/Library/Application Support/obs-studio/basic/` on macOS. To roll back, close OBS, restore the copied folders, and reopen. Keep the old profile until the new recording verifies.

If the problem persists across profiles, the [best audio settings for OBS recording guide](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/) covers encoder and sample-rate mismatches that can silence a track.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## FAQ: Discord Audio in OBS

### Why does the Discord meter move but the recording is silent?

The meter shows the source's live signal before the encoder. If the source is set to Monitor Only or assigned to a track the encoder does not record, the meter still moves while the file stays silent. Check Advanced Audio Properties and the Recording tab's Audio Track setting.

### How do I record Discord audio on a separate track in OBS?

In Advanced Audio Properties, tick Track 2 for the Discord source and leave Track 1 for your microphone. Then set *Settings > Output > Recording > Audio Track* to *Tracks 1,2*. The result is a multi-track file you can split in an editor.

### Does OBS capture Discord audio without a virtual cable?

On Windows 10 2004 and later, Application Audio Capture can record Discord directly. On macOS, desktop audio capture requires a virtual audio device or the system audio capture method supported by your OBS version. If capture fails, see the [Audio Output Capture guide](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/).

### Why is Discord audio missing only in some recordings?

Usually a scene or profile switch moved the source out of the active scene, or the encoder track setting changed between sessions. Compare the log files from a working and a silent recording to spot the difference.

## When to Escalate

If you have verified track routing, monitoring, encoder selection, and the log, and Discord still will not record, the issue may involve driver-level capture hooks or a complex multi-device setup. The [diagnostic kit](/diagnostic-kit/) covers deeper capture inspection, and you can [request a consultation](/#consult) if you need help mapping a specific environment.
