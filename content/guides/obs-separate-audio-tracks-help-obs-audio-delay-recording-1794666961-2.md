---
title: "OBS Audio Delay Recording: Fix Sync Drift and Late Audio in Files"
description: "Diagnose OBS audio delay recording: measure the offset, separate latency from track routing faults, then repair and verify sync before you roll back."
seo_title: "OBS Audio Delay Recording: Fix Late Audio and Sync Drift in Files"
seo_description: "Diagnose OBS audio delay recording: measure the offset, separate latency from track routing faults, then repair and verify sync before you roll back."
keywords:
  - "obs audio delay recording"
date: "2026-11-23T12:02:37+08:00"
publishDate: "2026-11-23T12:02:37+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

If your OBS recordings play back with sound that lands late, drifts further out of step as the file runs, or arrives a fraction of a second behind the picture, the usual cause is not the mixer at all. It is a latency mismatch between the audio source and the video pipeline, often made worse by a sample-rate disagreement or a track that was routed after the delay was introduced. The meters look healthy the whole time, which is why this fault is easy to misread as a routing problem.

This guide treats **obs audio delay recording** as a timing fault first and a routing fault second. You will measure the offset, isolate which source carries it, apply the smallest change that removes it, and confirm the result against a known reference before you keep the new settings.

## Quick triage: which delay are you actually seeing?

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Audio starts in sync, then drifts later over minutes | Sample-rate mismatch between source and OBS (44.1 kHz vs 48 kHz) | Settings > Audio > Sample Rate, and the device rate in the OS sound panel |
| Constant offset of 100–400 ms from the first second | Device or driver latency, Bluetooth headset, or USB interface buffer | Swap to a wired device and re-record a 10-second clap test |
| Delay appears only on one track in a multi-track file | Track routing or a filter applied to that source only | Advanced Audio Properties > Tracks column for each source |
| Delay grows only when the CPU is loaded | Dropped frames forcing encoder catch-up | Stats dock: check for skipped or lagged frames during the take |
| Audio is late in the recording but fine in the OBS preview | Monitoring path differs from the recorded path | Settings > Audio > Monitoring, and any monitor-only filters |
| Delay appears after adding a VST or noise gate | Filter latency not compensated | Filters dialog on the source, check for lookahead or limiter stages |

## Measure the offset before you change anything

Guessing at delay settings produces a recording that is wrong in a different way. Get a number first.

1. Create a reference take. Clap once, sharply, in front of the camera and close to the microphone. Do not speak over it. Record 15 seconds of silence after the clap.
2. Open the recording in an editor that shows a waveform against a video frame timeline. Find the frame where the hands meet and the sample where the transient peaks.
3. Subtract the two. That difference, in milliseconds, is your offset. A value under about 40 ms is usually imperceptible; 100 ms and above is audible on speech.
4. Repeat the take three times. If the offset is stable, you have a fixed latency problem. If it grows across the three takes, you have a clock or sample-rate problem.

For a numeric check without an editor, use ffmpeg to inspect stream start times and durations:

```bash
ffprobe -v error -show_entries stream=index,codec_type,start_time,duration,sample_rate \
  -of default=noprint_wrappers=1 recording.mkv
```

Compare the audio `start_time` against the video `start_time`. A difference of a few milliseconds is container rounding. A difference of 100 ms or more, or an audio `sample_rate` that does not match your OBS setting, points directly at the fault.

## Separate latency from routing faults

A late track and a silent track are different failures, but they share one diagnostic step: confirm the source is actually reaching the file. If the meter moves and the file contains audio that is simply late, routing is fine and you are chasing latency. If the meter moves and the track is empty, stop here and work through [OBS Multi-Track Recording Is Silent: Fixing a Silent Source on One Track](/guides/obs-separate-audio-tracks-help-obs-audio-not-recording-1794666970-4/) instead.

To confirm the source is present, open Advanced Audio Properties (the gear icon beside the Audio Mixer, or Settings > Advanced > Audio) and check the Tracks column. A source that is delayed but recorded will have its track box ticked and will show activity in the mixer. A source with no track ticked will record nothing regardless of what the meter shows.

If the delay is confined to one source, check that source's filter chain. Noise gates with lookahead, limiters, and some VST plugins add processing latency that OBS does not always compensate. Disable the filters one at a time and re-run the clap test. If the offset drops when a filter is off, the filter is the cause.

## Repair steps, in order of least disruption

