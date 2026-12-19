---
title: "OBS Audio Echo: Meter Moves but the Recording Has No Source Audio"
description: "Trace why OBS audio echo shows a moving meter while the recording stays silent, with track routing checks, log commands, and a safe rollback."
seo_title: "OBS Audio Echo: Meter Moves, Recording Has No Source Audio"
seo_description: "Trace why OBS audio echo shows a moving meter while the recording stays silent, with track routing checks, log commands, and a safe rollback."
keywords:
  - "obs audio echo"
date: "2026-11-15T18:46:08+08:00"
publishDate: "2026-11-15T18:46:08+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You hear the mic in your headphones, the OBS meter bounces, and the finished file is silent — or carries a doubled, echoing copy of the same source. That mismatch is usually not a driver failure. It is a routing problem: the source is monitored or duplicated in the mixer, but the track it feeds is not the track your recording or output mode actually writes. **obs audio echo** is the search term most people use for this symptom, and the fix almost always sits in the Advanced Audio Properties window rather than in Windows or macOS sound settings.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves, recording is silent | Source assigned to a track that is not enabled in Output settings | Settings > Output > Recording > Audio Track |
| Same audio heard twice, slightly offset | Source added twice (device plus application capture, or monitor plus desktop) | Mixer source list and Advanced Audio Properties |
| Echo only in headphones, file is clean | Monitoring enabled on a source that is also captured | Advanced Audio Properties > Audio Monitoring |
| Echo only in the file, headphones are clean | Two sources feeding one track, or a loopback device capturing OBS output | Mixer list, then check for a virtual cable or loopback |
| Mic missing but desktop audio present | Mic on a disabled track, or muted at the source | Track checkboxes and the mute icon on the source |
| Echo appears after adding a filter | Delay or duplicate filter on the source | Filters button on the source in the mixer |

## Reproduce the fault before changing anything

Work in a scratch scene collection so you can compare behavior without touching your live setup. Create one with Scene Collection > New, add a single mic source, and record ten seconds while speaking. Then open the file and listen. If the meter moved and the file is silent, you have reproduced the routing fault cleanly.

Next, inspect the routing in two places. First, right-click the source in the Audio Mixer and open Advanced Audio Properties. Each source has six track checkboxes and an Audio Monitoring dropdown. Second, open Settings > Output and confirm which tracks are enabled under Recording. A source checked on Track 3 while only Track 1 is enabled in Output will show a live meter and write nothing.

On Windows, the config lives at:

```text
%APPDATA%\obs-studio\basic\profiles\<Profile Name>\basic.ini
%APPDATA%\obs-studio\basic\scenes\<Scene Collection>.json
```

On macOS:

```text
~/Library/Application Support/obs-studio/basic/profiles/<Profile Name>/basic.ini
~/Library/Application Support/obs-studio/basic/scenes/<Scene Collection>.json
```

Search the profile for the track mask and the scene file for the source entries:

```bash
# Linux example; adjust the path for Windows or macOS
grep -n -i "Track" ~/.config/obs-studio/basic/profiles/*/basic.ini
grep -n -i "monitoring_type\|audio_tracks" ~/.config/obs-studio/basic/scenes/*.json
```

A `monitoring_type` of `2` means monitor and output, which is the usual cause of hearing the mic twice. A `monitoring_type` of `1` means monitor only, which can leave the meter moving while the source is excluded from the recorded mix in some configurations. The `audio_tracks` bitmask tells you which tracks the source feeds; a value that does not overlap the enabled output tracks explains a silent file immediately.

Logs are the fastest way to confirm what OBS loaded. Open Help > Log Files > View Current Log, or read the file directly:

```text
Windows: %APPDATA%\obs-studio\logs\
macOS:   ~/Library/Application Support/obs-studio/logs/
Linux:   ~/.config/obs-studio/logs/
```

Look for lines beginning with `audio settings reset` and any `Failed to open` or `device` warnings. If a device failed to open, OBS may fall back to a different endpoint, which produces a doubled or missing source rather than an obvious error dialog.

## Safe repair sequence

Change one thing at a time and record a short test after each step. The order below avoids the common trap of fixing the echo while breaking the recording.

