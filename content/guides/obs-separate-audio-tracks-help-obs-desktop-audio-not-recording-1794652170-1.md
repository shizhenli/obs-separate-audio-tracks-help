---
title: "OBS Desktop Audio Not Recording: Why the Mixer Moves but the File Is Silent"
description: "Diagnose why OBS desktop audio meters move but the recording is silent, then fix track routing, monitoring, and device settings with a safe rollback path."
seo_title: "OBS Desktop Audio Not Recording: Fix a Silent Desktop Track"
seo_description: "Diagnose why OBS desktop audio meters move but the recording is silent, then fix track routing, monitoring, and device settings with a safe rollback path."
keywords:
  - "obs desktop audio not recording"
date: "2026-11-14T19:26:42+08:00"
publishDate: "2026-11-14T19:26:42+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

OBS shows a moving desktop audio meter, the recording finishes without errors, and the file plays back with no computer sound at all. The most common root cause is not the capture device itself but track routing: the Desktop Audio source is enabled, yet the track it feeds is not written to the output file, or the wrong device is selected in Settings > Audio. If you are dealing with **obs desktop audio not recording**, the checks below separate capture faults from routing faults before you change anything.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves in OBS, file is silent | Source not assigned to a recorded track | Advanced Audio Properties > Tracks column |
| Meter moves, file silent, only one track in output | Recording format set to a single-track container | Settings > Output > Recording > Audio Track |
| Meter dead in OBS, file silent | Wrong device in Settings > Audio or source muted | Settings > Audio > Desktop Audio device |
| Meter moves, file silent, headphones are quiet | Monitoring set to Monitor Off while device is routed elsewhere | Advanced Audio Properties > Audio Monitoring |
| File has audio but only on track 2+ | Player or editor reading track 1 only | Open file in a multi-track aware tool |
| Meter moves only when a specific app plays | App routed to a different output device than OBS listens to | Windows Volume Mixer / macOS output device |

## Reproduce the fault before changing anything

A controlled reproduction tells you whether the fault is in capture, routing, or the file itself. Do this once, with a short 20-second test recording, so later changes can be compared against a known baseline.

1. Open OBS and confirm the Desktop Audio meter in the mixer moves while you play a known sound (a local audio file is better than a browser tab).
2. Note the current settings: Settings > Output > Recording (format, encoder, audio track), Settings > Audio (sample rate, channels, desktop device), and the Tracks column in Advanced Audio Properties.
3. Record 20 seconds, stop, and inspect the file.

On Windows, check the file with ffprobe from a terminal:

```powershell
ffprobe -v error -show_entries stream=index,codec_type,codec_name,channels,sample_rate -of default=noprint_wrappers=1 "C:\Users\<you>\Videos\test-recording.mkv"
```

On macOS or Linux, the same command works with the path to the recording. If ffprobe lists no `codec_type=audio` stream, the file genuinely contains no audio and the problem is upstream in OBS. If it lists an audio stream, measure its level:

```bash
ffmpeg -i test-recording.mkv -af volumedetect -f null - 2>&1 | grep -E "mean_volume|max_volume"
```

A `max_volume` near -91 dB means a silent track was written. A normal value (roughly -30 to -6 dB for desktop audio) means the audio exists and the playback or editing tool is reading the wrong track.