Work down this list and stop as soon as the measured offset falls under about 40 ms.

1. **Match sample rates.** Set Settings > Audio > Sample Rate to 48 kHz, then set the same rate in your operating system's sound panel for every device you capture. On Windows, that is Sound Settings > More sound settings > Recording > device > Properties > Advanced. On macOS, it is Audio MIDI Setup. A mismatch here is the single most common cause of drift that worsens over time.
2. **Remove wireless audio from the capture path.** Bluetooth headsets add latency that varies with codec and signal quality. Record with a wired microphone or interface and keep Bluetooth for monitoring only.
3. **Reduce buffer size on the interface.** In the device's control panel, drop the buffer to 128 or 64 samples if the machine is stable at that setting. Smaller buffers mean lower input latency.
4. **Apply a fixed offset only if the delay is constant.** In Advanced Audio Properties, set the source's Sync Offset in milliseconds to the value you measured. This shifts the source earlier in the recording. Do not use it to chase drift; a fixed offset cannot correct a clock mismatch.
5. **Check the monitoring path.** If you monitor through OBS and hear the delay, that is expected and separate from the recording. Settings > Audio > Monitoring should be set to Monitor Off for sources you do not need to hear.

If the delay only appears under load, check the Stats dock during a take for skipped frames. Dropped video frames force the encoder to catch up and can make audio appear late relative to picture.

## Verification pass condition

A repair is complete when all of the following hold on a fresh 60-second test recording:

- The clap transient lands within 40 ms of the frame where the hands meet, measured at both the start and the end of the take.
- The offset does not grow between the first and last clap.
- `ffprobe` reports the audio `sample_rate` matching your OBS setting.
- The Stats dock shows zero skipped frames and zero lagged frames during the take.
- Every source you intend to record has its track box ticked in Advanced Audio Properties.

If any of these fail, revert rather than stacking more changes.

## Backup and rollback

Before you edit audio settings, export your configuration. In OBS, use Profile > Export to save the profile, and Scene Collection > Export to save the collection. Both write JSON files you can re-import from the same menus. The raw files live in the OBS configuration folder:

```text
Windows: %APPDATA%\obs-studio\basic\profiles\<profile>\basic.ini
macOS:   ~/Library/Application Support/obs-studio/basic/profiles/<profile>/basic.ini
Linux:   ~/.config/obs-studio/basic/profiles/<profile>/basic.ini
```

If a change makes things worse, re-import the exported profile and scene collection, then restart OBS. Keep the exported files until you have recorded at least one full session that passes the verification checks.

## FAQ

### Why does my OBS recording audio delay get worse the longer I record?

That pattern is almost always a sample-rate mismatch. If the device runs at 44.1 kHz and OBS captures at 48 kHz, the two clocks disagree and the offset accumulates. Set both to 48 kHz and re-test. A fixed latency problem produces a constant offset, not a growing one.

### Can I fix OBS recording audio out of sync with the Sync Offset setting alone?

Only when the delay is constant. Sync Offset shifts a source by a fixed number of milliseconds, which corrects a stable device latency. It cannot correct drift, and it will not help if the source is not routed to a track at all. Measure first, then decide.

### Why is audio late in the file but fine in the OBS preview?

The preview and the recording can use different paths. Monitoring through OBS adds its own latency that you hear but that does not affect the file. If the file is late while the preview sounds correct, check the source's filter chain and the device buffer, not the monitoring setting.

### Does a USB microphone always add delay?

No, but USB interfaces and microphones do add some input latency, typically a few milliseconds to a few tens of milliseconds depending on buffer size. That is usually below the audible threshold. Large offsets point to a buffer set too high, a Bluetooth path, or a sample-rate mismatch rather than USB itself.

## When to escalate

If you have matched sample rates, removed wireless audio, checked filters, and still measure a growing offset, the problem is likely in the device driver or the capture chain. For multi-device setups, virtual audio cables, or capture cards feeding a separate mixer, the [diagnostic kit](/diagnostic-kit/) walks through signal-path isolation step by step. If you would rather have the configuration reviewed against your specific hardware, you can [book a session](/#consult).

For related faults where the meter moves but the file has no source audio at all, see [OBS Desktop Audio Not Recording: Fixing a Silent Track in Multi-Track Recordings](/guides/obs-separate-audio-tracks-help-obs-desktop-audio-not-recording-1794652170-1/) and [Best Audio Settings for OBS Recording: When the Meter Moves but the File Has No Source Audio](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")