1. Disable monitoring on every source that is also being recorded. In Advanced Audio Properties, set Audio Monitoring to Monitor Off for the mic and desktop sources. Use a separate monitoring path, such as your interface's direct monitoring, if you need to hear yourself.
2. Remove duplicate sources. If you have both an Audio Input Capture for a device and an Application Audio Capture for the app playing through that device, you are capturing the same signal twice. Keep one.
3. Align tracks. Check the source on Track 1, enable Track 1 under Settings > Output > Recording, and leave Tracks 2 through 6 for deliberate separation. If you want separate mic and desktop tracks, enable both tracks in Output and check each source on exactly one of them.
4. Check for loopback. A virtual cable or a Stereo Mix style device that carries OBS output back into OBS creates a feedback echo that grows over time. Remove that device from the scene collection.
5. Clear stale filters. Open the Filters dialog on the source and remove any Delay, Noise Suppression, or duplicate Gain entries you did not add deliberately.

For a source that still records silence after these steps, the problem is often specific to the capture type rather than the mixer. The guides on [Audio Input Capture OBS](/guides/obs-separate-audio-tracks-help-audio-input-capture-obs-1794659833-13/) and [Audio Output Capture OBS](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/) cover the per-device checks, and [Best Audio Settings for OBS Recording](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/) covers sample rate and channel mismatches that produce the same silent-file result.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Verification pass condition

A repair is only confirmed when all of the following hold on a fresh ten-second test recording:

- The meter moves while you speak, and the recorded file contains audible speech at a normal level.
- Playing the file back through headphones produces one copy of your voice, with no offset second copy.
- The file's channel layout matches what you expect. Check with `ffprobe` if you are unsure:

```bash
ffprobe -v error -show_entries stream=codec_name,channels,sample_rate -of default=noprint_wrappers=1 recording.mkv
```

- If you enabled multiple tracks, each track contains only the sources you assigned to it. Open the file in a player that lets you select audio tracks, or remux to separate files with `ffmpeg -i recording.mkv -map 0:a:0 track1.wav -map 0:a:1 track2.wav`.

If the file is still silent after the meter moved, the fault is upstream of the mixer. Capture the log and the `basic.ini` track lines before making further changes.

## Backup and rollback

Before editing profiles or scene collections, copy the whole `obs-studio` folder to a dated backup. On Windows that is `%APPDATA%\obs-studio`; on macOS it is `~/Library/Application Support/obs-studio`; on Linux it is `~/.config/obs-studio`. Close OBS first so the JSON files are not mid-write.

If a change makes things worse, close OBS, restore the backup folder over the original, and reopen. Scene collections and profiles are plain files, so a rollback is a copy operation rather than a reinstall. Keep the backup until you have recorded and played back a full session without echo.

## FAQ

### Why does OBS echo my mic only in the recording, not in my headphones?

Because the echo is being written, not monitored. Two sources are feeding the same track, or a loopback device is capturing OBS output back into the mix. Check the mixer for duplicate entries and remove any virtual cable or Stereo Mix device from the scene collection.

### Why does the meter move but the recording has no mic audio?

The source is checked on a track that is not enabled under Settings > Output > Recording. Open Advanced Audio Properties, note the track number, then enable that same track in Output settings. Also confirm the source is not muted and its volume is above zero.

### Can monitoring cause an echo in the final file?

Monitoring alone does not write to the file, but Monitor and Output combined with a second capture of the same device does. Set Audio Monitoring to Monitor Off for every recorded source and use hardware direct monitoring if you need to hear yourself.

### Does this apply to capture cards and application audio capture?

Yes, the routing logic is identical, but the device-level causes differ. See [Capture Card Audio in OBS](/guides/obs-separate-audio-tracks-help-capture-card-audio-obs-1794664422-2/) and [OBS Application Audio Capture Not Working](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/) for the specific checks.

## When to escalate

If you have confirmed track alignment, removed duplicates, disabled monitoring, and the file is still silent or doubled, the remaining variables are usually driver-level or environment-level: multiple audio endpoints with the same name, aggregate devices on macOS, or a virtual audio driver that reorders channels. Collect the current log, the profile's `basic.ini`, and a short test recording, then run the checks in the [diagnostic kit](/diagnostic-kit/). If you would rather have the setup reviewed directly, you can [book a session](/#consult) and bring those three files.
