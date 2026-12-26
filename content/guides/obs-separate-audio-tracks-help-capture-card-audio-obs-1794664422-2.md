---
title: "Capture Card Audio in OBS: Fix HDMI Sound Missing From Recordings"
description: "Diagnose capture card audio in OBS when the mixer meter moves but the recording is silent: track routing, monitoring, device selection, and verification steps."
seo_title: "Capture Card Audio OBS: Fix Missing HDMI Recording Sound"
seo_description: "Diagnose capture card audio in OBS when the mixer meter moves but the recording is silent: track routing, monitoring, device selection, and verification steps."
keywords:
  - "capture card audio obs"
date: "2026-11-21T14:58:41+08:00"
publishDate: "2026-11-21T14:58:41+08:00"
lastmod: "2026-12-26T23:25:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

A capture card that shows healthy activity in the OBS mixer but produces a silent recording is almost always a routing problem, not a hardware fault. The meter proves the signal reached OBS; the missing audio proves it never reached the track your recording writes to. When you troubleshoot **capture card audio OBS** setups, check track assignment and Advanced Audio Properties before you touch cables, drivers, or HDMI settings.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves, recording silent, other sources audible | Capture card source not assigned to the recorded track | Advanced Audio Properties > Tracks column |
| Meter moves, all tracks silent in the file | Recording output set to a track with no sources, or Track 1 disabled | Settings > Output > Recording > Audio Track |
| Meter moves, audio only in headphones | Monitoring enabled on the source but track routing is off | Source gear icon > Advanced Audio Properties > Audio Monitoring |
| Meter moves, file silent only in VLC or a player | Player is reading the wrong stream in a multi-track file | Player track selector, or remux to a single track |
| Meter moves, audio drops out mid-recording | Sample rate mismatch between card and OBS | Settings > Audio > Sample Rate vs. card format |
| Meter moves, file silent after a Windows update | Default device changed, or card re-enumerated | Settings > Audio > Global Audio Devices |

## Confirm the signal path before changing anything

The meter is your evidence that the capture card is delivering audio into OBS. What it does not tell you is where that audio goes next. OBS splits the path into three stages: the source, the track assignment, and the recording output. A silent file means one of those three stages is broken.

Start by opening the source properties. Right-click the capture card source in the Sources dock and choose Properties. Confirm the device selected is the card itself, not a webcam or a virtual device with a similar name. For a USB capture card, the audio device often appears as a separate entry such as "USB Video" or "Digital Audio Interface (USB Audio Device)." If the card has an HDMI audio input, verify the source is set to capture audio from the correct input rather than "None."

Next, open Advanced Audio Properties. Right-click the source and choose Advanced Audio Properties, or use the gear icon in the Audio Mixer. This window is where most silent-recording problems live. Look at the Tracks column. Each source has checkboxes for Track 1 through Track 6. If the capture card has no track checked, the meter will move but nothing will be written to the file.

Check the Audio Monitoring setting in the same window. If it is set to "Monitor and Output," you will hear the card in your headphones even when the track is unchecked. That combination is the most common cause of "I can hear it but the recording is silent." Monitoring and recording are independent paths.

## Reproduce the failure in a controlled test

Before you change settings, record a short test so you have a baseline. Use a 20-second clip with known audio: play a tone or speak into the card's input while recording. Then inspect the file.

On Windows, open the recording in a player that shows track selection, or use ffprobe to list streams:

```bash
ffprobe -hide_banner -show_streams -select_streams a "C:\Users\YourName\Videos\test-recording.mkv"
```

On macOS or Linux, the same command works with the path to the file:

```bash
ffprobe -hide_banner -show_streams -select_streams a ~/Movies/test-recording.mkv
```

Each audio stream appears as a separate entry. If the capture card's track is present but silent, the problem is upstream of the file. If only one audio stream exists and it is silent, the recording output is writing a track that has no sources.

