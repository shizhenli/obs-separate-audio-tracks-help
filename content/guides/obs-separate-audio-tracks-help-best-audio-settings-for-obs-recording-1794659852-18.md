---
title: "OBS Meter Moves but Recording Is Silent: Fix Audio Track Routing"
description: "Diagnose why OBS meters move while recordings stay silent: check track routing, Advanced Audio Properties, and verify with ffprobe before re-recording."
seo_title: "OBS Audio Settings for Recording: Meter Moves, File Silent"
seo_description: "Diagnose why OBS meters move while recordings stay silent: check track routing, Advanced Audio Properties, and verify with ffprobe before re-recording."
keywords:
  - "best audio settings for obs recording"
date: "2026-11-21T14:58:41+08:00"
publishDate: "2026-11-21T14:58:41+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

A moving meter with a silent recording almost always means the source is reaching the mixer but not the track that gets written to disk. OBS separates monitoring from recording: the meter shows what the mixer hears, while the file only contains sources assigned to the active recording tracks. Getting the **best audio settings for obs recording** starts with confirming that assignment, not with raising gain.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Meter bounces, exported file is silent | Source assigned to a track that is not enabled for recording | Settings > Output > Recording > Audio Track, then Advanced Audio Properties |
| Only one track has audio in a multi-track file | Other sources left on Track 1 only, or tracks 2-6 disabled | Advanced Audio Properties track checkboxes per source |
| Mic records, desktop audio does not | Desktop source routed to an unused track, or monitor-only device | Source track assignment and Windows/macOS output device |
| Audio present in playback but quiet or clipped | Gain staging, not routing | Mixer fader levels and filter chain |
| Audio missing only in MP4/MOV, fine in MKV | Container or remux issue | Remux the recording and inspect with ffprobe |

## Confirm the routing before touching levels

Open **Settings > Output**, set Output Mode to **Advanced**, and look at the Recording tab. The **Audio Track** dropdown selects which track the encoder writes. If it is set to Track 1 and your microphone sits on Track 2, the meter moves and the file stays silent. This is the single most common cause of the symptom.

Next, open **Edit > Advanced Audio Properties** (or the three-dot menu on any source in the Audio Mixer). Each row has a source name, a volume fader, a balance slider, and six track checkboxes. A source records only if at least one checkbox is ticked and that track number is enabled in the Recording output settings.

A practical check pattern:

1. Note the track number enabled under Settings > Output > Recording.
2. In Advanced Audio Properties, tick that same track for the source you expect to hear.
3. Confirm the source is not set to **Monitor Off** with no track ticked; Monitor Off only silences your speakers, it does not stop recording, but a missing track tick does.
4. Record ten seconds, then inspect the file.

If you are isolating a single input, the same logic applies to [Audio Input Capture OBS: Meter Moves but Recording Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-input-capture-obs-1794659833-13/), where device selection adds a second failure point.

## Inspect the file and the log, not the meter

The meter is a monitoring signal. The file is the ground truth. Use ffprobe to list streams and confirm how many audio tracks were written:

```bash
ffprobe -v error -show_entries stream=index,codec_type,codec_name,channels,sample_rate \
  -of compact=p=0:nk=1 recording.mkv
```

A file with one audio stream when you expected three tells you the encoder only wrote one track. To check whether a specific track is silent, measure its volume:

```bash
ffmpeg -i recording.mkv -map 0:a:0 -af volumedetect -f null - 2>&1 | grep mean_volume
ffmpeg -i recording.mkv -map 0:a:1 -af volumedetect -f null - 2>&1 | grep mean_volume
```

A mean volume near -91 dB indicates digital silence on that track. Compare each track index against the checkbox layout you set in Advanced Audio Properties.

OBS also writes a log per session. On Windows it lives at `%APPDATA%\obs-studio\logs\`, on macOS at `~/Library/Application Support/obs-studio/logs/`, and on Linux at `~/.config/obs-studio/logs/`. Search for the audio setup block:

```bash
grep -iE "audio|track|device" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)
```

Look for lines showing which tracks were enabled and which devices failed to open. A device that failed to initialize will still show a meter if a duplicate source is active, which is why the log matters.

## Safe repair sequence

Work in this order so you change one variable at a time.

1. **Back up your profile.** Copy the folder under `%APPDATA%\obs-studio\basic\profiles\` (Windows) or `~/Library/Application Support/obs-studio/basic/profiles/` (macOS) to a dated backup folder. This is your rollback.
2. **Set the output track.** Settings > Output > Recording > Audio Track. For multi-track, enable tracks 1 through 3 or 4 as needed.
3. **Assign sources.** Advanced Audio Properties: tick the intended track for each source. Keep the microphone on Track 1 and desktop audio on Track 2 as a simple baseline.
4. **Check sample rate consistency.** Settings > Audio: set Sample Rate to 48 kHz and Channels to Stereo. Mismatched rates between a capture device and OBS can cause a source to drop out of the mix.
5. **Record a short test.** Ten to fifteen seconds with speech and system sound.
6. **Verify.** Run ffprobe and volumedetect as above. The pass condition is: the expected number of audio streams exists, and each track you enabled shows a mean volume above roughly -60 dB when that source was active.

If verification fails, restore the backed-up profile folder and repeat from step 2. Do not stack changes; a single mis-ticked checkbox is easier to find than five simultaneous edits.

For desktop-specific routing problems, [OBS Desktop Audio Not Recording: Fixing a Silent Track in Multi-Track Recordings](/guides/obs-separate-audio-tracks-help-obs-desktop-audio-not-recording-1794652170-1/) covers device-level causes that survive a track fix.

## When the routing is correct but audio is still missing

If tracks are ticked and the file still has silence, the problem is upstream of the mixer. Common causes include a capture device opened exclusively by another application, a virtual cable routed to the wrong endpoint, or a plugin filter muting the source. Check the filter chain on the source: right-click the source, choose **Filters**, and disable any noise gate, compressor, or VST that could be attenuating to silence. A gate with a high threshold will produce a moving meter on transients and near-silence in the file.

For plugin-related silence, see [Audio Plugin for OBS: When the Meter Moves but the Recording Has No Source Audio](/guides/obs-separate-audio-tracks-help-audio-plugin-for-obs-1794659848-17/).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If you are running multiple capture devices, virtual cables, and a DAW on the same machine, the interaction between endpoints is hard to reason about from a single log. The [diagnostic kit](/diagnostic-kit/) is built for that kind of environment and can shorten the isolation process.

## FAQ

### Why does my OBS meter move but the recording has no audio?

The meter reflects the mixer output, not the encoder input. The source is almost certainly assigned to a track that is not enabled under Settings > Output > Recording > Audio Track. Tick the matching track in Advanced Audio Properties and re-test.

### How do I record separate microphone and desktop audio tracks in OBS?

Enable tracks 1 and 2 under Settings > Output > Recording, then in Advanced Audio Properties tick Track 1 for the microphone and Track 2 for desktop audio. Leave both unticked on tracks you do not use to avoid empty streams.

### Why is only Track 1 present in my multi-track recording?

Either the other sources have no track checkbox ticked, or the output is set to a single track. Confirm the Recording tab lists the tracks you expect, then verify with ffprobe that the file contains the same number of audio streams.

### Does Monitor Off stop OBS from recording audio?

No. Monitor Off only silences local playback. Recording depends on the track checkboxes and the enabled output tracks. If the file is silent with Monitor Off, the track assignment is the cause.

If you have worked through routing, filters, and device checks and the file is still silent, a short session through [consultation](/#consult) can help identify the remaining variable without guessing.
