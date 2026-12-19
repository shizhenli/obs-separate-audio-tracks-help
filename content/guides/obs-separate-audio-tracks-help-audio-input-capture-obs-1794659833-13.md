---
title: "Audio Input Capture OBS: Meter Moves but the Recording Has No Source Audio"
description: "Trace why an OBS audio input capture source meters correctly but records silence: track routing, monitoring, device conflicts, and a verified fix."
seo_title: "Audio Input Capture OBS: Meter Moves, Recording Is Silent"
seo_description: "Trace why an OBS audio input capture source meters correctly but records silence: track routing, monitoring, device conflicts, and a verified fix."
keywords:
  - "audio input capture obs"
date: "2026-11-18T08:02:42+08:00"
publishDate: "2026-11-18T08:02:42+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

A live meter with a silent recording almost always means the source is reaching the mixer but not the file: the track checkbox for that source is off, the recording is set to a track the source does not feed, or the device is being captured by a second application. The meter proves the device works; it says nothing about where the audio is written.

**audio input capture obs** problems follow this pattern more than any other, because the Audio Input Capture source sits in the mixer and looks healthy while its output never reaches the encoder. Work through the checks below in order and you will usually find the fault in the first two.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves, file is silent, other sources record fine | Track checkbox for this source is unchecked | Mixer > source > gear icon > Properties > Audio Tracks |
| Meter moves, every track in the file is silent | Recording set to a track number no source feeds | Settings > Output > Recording > Audio Track |
| Meter moves, file has audio but it is the wrong device | Two Audio Input Capture sources on the same hardware | Sources list > duplicate source > Properties > Device |
| Meter moves in OBS, other apps also hear the mic | Exclusive device access or a second capture client | OS sound settings > device > Advanced > Exclusive Mode |
| Meter moves, recording is silent only in multi-track output | Advanced Audio Properties track matrix mismatch | Edit > Advanced Audio Properties |
| Meter moves but drops to zero when recording starts | Device sample rate mismatch or Bluetooth headset profile switch | Settings > Audio > Sample Rate vs device rate |

## Confirm the fault before changing anything

Reproduce the problem in a short, controlled take so you are not debugging a 40-minute recording.

1. Open **Edit > Advanced Audio Properties**. This is the authoritative view of which tracks each source feeds. The grid of checkboxes under Track 1 through Track 6 is what the encoder reads.
2. Note the track number checked for your Audio Input Capture source. If nothing is checked in that row, you have found the fault.
3. Open **Settings > Output**. Under Recording, read the **Audio Track** dropdown. If it is set to Track 2 and your source only feeds Track 1, the file will be silent even though the meter moved.
4. Record 10 seconds while speaking, then stop.
5. Inspect the file rather than trusting the player. From a terminal, list the streams:

```bash
# Show every audio stream and its channel layout in the recording
ffprobe -hide_banner -show_streams -select_streams a "recording.mkv"

# Measure loudness per stream to confirm real signal, not just a stream header
ffmpeg -hide_banner -i "recording.mkv" -map 0:a -af volumedetect -f null -
```

A stream that exists but reports `mean_volume: -91.0 dB` is a silent track, not a missing one. That distinction matters: a missing stream points to track selection, a silent stream points to routing or device capture.

