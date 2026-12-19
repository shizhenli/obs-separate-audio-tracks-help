---
title: "OBS Recording Audio Silent While the Mixer Meter Moves: Track Routing Fix"
description: "Diagnose OBS recording audio that plays in the mixer but lands silent in the file. Check track routing, Advanced Audio Properties, and verify with a test clip."
seo_title: "OBS Recording Audio Silent: Fix Meter Moves, File Has No Sound"
seo_description: "Diagnose OBS recording audio that plays in the mixer but lands silent in the file. Check track routing, Advanced Audio Properties, and verify with a test clip."
keywords:
  - "obs recording audio"
date: "2026-11-14T19:26:42+08:00"
publishDate: "2026-11-14T19:26:42+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You press record, the mixer meters bounce in green and yellow, and the finished file plays back with nothing but room tone. The most common root cause is not a broken microphone or driver: it is **obs recording audio** being routed to an audio track that the output container never writes, or a source whose track checkboxes were cleared in Advanced Audio Properties. The meter shows the pre-routing signal, so it keeps moving even when the recorded track is empty.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves, file is completely silent | Source assigned to track 2–6 but output set to track 1 only | Settings → Output → Recording → Audio Track |
| Meter moves, only one source missing in file | Track checkbox cleared for that source | Right-click source → Advanced Audio Properties |
| Meter moves, file silent only in MP4/MOV | Container or encoder path dropping extra tracks | Settings → Output → Recording → Recording Format |
| Meter moves, file silent after a plugin install | Filter chain output muted or routed to a monitor-only device | Filters on the source, then Advanced Audio Properties |
| Meter dead too, file silent | Device busy, wrong input, or Windows/macOS privacy permission | Settings → Audio → Global Audio Devices |
| File has audio but only on one channel | Mono/stereo mismatch or downmix setting | Advanced Audio Properties → Channels |

## Reproduce the fault before changing anything

Record a 15-second clip with a known sound source (a spoken count, or a tone from a browser tab) and inspect the result. Do not trust the mixer alone; the mixer reflects the source before track assignment.

1. Open **Settings → Output → Recording** and note the **Audio Track** value. If it reads `1`, only track 1 is written to the file.
2. Open **Settings → Audio → Advanced Audio Properties** (or right-click any source in the Sources dock and choose **Advanced Audio Properties**).
3. For each source, look at the **Tracks** row. A checked box means that source is written to that track. A source with only track 2 checked will be silent in a track-1-only recording.
4. Check the **Audio Monitoring** column. `Monitor Off` is normal for recording; `Monitor Only` routes audio to your speakers but can leave the recorded track empty depending on the source type.
5. Record the test clip, then inspect the file outside OBS.

Use ffprobe to confirm what tracks actually exist in the file:

```bash
ffprobe -v error -show_entries stream=index,codec_type,codec_name,channels -of compact "recording.mkv"
```

A file with one `audio` stream is a single-track recording. If you expected two sources on separate tracks and see one stream, the routing is the problem, not the capture device. For a quick level check on the recorded audio itself:

```bash
ffmpeg -i "recording.mkv" -af volumedetect -f null - 2>&1 | grep -E "mean_volume|max_volume"
```

A `max_volume` near `-91 dB` means the track is digital silence. A value around `-20 dB` to `-6 dB` means audio is present and the problem is elsewhere, such as playback device selection.

