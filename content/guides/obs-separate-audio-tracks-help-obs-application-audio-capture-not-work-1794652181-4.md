---
title: "OBS Application Audio Capture Not Working: Meter Moves, File Silent"
description: "Diagnose OBS Application Audio Capture when the meter moves but the recording is silent: track routing, monitor settings, and a verification pass."
seo_title: "OBS Application Audio Capture Not Working: Fix Silent Recordings"
seo_description: "Diagnose OBS Application Audio Capture when the meter moves but the recording is silent: track routing, monitor settings, and a verification pass."
keywords:
  - "obs application audio capture not working"
date: "2026-11-15T18:46:08+08:00"
publishDate: "2026-11-15T18:46:08+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

When **obs application audio capture not working** presents as a moving meter in the mixer but a silent recorded file, the capture itself is usually healthy. The break is almost always downstream of the source: the wrong track is selected in Advanced Audio Properties, the source is routed to a track the recording format does not write, or the file is being played back through a player that only reads track 1.

This guide walks the Application Audio Capture (Beta) source on Windows 10 2004 and later, where the source exists. On macOS and Linux the equivalent is a window or output capture path, and the same routing logic still applies.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves in OBS, file is silent on every player | Source not assigned to the recorded track | Advanced Audio Properties track checkboxes |
| Meter moves, file has audio only in some players | Multi-track file, player reads track 1 only | MediaInfo or ffprobe track listing |
| Meter moves, but only one app is audible in the file | Two app sources on the same track, one muted | Mixer mute icons and track assignment |
| Meter flat at zero for the target app | Wrong process selected or app using a different output device | Source properties, process list |
| Meter moves, file silent after a Windows update | Default output device changed, app moved to another endpoint | Windows Sound settings, OBS log |
| Meter moves, file silent only in the last few minutes | Disk write stall or encoder overload | OBS Stats dock, log file |

## Confirm the capture is actually working

Before touching routing, prove the source is receiving audio. Open the mixer and watch the Application Audio Capture channel while the target app plays something you can hear. If the bar moves, the capture path is fine and you can skip to track routing. If it does not move, the problem is upstream.

For an upstream problem, check three things in order:

1. The source properties list the correct process. Application Audio Capture binds to a process name, not a window title. If the app restarts, the binding can drop.
2. The app is outputting to the same device Windows is using. Some apps have their own output selector in settings and ignore the system default.
3. The source is not muted in the mixer and its volume fader is above zero.

If the meter is flat and the process is correct, remove and re-add the source. This re-binds it to the current audio session.

## Check track routing in Advanced Audio Properties

This is where most silent recordings originate. Right-click any source in the mixer or the Sources list and choose **Advanced Audio Properties**. Each source has a row of track checkboxes, numbered 1 through 6.

A source records only to the tracks whose boxes are checked. If Application Audio Capture has no boxes checked, the meter moves but nothing is written. If only track 2 is checked and your recording format writes track 1, the file will be silent in most players.

Set the Application Audio Capture row to track 1 unless you are deliberately building a multi-track recording. If you are building multi-track, confirm the recording settings match.

## Verify the recording format writes the tracks you expect

Open **Settings > Output**, then the **Recording** tab. The **Audio Track** dropdown controls which track is written when the format is a single-track container such as MP4 or MOV. For multi-track output you need MKV or a format that supports multiple audio streams, and you need the **Audio Tracks** field to list the tracks you assigned.

A common failure: the source is checked on track 2, the recording format is MP4, and the Audio Track dropdown is set to 1. The file records track 1, which is empty.

To inspect what a finished file actually contains, use ffprobe:

```bash
ffprobe -v error -select_streams a -show_entries stream=index,codec_name,channels -of csv=p=0 recording.mkv
```

Each line is one audio stream. If you see one stream and expected two, the recording format or the Audio Tracks field is wrong. If you see two streams and one is silent, the source routing is wrong.

## Read the OBS log for the real failure

The log records source creation, device changes, and encoder warnings. On Windows it lives at:

```
%APPDATA%\obs-studio\logs\
```

On macOS:

```
~/Library/Application Support/obs-studio/logs/
```

On Linux:

```
~/.config/obs-studio/logs/
```

Open the log from the session where the recording was silent and search for the source name and for `audio`. Lines about a failed audio session, a missing process, or an encoder overload point directly at the cause. Encoder overload in particular produces a file where the meter moved but the audio was dropped.

## Safe repair sequence

Work through these in order and stop when the file verifies. Each step is reversible.

1. Back up your scene collection first. In OBS choose **Scene Collection > Export** and save the JSON file somewhere outside the OBS profile folder.
2. In **Advanced Audio Properties**, check track 1 on the Application Audio Capture row. Leave other tracks as they were.
3. In **Settings > Output > Recording**, confirm the Audio Track dropdown includes track 1 and that the format supports the number of tracks you assigned.
4. Record a 15-second test with the target app playing a known sound.
5. Run the ffprobe command above on the test file and confirm the expected stream count.
6. Play the file in a player that exposes track selection, such as VLC under **Audio > Audio Track**, and confirm audio on the expected track.

### Verification pass condition

The repair is complete when a fresh test recording shows a moving meter during capture, ffprobe lists the expected number of audio streams, and playback in VLC with the correct track selected produces audible audio from the target application. If any of those three fails, the repair is not done.

### Rollback

If a change makes things worse, import the scene collection JSON you exported in step 1 via **Scene Collection > Import**. This restores track assignments, source properties, and mixer state to the pre-change configuration. Keep the exported file until you have recorded a full session successfully.

## When the problem is not routing

Some silent-recording cases are not track routing at all. If the meter moves, track 1 is checked, and the file is still silent, the source may be capturing the wrong audio session. This happens when an app spawns a child process that owns the audio stream, or when the app uses an exclusive-mode output device.

For those cases, the diagnostic path differs by source type. If you are capturing a specific window rather than a process, see [OBS capture audio from window only](/guides/obs-separate-audio-tracks-help-obs-desktop-audio-not-recording-1794652170-1/) for the desktop audio variant. If the source is a plugin rather than the built-in capture, see [audio plugin for OBS](/guides/obs-separate-audio-tracks-help-audio-plugin-for-obs-1794659848-17/). If the recording is multi-track and only one track is silent, see [OBS multi-track recording is silent](/guides/obs-separate-audio-tracks-help-obs-audio-not-recording-1794666970-4/).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## FAQ

### Why does the OBS meter move but the recording has no audio?

The meter shows what OBS is receiving, not what OBS is writing. The most common cause is that the source is not assigned to the track the recording format writes. Check Advanced Audio Properties and confirm track 1 is checked on the source row, then confirm the Audio Track dropdown in Output settings includes track 1.

### How do I record audio from one window only in OBS?

Use Application Audio Capture and select the process that owns the window's audio. This captures only that process and excludes everything else. If the app spawns child processes, add a second Application Audio Capture source for the child process and route both to the same track. Confirm the meter moves for each source before recording.

### Why is my OBS recording silent in one player but audible in another?

Multi-track recordings store separate audio streams in one file. Players that read only track 1 will play silence if your audio is on track 2. Open the file in VLC and use **Audio > Audio Track** to select the correct stream. If the audio is there, the file is fine and the player is the limitation.

### Does Application Audio Capture work on macOS or Linux?

No. Application Audio Capture is a Windows-only source that relies on the Windows audio session API. On macOS and Linux, use a window capture with audio, a loopback device, or a virtual audio cable. The track routing rules in this guide still apply to whatever source you use.

## Escalation for complex environments

If you have confirmed the meter moves, track 1 is checked, the format supports the track count, and the file still records silence, the problem is likely in the audio stack rather than OBS. Virtual audio cables, exclusive-mode drivers, and multi-device setups can produce this. The [diagnostic kit](/diagnostic-kit/) covers the deeper checks for those environments. If you would rather have the setup reviewed directly, you can [request a consultation](/#consult) and include your OBS log and a short test recording.
