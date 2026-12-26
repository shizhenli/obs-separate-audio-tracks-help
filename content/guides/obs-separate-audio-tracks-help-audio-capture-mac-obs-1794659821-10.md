---
title: "OBS Audio Capture on Mac: Fix Missing Desktop Sound in Recordings"
description: "Diagnose why OBS on macOS shows desktop audio meters but records silence, then fix track routing, permissions, and output settings safely."
seo_title: "OBS Audio Capture on Mac: Fix Missing Desktop Sound"
seo_description: "Diagnose why OBS on macOS shows desktop audio meters but records silence, then fix track routing, permissions, and output settings safely."
keywords:
  - "audio capture mac obs"
date: "2026-11-17T10:02:31+08:00"
publishDate: "2026-11-17T10:02:31+08:00"
lastmod: "2026-12-26T23:25:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

The OBS mixer shows desktop audio moving, but the finished recording plays back silent. On macOS the most common root cause is not a broken capture device: it is a mismatch between the source that is metering and the track that is actually written to the file, usually combined with a macOS screen-recording permission that was granted before the audio source existed.

This guide covers **audio capture mac obs** as it behaves on Apple Silicon and Intel Macs running OBS Studio 30 or later, including the ScreenCaptureKit-based macOS Audio Capture source. It focuses on the gap between a live meter and a silent file, not on general level balancing.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Desktop source meters in OBS, file is silent, single-track recording | Source is routed to Track 2+ only, while the recording writes Track 1 | Settings > Output > Recording > Audio Track |
| Desktop source meters, file silent, multi-track recording | The track you imported into the editor is empty; the audio sits on another track | Open the file in a player that lists tracks, or check Advanced Audio Properties |
| Meter moves only while OBS is focused, then drops | macOS Audio Capture source is bound to a specific app or window that stops rendering | Source properties > Application/Window selection |
| Meter moves, file silent after a macOS update | Screen Recording permission for OBS was reset or not re-granted | System Settings > Privacy & Security > Screen & System Audio Recording |
| Meter moves, file silent, only on one scene | Scene-specific audio routing or a muted track in that scene's source list | Advanced Audio Properties per scene |
| Meter moves, file silent, but monitoring is audible | Monitoring device is set, output track is not | Settings > Audio > Monitoring Device vs. track assignment |

## Reproduce the fault before changing anything

Do not fix a problem you have not isolated. Record 20 seconds of known audio and confirm the failure is reproducible.

1. Open OBS and confirm the desktop source is present in the mixer and moving.
2. Play a tone or music with a visible waveform.
3. Start a short recording to a known folder, for example `~/Movies/obs-test.mkv`.
4. Stop the recording and inspect the file outside OBS.

Use `ffprobe` to list the audio streams and their channel layout. This tells you whether the file contains audio at all, which is the first fork in the diagnosis.

```bash
# List streams in the recording
ffprobe -hide_banner -show_streams ~/Movies/obs-test.mkv | grep -E "codec_type|channels|sample_rate"

# Measure loudness per stream (stream 0 = video, 1 = first audio)
ffmpeg -hide_banner -i ~/Movies/obs-test.mkv -map 0:a:0 -af volumedetect -f null - 2>&1 | grep -E "mean_volume|max_volume"
```

If `ffprobe` reports no audio stream, the recording never wrote audio. If it reports an audio stream but `volumedetect` shows `mean_volume: -91.0 dB`, the stream exists and is silent. Those two results lead to different fixes.

OBS also writes a log for every session. On macOS the current log is at `~/Library/Application Support/obs-studio/logs/`, named with a timestamp. Search it for the audio source and for track configuration:

```bash
ls -t ~/Library/Application\ Support/obs-studio/logs/ | head -3
grep -iE "audio|track|macos|screen capture" ~/Library/Application\ Support/obs-studio/logs/$(ls -t ~/Library/Application\ Support/obs-studio/logs/ | head -1)
```

Lines mentioning `macos-audio-capture` or `screen_capture` failures, or a warning that the audio source could not start, point to a permission or source-binding problem rather than a routing problem.

## Check track routing first

Routing is the single most frequent cause of a moving meter with a silent file. OBS separates the mixer from the track assignment, and the two are easy to desynchronise.

1. Open **Settings > Output**, set Output Mode to **Advanced**, and look at the **Recording** tab.
2. Note the **Audio Track** value. If it is set to Track 1, only sources assigned to Track 1 are written.
3. Open the desktop audio source's properties, or right-click it in the mixer and choose **Advanced Audio Properties**.
4. Confirm the **Tracks** column has a checkmark in the track the recording writes to.

