---
title: "Game Audio Capture OBS: Meter Moves but the Recording Is Silent"
description: "Diagnose why OBS shows game audio on the meter but records silence, with track routing checks, log inspection, and a safe rollback path."
seo_title: "Game Audio Capture OBS: Fix a Silent Game Track in Recordings"
seo_description: "Diagnose why OBS shows game audio on the meter but records silence, with track routing checks, log inspection, and a safe rollback path."
keywords:
  - "game audio capture obs"
date: "2026-11-21T15:05:00+08:00"
publishDate: "2026-11-21T15:05:00+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

The meter bounces, the desktop audio looks healthy, and the finished file has no game sound. In most cases the capture itself is fine; the game audio is arriving on a mixer channel that is not assigned to the track your recording format actually writes. **game audio capture obs** problems of this shape are almost always routing, not hardware.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves, file silent, mic audible | Game source has no track checkbox ticked | Settings > Output > Recording > Audio Track, then the source's Advanced Audio Properties row |
| Meter moves, all tracks silent | Recording encoder set to a track with no sources | Advanced Audio Properties track matrix |
| Game audio audible in speakers, absent in file | Desktop Audio device mismatch or monitor-only routing | Settings > Audio > Global Audio Devices |
| Only one track in the output file | Container or track count not configured | Output > Recording > Audio Track count and container |
| Game audio present but very quiet | Source gain or filter chain attenuating | Mixer fader, Filters, and Gain in Advanced Audio Properties |
| Game audio present in preview, missing after remux | Remux or editor picked the wrong track | Inspect the file's track list before editing |

## Confirm the source is actually producing audio

Before touching routing, prove the signal exists. Open the mixer (View > Docks > Audio Mixer) and watch the game source while the game is running. A moving meter means OBS is receiving samples. If the meter is flat, the problem is upstream: wrong output device, game set to a different audio endpoint, or an exclusive-mode device conflict. Fix that first; track routing cannot recover a signal that never arrives.

Next, open the source's properties and confirm the device. For Desktop Audio, check Settings > Audio > Global Audio Devices. For a dedicated source, right-click it in Sources and choose Properties. If you use Application Audio Capture, confirm the selected window or process matches the game's actual executable, not a launcher.

## Check the track matrix, not just the fader

The fader controls level; the track checkboxes control where that level is written. Right-click any source and choose Advanced Audio Properties. Each row has a Track 1 to Track 6 grid. A source with a moving meter and no ticked box will be audible in monitoring and absent from every recorded track.

Typical working layout for a game recording:

- Track 1: game and desktop audio
- Track 2: microphone
- Track 3: voice chat or Discord, if separated

Then set Settings > Output > Recording > Audio Track to the track that carries the game. If you record multiple tracks, the container matters: MKV and MOV hold multiple audio tracks reliably, while MP4 support varies by encoder and build. Recording to MKV and remuxing afterward is the safer default.

## Inspect the file and the log before changing anything

Verify what the file actually contains. With FFmpeg installed, list the streams:

```bash
ffprobe -v error -show_entries stream=index,codec_type,codec_name,channels -of compact "recording.mkv"
```

One audio stream where you expected three confirms the track count or track selection is wrong. Multiple streams with one silent stream points back to the matrix.

OBS logs record the active audio configuration at startup. On Windows the log lives at `%APPDATA%\obs-studio\logs\`, on macOS at `~/Library/Application Support/obs-studio/logs/`, and on Linux at `~/.config/obs-studio/logs/`. Search for the audio device lines:

```bash
grep -iE "audio|track|wasapi|coreaudio|pulse" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)
```

Look for failed device opens, fallback to a default device, or a track count that does not match your settings. A device that failed to open will often still show a meter briefly from a stale handle.

## Safe repair sequence

1. Export your current profile and scene collection (Scene Collection > Export, Profile > Export) so you can roll back.
2. In Advanced Audio Properties, tick the correct track for the game source and untick tracks you do not use.
3. Set Output > Recording > Audio Track to match, and confirm the container supports the track count.
4. If the game source is a dedicated capture rather than Desktop Audio, confirm the device in Properties and disable unused global devices to avoid duplicate capture.
5. Record a 20-second test clip with the game running and audible.

Verification pass condition: the test file contains the expected number of audio streams, the game track shows non-zero levels when inspected in an editor or with `ffmpeg -i recording.mkv -af volumedetect -f null -`, and the game audio is audible on playback without the microphone track bleeding into it.

Rollback: if the test fails or introduces echo, import the exported profile and scene collection, restart OBS, and re-record. Keep the original profile export until a full session records correctly.

## When the source type itself is the problem

If the meter moves but the track stays silent after routing is confirmed, the capture method may be at fault. Application Audio Capture behaves differently across Windows versions, and capture cards expose their own audio endpoints. Compare against [OBS Application Audio Capture not working](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/) and [Capture Card Audio in OBS](/guides/obs-separate-audio-tracks-help-capture-card-audio-obs-1794664422-2/) before rebuilding your scene. For baseline encoder and sample-rate choices, see [Best Audio Settings for OBS Recording](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the setup involves multiple machines, virtual cables, or a streaming PC, the [diagnostic kit](/diagnostic-kit/) walks through signal-path isolation. For hands-on help with a stubborn configuration, you can [book a session](/#consult).

## FAQ

### Why does OBS show game audio on the meter but record silence?
Because the meter reflects the mixer input, while the recording writes only the tracks ticked in Advanced Audio Properties and selected in Output > Recording. An unticked track box is the most common cause.

### How do I record only game audio in OBS without the microphone?
Put the game source on Track 1, leave the microphone on Track 2, and set Output > Recording > Audio Track to Track 1. If you need both, record to MKV with multiple tracks and select the game track in your editor.

### Why does my recording have only one audio track?
Either the Audio Track count in Output > Recording is set to one, or the container does not support the tracks you configured. Switch to MKV, set the track count, and re-test.

### Does remuxing MKV to MP4 drop my game audio track?
Remuxing preserves streams, but some editors and players default to the first track. Confirm the track list with ffprobe and select the correct stream in your editor.