On Windows, OBS writes logs to `%APPDATA%\obs-studio\logs\`. On macOS, `~/Library/Application Support/obs-studio/logs/`. On Linux, `~/.config/obs-studio/logs/`. Search the newest log for the device name to confirm OBS opened the device you expect:

```bash
grep -i "audio\|wasapi\|coreaudio\|pulse\|pipewire" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)
```

If the log shows the device opening and then a second open attempt or a fallback to a different device, you have a device contention problem, not a routing problem.

## Fix the routing first, then the device

Routing fixes are non-destructive and should be tried before touching drivers or reinstalling anything.

- **Enable the track.** In Advanced Audio Properties, check the track that your recording output uses. If you record multi-track, check the track you intend to carry this source and confirm the output is set to that same track number.
- **Align output and source.** Settings > Output > Recording > Audio Track must match a track the source feeds. Recording to Track 1 while the source feeds Track 2 produces a silent file with a moving meter.
- **Remove duplicate captures.** Two Audio Input Capture sources on the same microphone will both meter, but only one may be routed. Delete the unused one rather than muting it.
- **Check monitoring.** Monitoring set to "Monitor and Output" is fine; "Monitor Off" is also fine. Monitoring does not affect the recording, but a monitor-only setup can mask a routing error because you hear the audio yourself.
- **Verify the device in Properties.** Open the source's Properties and confirm the Device dropdown names the hardware you are actually speaking into, not a virtual cable or a disconnected USB interface that Windows kept as a ghost entry.

If the meter moves but the file stays silent after these steps, move to device-level checks: disable exclusive mode on the input device, set the device and OBS to the same sample rate (48 kHz is the safe common value), and disconnect Bluetooth headsets that switch profiles when a recording starts. Related symptoms on other source types are covered in [Audio Output Capture OBS: Meter Moves but Recorded File Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/) and [Capture Card Audio in OBS: Meter Moves but No Source Audio in Recording](/guides/obs-separate-audio-tracks-help-capture-card-audio-obs-1794664422-2/).

## Verification pass condition

A fix is only confirmed when all of the following hold on a fresh recording:

1. The meter moves during the take.
2. `ffprobe` lists an audio stream for the track you intended.
3. `volumedetect` reports a mean volume well above the silence floor, typically between -30 dB and -12 dB for speech.
4. Playback in a player other than OBS reproduces the audio.

If the stream exists but measures near -91 dB, the routing is still wrong. If the stream is absent entirely, the output track selection is still wrong. Do not accept "it sounds fine in the mixer" as verification.

## Backup and rollback

Before editing, copy your profile so you can return to a known-good state:

```bash
# Back up the active profile and scene collection (paths vary by OS)
cp -r "$HOME/Library/Application Support/obs-studio/basic/profiles" \
      "$HOME/obs-profile-backup-$(date +%Y%m%d)"
```

On Windows the equivalent source is `%APPDATA%\obs-studio\basic\profiles`. To roll back, close OBS, restore the backed-up folder over the profile directory, and reopen. If you changed device settings at the OS level, note the original values (sample rate, exclusive mode, default device) before changing them so you can revert.

## FAQ

### Why does the OBS meter move but the recording has no audio from my microphone?

The meter reflects the source's input signal after gain and filters, before track routing. A silent recording means the source is not checked on the track the output uses, or the output is set to a different track number. Check Advanced Audio Properties and Settings > Output > Recording > Audio Track together.

### Does monitoring affect whether audio is recorded?

No. Monitoring controls what you hear through your speakers or headphones. It has no effect on the encoded file. A monitor-only setup can hide a routing fault because you hear the audio while the file stays silent.

### Why is only one track silent in a multi-track recording?

Each source has its own row in Advanced Audio Properties. If the microphone row has Track 2 checked but the recording output is set to Track 1, that source is absent from the file. Confirm the matrix and the output track number match.

### Can another application cause OBS to record silence?

Yes. If a second program holds the device in exclusive mode, OBS may open it, show a meter briefly, and then lose the stream. Disable exclusive mode on the device and close other capture clients before recording. For complex setups with virtual cables and multiple interfaces, the [diagnostic kit](/diagnostic-kit/) walks through signal-path isolation, and you can [book a session](/#consult) if the fault persists after these checks.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

For related routing faults, see [Best Audio Settings for OBS Recording: When the Meter Moves but the File Has No Source Audio](/guides/obs-separate-audio-tracks-help-best-audio-settings-for-obs-recording-1794659852-18/) and [OBS Application Audio Capture Not Working: When the Meter Moves but the File Is Silent](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/).
