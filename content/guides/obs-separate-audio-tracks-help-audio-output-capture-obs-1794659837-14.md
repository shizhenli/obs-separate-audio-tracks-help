---
title: "Audio Output Capture OBS: Meter Moves, Recording Has No Desktop Audio"
description: "Trace why OBS desktop audio meters move while the recording stays silent: track routing, monitoring, and a verification pass that proves the fix."
seo_title: "Audio Output Capture OBS: Meter Moves but Recording Is Silent"
seo_description: "Trace why OBS desktop audio meters move while the recording stays silent: track routing, monitoring, and a verification pass that proves the fix."
keywords:
  - "audio output capture obs"
date: "2026-11-18T09:02:35+08:00"
publishDate: "2026-11-18T09:02:35+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

The meter bounces, the recording plays back silent, and the desktop audio you heard live is nowhere in the file. In OBS, this almost always comes down to track routing rather than the capture source itself: the Audio Output Capture device is feeding the mixer, but the track it lands on is not the track your recording format actually writes.

This guide covers **audio output capture obs** specifically — the desktop or output device source — and walks through the checks in the order that finds the fault fastest.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves in the mixer, file is silent on every track | Source is assigned to a track that is not written by the recording format | Settings → Output → Recording → Audio Track |
| Meter moves, file has audio but desktop is missing | Source's track checkboxes are all unticked | Advanced Audio Properties → Tracks column |
| Meter moves, file is silent only in multi-track output | Track 2–6 written but the source sits on an unused track | Advanced Audio Properties per-source track assignment |
| Meter moves, file silent, and Monitoring is on | Monitoring device is consuming the signal or output is muted at the OS layer | Advanced Audio Properties → Audio Monitoring |
| Meter moves, file silent after a device change | Output device index changed; OBS still points at the old device | Settings → Audio → Desktop Audio device |
| Meter moves, file silent in one app only | App-level volume mixer or per-app routing is muting the capture | OS volume mixer for the captured application |

## Confirm the fault before changing anything

Work in a scratch profile so you can compare a known-good recording against the broken one.

1. Open **Settings → Output**, set Output Mode to **Advanced**, and note the **Recording → Audio Track** value. If it is set to Track 1, only sources ticked for Track 1 will be written.
2. Open **Settings → Audio** and confirm **Desktop Audio** is set to the device you actually hear through, not "Disabled" and not a stale device name.
3. In the main window, right-click the Audio Output Capture source → **Advanced Audio Properties**. Read the **Tracks** row for that source. A source with no ticked track will meter but never record.
4. Record 15 seconds with the meter visibly moving, then inspect the file rather than trusting playback.

Inspect the recorded file directly. On Windows, `ffprobe` from the FFmpeg build ships with most OBS installs; on macOS and Linux, install it separately.

```bash
# List streams and channel layout of the recording
ffprobe -hide_banner -show_streams -select_streams a "recording.mkv"

# Measure per-channel peak level to prove silence vs. low level
ffmpeg -hide_banner -i "recording.mkv" -af "volumedetect" -f null -
```

A `max_volume: -91.0 dB` or lower across all channels means the track is genuinely empty, not merely quiet. If `max_volume` is healthy but you hear nothing, the problem is playback or monitoring, not capture.

For multi-track files, check each track separately:

```bash
ffprobe -hide_banner -show_entries stream=index,codec_name,channels -of csv "recording.mkv"
ffmpeg -hide_banner -i "recording.mkv" -map 0:a:0 -af volumedetect -f null -
ffmpeg -hide_banner -i "recording.mkv" -map 0:a:1 -af volumedetect -f null -
```

Logs live in the OBS profile folder. On Windows that is `%APPDATA%\obs-studio\logs\`; on macOS `~/Library/Application Support/obs-studio/logs/`; on Linux `~/.config/obs-studio/logs/`. Search the current log for the audio device lines:

```bash
# Windows (PowerShell)
Select-String -Path "$env:APPDATA\obs-studio\logs\*.txt" -Pattern "audio|wasapi|coreaudio" | Select-Object -Last 40

