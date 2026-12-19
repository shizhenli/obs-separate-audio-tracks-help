---
title: "OBS Audio Crackling: Meter Moves but the Recording Has No Source Audio"
description: "Diagnose OBS audio crackling when meters move but recordings lose source audio: buffer checks, sample rate alignment, track routing, and rollback steps."
seo_title: "OBS Audio Crackling: Fix Meter Moves but No Source Audio"
seo_description: "Diagnose OBS audio crackling when meters move but recordings lose source audio: buffer checks, sample rate alignment, track routing, and rollback steps."
keywords:
  - "obs audio crackling"
date: "2026-11-15T18:46:08+08:00"
publishDate: "2026-11-15T18:46:08+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

**OBS audio crackling** that appears while the meter is still moving, yet the finished recording has no usable source audio, usually points to a buffer or clock problem rather than a muted source. The meter is fed from the audio callback before the encoder, so a moving meter proves the device is delivering samples to OBS, not that those samples survive resampling, mixing, and track assignment. Crackling is the audible edge of dropped or duplicated buffers; missing source audio in the file is the same fault taken one step further.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Crackle only during recording, meter steady | Encoder overload or disk write stalls | OBS Stats panel: dropped frames and CPU usage |
| Crackle in monitor, clean in file | Monitoring path or output device sample rate mismatch | Windows Sound settings and OBS Settings > Audio > Sample Rate |
| Crackle in file, clean in monitor | Track routing or encoder-side resampling | Advanced Audio Properties track checkboxes |
| Crackle plus one silent track | Source assigned to a track the output format does not carry | Output > Recording > Audio Track selection |
| Crackle starts after adding a plugin or filter | Filter chain latency or a VST with an unstable buffer | Disable filters one at a time on the source |
| Crackle on Bluetooth or USB headset only | Wireless codec or USB bandwidth contention | Switch to a wired device and retest |

## Reproduce the fault before changing anything

A controlled reproduction tells you whether the crackle is tied to load, to a device, or to the file format. Record a short clip with a known input, then inspect the result.

1. Open OBS and go to **Settings > Output**. Set Output Mode to Advanced so the audio track controls are visible.
2. Under **Recording**, note the container, encoder, and the Audio Track checkboxes. Write them down; you will compare against them later.
3. Open **Settings > Audio** and record the Global Audio Devices and the Sample Rate.
4. In the main window, open **Edit > Advanced Audio Properties** and note which tracks each source is assigned to, plus any Sync Offset or monitoring setting.
5. Start a recording, speak or play audio for 30 seconds, then stop. Watch the meter during the take and note whether the crackle is audible in monitoring, in the file, or both.