On Windows, OBS logs live in `%APPDATA%\obs-studio\logs\`. On macOS, `~/Library/Application Support/obs-studio/logs/`. On Linux, `~/.config/obs-studio/logs/`. Search the log for the recording start line and any `audio` or `track` warnings:

```bash
grep -iE "audio|track|encoder" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)
```

## Repair steps that keep the rest of your setup intact

Work in this order. Each step is reversible.

1. **Back up your profile first.** Copy the whole `obs-studio` folder (`%APPDATA%\obs-studio` on Windows, `~/Library/Application Support/obs-studio` on macOS, `~/.config/obs-studio` on Linux) to a dated folder. Scene collections and profiles live in `basic/scenes` and `basic/profiles`.
2. **Align track assignment with output.** In Advanced Audio Properties, check track 1 for every source you want in the file, or change **Settings → Output → Recording → Audio Track** to include the tracks you actually use. If you want separate microphone and desktop tracks, set the output to tracks 1 and 2 and check track 1 for the mic, track 2 for desktop audio.
3. **Set monitoring to `Monitor Off`** for sources you only need in the recording. Monitoring is for your ears, not the file.
4. **Switch the recording format to MKV** while testing. MKV writes multiple audio tracks reliably and survives a crash; remux to MP4 afterward from **File → Remux Recordings**.
5. **Remove or bypass audio filters temporarily.** A noise gate with an aggressive close threshold, or a compressor with a high ratio, can push quiet sources to silence. Disable the filter chain, record a test, then re-enable one filter at a time.
6. **Confirm the device is not exclusive.** On Windows, open Sound Settings → the input device → Advanced → uncheck *Allow applications to take exclusive control*. On macOS, check System Settings → Privacy & Security → Microphone and confirm OBS is enabled.

### Verification pass condition

Record a 20-second clip with speech on the microphone and music on desktop audio. The fix is confirmed only when all of these are true:

- `ffprobe` lists the expected number of audio streams.
- `volumedetect` reports `max_volume` above `-30 dB` on each stream you expected to be populated.
- Playback in a player other than OBS (VLC, QuickTime, or the browser) produces audible sound on the correct channels.
- The OBS mixer meters still move during the recording, confirming the source is live.

If any condition fails, revert to the backup folder and re-test with a single source before adding the second.

### Rollback

Close OBS, replace the `obs-studio` folder with your dated backup, and reopen. This restores scenes, profiles, and audio routing exactly as they were. Keep the test recordings until you have confirmed the new setup across at least one full session.

## When the meter moves but one source is still missing

If the file has audio but a specific source is absent, the issue is usually per-source routing rather than global output. Check the source's track checkboxes, its monitoring setting, and whether a filter is muting it. For desktop or application audio specifically, see [OBS Desktop Audio Not Recording: Fixing a Silent Track in Multi-Track Recordings](/guides/obs-separate-audio-tracks-help-obs-desktop-audio-not-recording-1794652170-1/). If you are capturing a plugin or virtual device, [Audio Plugin for OBS: When the Meter Moves but the Recording Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-plugin-for-obs-1794659848-17/) covers the filter-chain and monitoring cases. For a broader walkthrough of track layout and encoder settings, [Best Audio Settings for OBS Recording](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/) explains how track count interacts with the recording format.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## FAQ

### Why does the OBS meter move but the recording has no audio?

The meter shows the source signal before track assignment. If the source is checked only on track 2 and the recording output is set to track 1, the meter moves while the file receives nothing. Open Advanced Audio Properties and confirm the source's track checkboxes match the output's Audio Track setting.

### How do I record audio only in OBS without video?

Add your audio source, set the output Audio Track to the track that source uses, and record as usual. OBS still writes a video stream unless you disable video output; the simplest reliable path is to record normally and extract the audio with `ffmpeg -i recording.mkv -vn -acodec copy audio.m4a`. If you need a pure audio workflow, confirm the source is on track 1 and monitoring is off.

### Why is my OBS recording silent only on some tracks?

Each source has independent track checkboxes. A source checked on track 2 will be silent in a track-1-only file. Multi-track recordings also require a container that supports multiple audio streams; MKV does, while some MP4 configurations drop extra tracks. Record to MKV and remux if needed.

### Does OBS capture audio when the source is muted in the mixer?

No. The mute button in the mixer silences the source before it reaches the track. Unmute the source, confirm the meter moves, and re-record. Muting is not the same as setting monitoring to off.

## Escalation for complex setups

If you have multiple capture devices, virtual audio cables, or a DAW in the chain, the routing matrix grows quickly and a single mis-checked box is hard to spot. The [diagnostic kit](/diagnostic-kit/) walks through a structured capture of your OBS profile, logs, and a test recording so the fault can be isolated without guesswork. If you would rather have the routing reviewed directly, you can [book a short consult](/#consult) and bring your profile folder and one test clip.