# macOS / Linux
grep -iE "audio|coreaudio|pulse|pipewire" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1) | tail -40
```

Device-open failures and fallbacks to a different device show up here before they show up anywhere else.

## Safe repair sequence

Change one thing at a time and re-record after each change. This matters because two simultaneous fixes make it impossible to know which one worked.

1. **Tick the track.** In Advanced Audio Properties, tick the track that matches your Recording → Audio Track setting. If you record multi-track, tick the track you intend to use for desktop audio and keep it consistent across sessions.
2. **Re-point the device.** In Settings → Audio, reselect the Desktop Audio device explicitly. This rebuilds the capture binding after a headset or driver change.
3. **Set monitoring to Off** unless you need it. Monitoring to a device that is also being captured can create feedback or, in some configurations, route the signal away from the recorded track.
4. **Check the OS mixer.** Open the system volume mixer and confirm the captured application and the OBS output are not muted, and that per-app volume is above zero.
5. **Disable exclusive mode** on the playback device if the capture keeps dropping after other apps open. This is a Windows sound control panel setting under the device's Advanced tab.

If the source is a specific application rather than the whole desktop, the same track logic applies but the capture method differs — see [OBS Application Audio Capture Not Working: When the Meter Moves but the File Is Silent](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/) for the per-app path. If you are capturing a console or camera feed instead, [Capture Card Audio in OBS: Meter Moves but No Source Audio in Recording](/guides/obs-separate-audio-tracks-help-capture-card-audio-obs-1794664422-2/) covers the hardware side.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Verification pass condition

A fix is confirmed only when all of the following hold on a fresh recording made after the change:

- The mixer meter moves during the recording.
- `ffprobe` reports an audio stream on the expected track index.
- `volumedetect` returns a `max_volume` above roughly -30 dB for normal desktop content.
- Playback of the file in a player other than OBS reproduces the desktop audio.

If the meter moves and `max_volume` is still at the noise floor, the track assignment is still wrong. Do not move on to other settings until this pass condition is met.

## Backup and rollback

Before editing, copy the profile and scene collection so you can return to a known state:

```bash
# Windows
copy "%APPDATA%\obs-studio\basic\profiles\<ProfileName>\*" "%USERPROFILE%\Desktop\obs-profile-backup\" /Y
copy "%APPDATA%\obs-studio\basic\scenes\*" "%USERPROFILE%\Desktop\obs-scenes-backup\" /Y

# macOS
cp -R ~/Library/Application\ Support/obs-studio/basic/profiles/<ProfileName> ~/Desktop/obs-profile-backup
```

To roll back, close OBS, restore the copied files over the originals, and reopen. If the recording format or encoder was changed during troubleshooting, restore those in Settings → Output as well, since they are stored in the profile's `basic.ini`.

If the fault survives a clean profile with a single Audio Output Capture source and one track, the problem is likely at the OS or driver layer rather than in OBS routing. The [diagnostic kit](/diagnostic-kit/) is the right next step for those environments, and you can [book a short consult](/#consult) if you want a second pair of eyes on the capture chain.

## FAQ

### Why does the OBS meter move but the recording has no desktop audio?

The meter reflects the source's signal after the mixer, before track assignment. Track assignment decides what gets written. A source with no ticked track, or a ticked track that the recording format does not write, will meter normally and record nothing.

### Does OBS record desktop audio on Track 1 by default?

Yes. New sources are typically ticked for Track 1, and Recording → Audio Track defaults to Track 1. The mismatch appears when a source's Track 1 box is unticked, or when the recording is set to a different track than the one the source uses.

### Can monitoring cause a silent recording?

Monitoring routes the source to an output device for listening. It does not normally remove the source from the recorded track, but monitoring to the same device being captured can produce feedback or duplicate audio, and a muted monitoring device can make a working recording sound silent during review. Set monitoring to Off while diagnosing.

### Why is desktop audio silent only in multi-track recordings?

Multi-track output writes each track separately. If desktop audio is ticked for Track 3 but the recording writes Tracks 1 and 2, the desktop audio is captured and discarded. Check the Tracks column in Advanced Audio Properties against the Recording → Audio Track list in Settings → Output.

### Does changing the output device break the capture?

It can. Switching headsets or speakers changes the device index, and OBS may keep pointing at the previous device until you reselect it in Settings → Audio. The meter may still move from a cached binding while the recorded track receives nothing.
