---
title: "Audio Plugin for OBS: Meter Moves, Recording Has No Source Audio"
description: "Diagnose an OBS audio plugin that shows meter movement but records silence: check track routing, plugin filters, and capture type, then verify safely."
seo_title: "Audio Plugin for OBS: Meter Moves but No Source Audio Recorded"
seo_description: "Diagnose an OBS audio plugin that shows meter movement but records silence: check track routing, plugin filters, and capture type, then verify safely."
keywords:
  - "audio plugin for obs"
date: "2026-11-18T12:03:25+08:00"
publishDate: "2026-11-18T12:03:25+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You added an **audio plugin for OBS** — a virtual audio device, an iShowU-style capture source, or a third-party filter — and the mixer meter bounces while the recorded file plays back silent. The most common root cause is not the plugin itself: it is that the source is monitored but not routed to the track that actually gets written to the file, or the plugin's output is being captured by a source that is muted or unassigned.

This guide walks through triage, reproduction, repair, and verification in that order. Work through it once, top to bottom, and you will know whether the fault sits in the plugin, the source, or the track assignment.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter moves, playback silent on all tracks | Source assigned to a track that is not enabled in Output settings | Settings > Output > Recording > Audio Track checkboxes |
| Meter moves, only one track silent | Track 2–6 enabled in Advanced Audio Properties but not in Output | Advanced Audio Properties track grid |
| Plugin filter added, meter drops to zero | Filter placed on the wrong source or set to a bypassed state | Filters dialog on the source |
| Meter moves on desktop audio, mic silent | Desktop audio captured via monitor, mic source muted or at -inf dB | Mixer fader and mute icon |
| Recording silent only on macOS | Screen capture source set to "None" for audio, plugin output not routed | Source Properties > Audio |
| Crackling or dropouts instead of silence | Sample rate mismatch between plugin and OBS | Settings > Audio > Sample Rate |

## Reproduce the fault before changing anything

A silent recording is easy to misdiagnose because OBS shows two different meters: the source meter in the mixer and the output meter in the main window. Confirm which one is moving.

1. Open OBS and look at the mixer panel at the bottom. Note which source meter is active.
2. Start a short recording with the plugin source playing audio. Speak or play a known tone.
3. Stop the recording and open the file in a player or import it into an editor.
4. If the file is silent but the mixer meter moved, the fault is downstream of the source: track routing, output encoding, or a filter.

For a repeatable test, generate a tone instead of relying on speech. On macOS or Linux:

```bash
# macOS: play a 440 Hz tone for 10 seconds
say -v Samantha "test tone" &
# or use sox if installed
sox -n -r 48000 -c 2 synth 10 sine 440

# Linux
speaker-test -t sine -f 440 -l 1
```

On Windows, use the Sound settings test tone or a short WAV file played through the same device the plugin captures. Record 15 seconds, stop, and inspect the file.

## Check track routing in Advanced Audio Properties

This is where most silent-track problems live. Right-click any source in the mixer and choose **Advanced Audio Properties**. Each source has a row of track checkboxes (Track 1 through Track 6) and an audio monitoring dropdown.

- A source can show meter movement while its track checkboxes are all unchecked. The meter reflects the source signal, not the recording path.
- Confirm the source has at least one track checked that is also enabled under **Settings > Output > Recording > Audio Track**.
- Check the **Audio Monitoring** column. "Monitor Off" is correct for recording; "Monitor and Output" can create feedback loops with virtual devices.

If you are capturing a virtual device created by a plugin, the device often appears twice: once as a system output and once as an input source. Only the input source should be routed to a track.

## Verify the plugin is actually in the signal path

Open the source's **Filters** dialog and confirm the plugin filter is enabled, not bypassed, and placed in the correct order. A noise suppression or gain filter placed after a capture filter can zero the signal if its threshold is wrong.

For virtual audio plugins, check the device in the operating system:

- **Windows:** Settings > System > Sound > Volume mixer, confirm the app is routed to the virtual device and the device level is above zero.
- **macOS:** System Settings > Sound > Output, confirm the plugin device is selected and the output volume is not muted.

If the plugin ships a control panel, open it and confirm the input and output channels are not swapped or set to a disabled bus.

## Read the OBS log for capture errors

The log records which sources initialized and whether audio devices opened. On Windows the log is at `%APPDATA%\obs-studio\logs\`; on macOS it is `~/Library/Application Support/obs-studio/logs/`; on Linux it is `~/.config/obs-studio/logs/`. Open the most recent file and search for the source name and for audio errors:

```bash
grep -iE "audio|wasapi|coreaudio|pulse|source" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)
```

Lines mentioning a failed device open, a sample rate mismatch, or a source that initialized with zero channels point directly at the plugin or device configuration.

## Safe repair sequence

Make changes one at a time and record after each change so you can attribute the fix.

1. Enable the correct track in **Settings > Output > Recording > Audio Track** and in Advanced Audio Properties for the plugin source.
2. Set **Settings > Audio > Sample Rate** to match the plugin device (commonly 48000 Hz) and restart OBS.
3. Remove or bypass filters on the plugin source, then re-add them one at a time.
4. If the plugin is a virtual device, recreate the source: remove it, add it again, and re-check track assignment.
5. For macOS screen capture, set the source's Audio to the plugin device rather than "None".

## Verification pass condition

A repair is confirmed only when a fresh recording meets all of these:

- The mixer meter moves during capture.
- The recorded file shows non-zero waveform amplitude in an editor.
- The file's audio track count matches the tracks you enabled.
- Playback through speakers produces the expected sound without dropouts.

If any condition fails, revert to the previous configuration before trying the next change.

## Backup and rollback

Before editing, copy your OBS profile and scene collection. They live under `%APPDATA%\obs-studio\basic\profiles\` and `scenes\` on Windows, `~/Library/Application Support/obs-studio/basic/` on macOS, and `~/.config/obs-studio/basic/` on Linux. Copy the entire `obs-studio` folder to a dated backup directory. To roll back, close OBS, restore the folder, and reopen. If a plugin caused instability, remove its files from the OBS plugins directory and restart before restoring the profile.

For related capture-type issues, see [audio input capture OBS](/guides/obs-separate-audio-tracks-help-audio-input-capture-obs-1794659833-13/) and [audio output capture OBS](/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/). If you are on macOS, the [audio capture Mac OBS](/guides/obs-separate-audio-tracks-help-audio-capture-mac-obs-1794659821-10/) guide covers device-specific routing. For environments with multiple virtual devices and capture cards, the [diagnostic kit](/diagnostic-kit/) provides a structured checklist. If you need hands-on help, you can [book a consultation](/#consult).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## FAQ

### Why does the meter move but the recording is silent after installing an audio plugin?

The meter shows the source signal before track routing. The plugin source is likely unchecked on the track that Output > Recording writes to, or the track is disabled in Output settings. Check both places.

### Is iShowU audio capture on OBS Mac known to record silence?

It can, when the screen capture source's audio is set to "None" or the virtual device is selected as an output but not added as an input source. Confirm the device appears as an input source and is routed to an enabled track.

### Does an OBS plugin for Windows audio capture need a restart?

Most virtual audio devices require OBS to restart after installation so the device enumerates. If the source shows no meter after adding it, restart OBS and re-add the source.

### Can a filter cause a silent recording while the meter still moves?

Yes. A gain, noise suppression, or compressor filter with an extreme threshold can attenuate the signal to near zero. Bypass filters one at a time and record after each change to isolate the culprit.