Then inspect the file and the logs from a terminal. On Windows, OBS logs live in `%APPDATA%\obs-studio\logs\`; on macOS, `~/Library/Application Support/obs-studio/logs/`; on Linux, `~/.config/obs-studio/logs/`.

```bash
# List recent OBS logs and show audio-related lines
ls -lt ~/.config/obs-studio/logs/ | head -5
LOG=$(ls -t ~/.config/obs-studio/logs/*.txt | head -1)
grep -iE "sample rate|audio|buffer|resampl|device" "$LOG" | tail -40

# Check the recorded file's actual audio streams and sample rate
ffprobe -hide_banner -show_streams -select_streams a recording.mkv

# Measure dropouts in the audio stream
ffmpeg -hide_banner -i recording.mkv -af astats=metadata=1:reset=1 -f null - 2>&1 | grep -iE "Peak level|Number of samples|DC offset" | head -20
```

If `ffprobe` reports a sample rate that differs from the OBS setting, or `astats` shows repeated peak-level resets, the crackle is being introduced during capture or encoding rather than in post. If the file contains only one audio stream when you expected several, the fault is track routing, not buffering.

## Fix the buffer, clock, and routing causes

Work through these in order. Each step is reversible, and each one has a clear pass condition.

**Align sample rates.** Set OBS **Settings > Audio > Sample Rate** to match the device rate reported by the operating system. A 48 kHz device feeding a 44.1 kHz OBS session forces continuous resampling, which is a common source of periodic crackle. On Windows, check **Sound Control Panel > Playback/Recording > Properties > Advanced**. On macOS, check **Audio MIDI Setup**. Restart OBS after changing the rate.

**Reduce encoder load.** If the Stats panel shows dropped frames or CPU above roughly 80 percent during the take, lower the recording encoder preset, switch from a software encoder to a hardware one, or reduce canvas resolution. Crackle that appears only under load is an encoder starvation symptom.

**Check track assignment.** In **Edit > Advanced Audio Properties**, confirm the source is ticked on a track that is also selected under **Settings > Output > Recording > Audio Track**. A source ticked on Track 3 while the recording only writes Track 1 will show a moving meter and produce a file with no source audio. This is the single most common cause of the exact symptom in this guide. For a deeper walkthrough of per-source routing, see [Audio Input Capture OBS: Meter Moves but Recording Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-input-capture-obs-1794659833-13/) and [Best Audio Settings for OBS Recording: When the Meter Moves but the File Has No Source Audio](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/).

**Isolate filters and plugins.** Disable every filter on the affected source, then re-enable them one at a time. VST plugins and noise suppression filters add latency and can misbehave when the buffer size changes. If the crackle disappears with filters off, the plugin is the cause, not OBS.

**Remove wireless and USB contention.** Bluetooth headsets and bus-powered USB interfaces drop samples when bandwidth is shared. Move the interface to a direct port, disable the Bluetooth device in OBS, and retest. If the crackle persists only on one device, the device driver is the variable.

**Reset the audio subsystem if the fault is persistent.** Close OBS, then restart the audio service. On Windows, run `net stop audiosrv && net start audiosrv` from an elevated prompt. On macOS, run `sudo killall coreaudiod`. On Linux, run `systemctl --user restart pipewire` or `pulseaudio -k`. Reopen OBS and repeat the reproduction.

## Verification pass condition

A fix is confirmed only when all of the following hold on a fresh 60-second test recording:

- The meter moves during the take and the recorded file contains the expected number of audio streams.
- `ffprobe` reports the same sample rate as the OBS setting.
- `astats` shows no repeated peak-level resets and no long silent gaps.
- Listening to the file end to end produces no crackle, and the source audio is present on the intended track.

If any condition fails, revert the last change before trying the next one. Changing several settings at once makes the result unreadable.

## Backup and rollback

Before editing settings, export a profile and scene collection from **Scene Collection > Export** and **Profile > Export**. OBS stores these under `%APPDATA%\obs-studio\basic\profiles\` and `scenes\` on Windows, with equivalent paths under `~/Library/Application Support/obs-studio/` on macOS and `~/.config/obs-studio/` on Linux. Copy the whole `obs-studio` folder to a dated backup directory first. If a change makes things worse, close OBS, restore the folder, and reopen. Keep the previous recording as a reference file so you can compare before and after with `ffprobe`.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## FAQ

### Why does OBS crackle only in the recording but not in my headphones?

Monitoring and recording use different paths. Monitoring plays the mixed signal directly; recording passes through resampling, track assignment, and the encoder. Crackle that exists only in the file points to encoder load, sample rate mismatch, or a track that is being written with the wrong format. Check the Stats panel and `ffprobe` output first.

### Can a moving meter still mean no source audio is recorded?

The meter reflects the source before track routing and encoding. A source can show activity while being assigned to a track the recording does not write. Open Advanced Audio Properties and confirm the source's track checkbox matches the Audio Track selection under Output > Recording.

### Does changing the OBS sample rate fix crackling permanently?

Only if the mismatch was the cause. Matching OBS to the device rate removes continuous resampling, but it will not fix encoder starvation, a faulty USB port, or a misbehaving plugin. Change one variable, record a test clip, and verify with `astats` before moving on.

### Where do I find the OBS log for audio errors?

Use **Help > Log Files > View Current Log** inside OBS, or open the logs folder directly: `%APPDATA%\obs-studio\logs\` on Windows, `~/Library/Application Support/obs-studio/logs/` on macOS, and `~/.config/obs-studio/logs/` on Linux. Search for sample rate, buffer, and device lines to see what OBS negotiated at startup.

## When the fault survives every local fix

If crackling and missing source audio persist after sample rate alignment, track verification, and a clean audio service restart, the problem is likely in the capture chain or the machine's audio stack. Related guides cover [Audio Output Capture OBS: Meter Moves but Recorded File Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/) and [OBS Application Audio Capture Not Working: When the Meter Moves but the File Is Silent](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/). For multi-device setups, virtual cables, or capture cards, the [diagnostic kit](/diagnostic-kit/) collects the logs and stream data needed to narrow it down. If you want a second pass over the configuration, you can [request a review](/#consult) with your log file and a short test recording attached.