OBS also writes a log for every session. On Windows it lives at `%APPDATA%\obs-studio\logs\`, on macOS at `~/Library/Application Support/obs-studio/logs/`, and on Linux at `~/.config/obs-studio/logs/`. Open the newest file and search for the audio device lines:

```bash
grep -iE "audio|wasapi|coreaudio|pulse|pipewire|track" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)
```

Look for the desktop device name, the sample rate, and any "failed to open" or "device removed" messages. A device that failed to open will leave the meter dead, not moving.

## Repair steps in order of likelihood

Work through these one at a time and re-record a 20-second test after each change. Changing several settings at once makes the result ambiguous.

**1. Confirm the source is assigned to a recorded track.** Open the mixer, click the three-dot menu on the Desktop Audio source, and choose Advanced Audio Properties. In the Tracks row, tick the track that Settings > Output > Recording writes to. By default that is Track 1. If Desktop Audio is only ticked on Track 2 while the recording is set to Track 1, the meter moves and the file is silent. This is the single most frequent cause of the symptom.

**2. Check the recording track selection.** In Settings > Output > Recording, note the Audio Track value. If it is set to Track 1, every source you want in the file must be ticked on Track 1. If you intend multi-track output, use MKV or MOV, not MP4, and confirm the container supports the tracks you enabled.

**3. Verify the desktop device.** In Settings > Audio, confirm Desktop Audio is set to the device your system actually plays through, not "Disabled" and not a disconnected HDMI output. On Windows this is usually the active playback device under WASAPI; on macOS it is the output device selected in System Settings > Sound. If you use a virtual cable or a loopback device, confirm it is the one receiving system sound.

**4. Check monitoring and mute state.** In Advanced Audio Properties, set Audio Monitoring to "Monitor Off" for desktop audio unless you deliberately want to hear it through OBS. A source set to "Monitor and Output" on a device that is also your speakers can create feedback, and a muted source (speaker icon in the mixer) records silence even while the fader looks normal.

**5. Rule out app-level routing.** On Windows, open the Volume Mixer and confirm the app producing sound is outputting to the same device OBS captures. On macOS, check that the app is not pinned to a different output device. A browser playing to a headset while OBS listens to speakers will show a dead meter, not a moving one.

**6. Rebuild the source if the device changed.** If the log shows the device failed to open, remove the Desktop Audio source, add it again, and reselect the device. This clears stale device IDs after driver updates or hardware swaps.

## Verification pass condition

A repair is confirmed only when all of the following hold on a fresh 20-second recording:

- The Desktop Audio meter moves during playback.
- ffprobe reports an audio stream in the output file.
- `volumedetect` reports a `max_volume` above roughly -40 dB for the desktop track.
- Playback in a standard player produces audible computer sound.
- The OBS log for that session contains no "failed to open" audio device lines.

If the meter moves but the file is still silent after these steps, the fault is likely in track routing or the encoder path rather than the device. See [OBS Multi-Track Recording Is Silent: Fixing a Silent Source on One Track](/guides/obs-separate-audio-tracks-help-obs-audio-not-recording-1794666970-4/) for track-level isolation, and [Best Audio Settings for OBS Recording: When the Meter Moves but the File Has No Source Audio](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/) for encoder and sample-rate conflicts.

## Backup and rollback

Before editing settings, export your configuration. In OBS, use Profile > Export to save the current profile, and Scene Collection > Export for the scene layout. Both produce JSON files you can re-import if a change makes things worse. Alternatively, copy the whole configuration folder:

```bash
cp -r ~/.config/obs-studio ~/.config/obs-studio.bak-$(date +%Y%m%d)
```

On Windows, copy `%APPDATA%\obs-studio` to a dated folder. To roll back, close OBS, restore the backup folder over the live one, and reopen OBS. Keep the test recordings from each step so you can compare before and after rather than relying on memory.

## FAQ

### Why does the desktop audio meter move but the recording has no sound?

The meter reflects the source before track routing. If the source is not ticked on the track the recording writes to, or the recording is set to a track the source does not feed, OBS writes a silent track. Check Advanced Audio Properties > Tracks first.

### How do I capture computer audio in OBS on Windows?

Add or enable the Desktop Audio source in Settings > Audio and select your active playback device. Then confirm the source is ticked on the recorded track in Advanced Audio Properties. If you need per-application capture instead, use Application Audio Capture and verify its track assignment the same way.

### Can I record screen and audio at the same time without a second track?

Yes. Tick Desktop Audio and your microphone on Track 1 and set the recording audio track to Track 1. The file will contain a single mixed track. Use MKV or MOV if you later want to split sources into separate tracks.

### Why is only one audio track present in my recording?

Most likely the recording format is MP4 with a single audio track selected, or only one source is ticked on the recorded track. Switch to MKV, enable additional tracks in Settings > Output > Recording, and tick the matching Tracks boxes for each source.

## When the standard checks are not enough

If you have confirmed device selection, track routing, monitoring, and the log, and the file is still silent, the environment is likely the variable: virtual audio drivers, remote desktop sessions, Bluetooth headsets that switch profiles, or multiple capture devices with conflicting sample rates. For those setups, the [diagnostic kit](/diagnostic-kit/) walks through device enumeration and log collection in a structured order. If you would rather have the configuration reviewed directly, you can [book a session](/#consult) and bring the OBS log plus one short test recording.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

For related capture paths, see [OBS Application Audio Capture Not Working: When the Meter Moves but the File Is Silent](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/) and [Audio Output Capture OBS: Meter Moves but Recorded File Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/).