You can also check the OBS log. On Windows it lives at `%APPDATA%\obs-studio\logs\`. On macOS it is at `~/Library/Application Support/obs-studio/logs/`. On Linux it is at `~/.config/obs-studio/logs/`. Open the most recent log and search for the capture card device name. Look for lines about audio device initialization and sample rate. A line such as "Audio device 'USB Audio Device' failed to initialize" or a sample rate mismatch warning points to a device-level problem rather than a routing problem.

## Repair steps that keep the rest of your scene intact

Work through these in order and test after each change. Do not change multiple settings at once, or you will not know which one fixed the problem.

1. Assign the capture card to the recorded track. Open Advanced Audio Properties, check Track 1 for the capture card source, and leave other tracks as they are. If you use multi-track recording, check the track that your recording output is set to.
2. Verify the recording output track. Go to Settings > Output > Recording and confirm the Audio Track dropdown matches the track you assigned. If it is set to Track 2 and your card is on Track 1, the file will be silent.
3. Set monitoring to "Monitor Off" unless you need to hear the card. Monitoring is for your ears, not for the file.
4. Match sample rates. In Settings > Audio, set the sample rate to 48 kHz, which is the standard for capture cards. Then check the card's own control panel or the Windows Sound settings and set the same rate. A mismatch can cause dropouts or silence in the recording even when the meter moves.
5. Re-select the device. In the source properties, choose a different device and then choose the capture card again. This forces OBS to reinitialize the audio path and clears stale device handles after a driver update or a sleep cycle.

If the capture card is a USB device, also check that it is plugged into a port that is not shared with a high-bandwidth device. A card that drops off the bus mid-recording can leave a silent track even though the meter looked healthy at the start.

## Verification pass condition

A repair is complete only when a fresh test recording meets all of these conditions:

- The OBS mixer meter moves while the card is active.
- The recorded file contains an audio stream for the capture card's track.
- Playing the file back produces audible card audio at a normal level.
- The file's audio stream count matches the number of tracks you intended to record.

If the meter moves but the file is still silent after these steps, the problem is likely in the recording output configuration rather than the source. Review the recording settings and confirm the track selection again.

## Backup and rollback

Before you change audio settings, export your OBS profile. Go to Profile > Export and save the profile to a location outside the OBS folder. If you use scene collections, export those as well. If a change makes things worse, import the saved profile to restore the previous state.

For a single setting change, note the original value before you edit it. If you change the sample rate, track assignment, or monitoring mode, write down what it was. Rolling back one setting is faster than rebuilding a profile.

If you are testing on a machine that also handles live production, do the test recording in a separate profile. That keeps your working scene collection untouched while you isolate the capture card audio problem.

## FAQ

### Why does the capture card meter move in OBS but the recording has no audio?

The meter shows the source is receiving audio. The recording writes only the tracks you assign in Advanced Audio Properties and select in Settings > Output > Recording. If the card is not checked on the recorded track, the meter moves and the file stays silent.

### Does enabling audio monitoring fix a silent capture card recording?

No. Monitoring sends audio to your headphones or speakers. It does not write to the recording track. In fact, "Monitor and Output" can make the problem harder to spot because you hear the card while the file remains silent. Set monitoring to "Monitor Off" and check the track assignment instead.

### Why is my capture card audio silent only in some players?

If you record multiple tracks, many players play only the first audio stream by default. The card may be on Track 2 or higher. Use a player that lets you select the audio stream, or remux the file to a single track for sharing. This is a playback issue, not a recording failure.

### Can a sample rate mismatch cause silent capture card audio in OBS?

Yes. If the card and OBS are set to different sample rates, the audio path can fail or drop out. Set both to 48 kHz and reinitialize the device by reselecting it in the source properties. Check the OBS log for device initialization warnings if the problem persists.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## Related guides and next steps

If the capture card is not the only source with this symptom, compare the behavior against [Audio Input Capture OBS: Meter Moves but Recording Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-input-capture-obs-1794659833-13/) and [Audio Output Capture OBS: Meter Moves but Recorded File Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/). Those guides cover the same track-routing failure on different source types.

For a broader check of recording configuration, see [Best Audio Settings for OBS Recording: When the Meter Moves but the File Has No Source Audio](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/). If you are troubleshooting a machine with multiple audio interfaces, virtual cables, or a streaming PC, the [diagnostic kit](/diagnostic-kit/) walks through the signal path in more detail. For hands-on help with a complex setup, you can [book a consultation](/#consult).