If the desktop source is checked only for Track 2 and the recording writes Track 1, the meter moves and the file is silent. That is expected behaviour, not a bug. Either enable Track 1 for the source or change the recording to write the track that carries the audio.

For multi-track recordings, the same rule applies per track. A recording that writes Tracks 1 through 4 produces a file with four audio streams, and a source assigned only to Track 3 will be silent in the first stream. Editors that import only the first stream will appear to lose the audio. See [OBS multi-track recording only has track 1: what to check](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/) for the track-mapping side of this.

## Confirm the macOS audio source is actually capturing

On macOS, desktop audio capture depends on Screen Recording permission, and the permission is tied to the OBS application bundle. If OBS was updated, moved, or reinstalled, the grant can be stale even though the toggle still appears enabled.

1. Open **System Settings > Privacy & Security > Screen & System Audio Recording**.
2. Confirm OBS appears in the list and is switched on.
3. If it is already on, switch it off, quit OBS fully, switch it back on, and relaunch OBS.
4. In OBS, remove and re-add the macOS Audio Capture source so it re-binds under the fresh permission.

If the source is configured to capture a specific application rather than all system audio, confirm that application is still running and producing sound. A source bound to a closed app can keep a stale meter state in some versions. Re-select the application in the source properties.

If the meter only moves while OBS is the frontmost window, the source is likely capturing OBS's own output or a window that stops rendering when unfocused. Switch the source to system-wide capture and retest.

## Repair steps and verification

Apply changes one at a time so you can attribute the result.

1. Set **Settings > Output > Recording > Audio Track** to the track that carries your desktop audio, or enable that track on the source.
2. In **Advanced Audio Properties**, confirm the desktop source has a checkmark in the recording track and that **Mute** is off.
3. Confirm **Settings > Audio > Desktop Audio** is not set to Disabled if you rely on the global desktop device rather than the macOS Audio Capture source.
4. Re-grant Screen Recording permission as described above if the log shows capture failures.
5. Record a 20-second test to a new file.

**Verification pass condition:** the new file contains an audio stream, `volumedetect` reports a `max_volume` above roughly -30 dB during audible playback, and the meter in OBS and the waveform in the file rise and fall together. If the file has audio but the level is extremely low, the problem has moved from routing to gain, and the settings in [Best Audio Settings for OBS Recording](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/) apply.

## Back up and roll back

Before editing profiles or scenes, copy the OBS configuration directory. On macOS it lives at `~/Library/Application Support/obs-studio/`.

```bash
cp -R ~/Library/Application\ Support/obs-studio ~/Desktop/obs-studio-backup-$(date +%Y%m%d)
```

If a change makes things worse, quit OBS, restore the backup over the original directory, and relaunch. Profile and scene collection files are plain JSON under `basic/profiles/` and `basic/scenes/`, so you can also diff them to see exactly what changed. Keep the backup until you have recorded and verified at least one full session.

If the environment involves multiple audio interfaces, aggregate devices, or virtual audio drivers, the routing matrix grows quickly and a single guide may not cover it. The [diagnostic kit](/diagnostic-kit/) is the structured starting point for those setups, and you can [book a short session](/#consult) if you want a second pair of eyes on the log.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## FAQ

### Why does the OBS meter move but the recording has no desktop audio on Mac?

The meter reflects the source's live signal, not the track assignment. If the source is not checked for the track the recording writes to, the meter moves and the file stays silent. Check Advanced Audio Properties and the recording's Audio Track setting before anything else.

### Does macOS need Screen Recording permission for desktop audio in OBS?

Yes. Desktop and system audio capture on macOS depends on the Screen Recording permission for the OBS bundle. If the permission is stale after an update, the source can appear present while capturing nothing. Toggle it off and on, then re-add the source.

### Why is my OBS recording silent only in some scenes?

Track assignments and source lists are stored per scene collection, and a source can be muted or routed differently in one scene. Compare Advanced Audio Properties in the failing scene against a working one, and check that the desktop source exists in both.

### Can I record desktop audio and microphone on separate tracks on Mac?

Yes. Enable multiple audio tracks under Settings > Output > Recording, assign the desktop source to one track and the microphone to another in Advanced Audio Properties, then confirm your editor imports all streams. If it only shows one, the file is fine and the import is the problem.
