---
title: "OBS Audio Not Recording on One Track: Fix a Silent Multi-Track Source"
description: "Diagnose why OBS audio is not recording on one track while other tracks work, then repair routing, verify the file, and roll back safely."
seo_title: "OBS Audio Not Recording: Fix One Silent Track in Multi-Track Files"
seo_description: "Diagnose why OBS audio is not recording on one track while other tracks work, then repair routing, verify the file, and roll back safely."
keywords:
  - "obs audio not recording"
date: "2026-11-24T09:02:38+08:00"
publishDate: "2026-11-24T09:02:38+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

You record a multi-track session, open the file, and find that one source is silent while the others are fine. When **obs audio not recording** affects only a single track, the cause is usually routing rather than capture: the source is assigned to a track number that your output format does not write, or the track is disabled in the recording output settings.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Mixer meter moves, but one track in the file is flat | Source assigned to a track not enabled in Output settings | Settings > Output > Recording > Audio Track checkboxes |
| All tracks silent, meters move | Track 1 disabled or recording output set to a format that drops audio | Output > Recording > Audio Track 1 and container format |
| Track 1 has audio, tracks 2+ are empty | Container or editor only reading the first stream | Container format and how the file is opened |
| Source silent in mixer too | Device, permission, or monitor issue upstream of routing | Source properties and OS input device |
| Audio present in preview, missing after remux | Remux or conversion step dropped extra streams | Remux command and stream mapping |

## Separate routing faults from capture faults

The fastest way to narrow this down is to decide whether the source is reaching the mixer at all. If the meter for that source moves in the OBS audio mixer, capture is working and the problem is downstream: track assignment, track enablement, or the container. If the meter is flat, stop looking at tracks and check the source itself.

Open the mixer with **View > Docks > Audio Mixer**. Watch the specific source while it produces sound. Then open **Settings > Output**, set Output Mode to Advanced if it is not already, and look at the Recording tab. Each audio track has a checkbox. A source assigned to Track 3 will not appear in the file if Track 3 is unchecked there, no matter what the per-source settings say.

Next, check the per-source assignment. Right-click the source in the Sources list, choose **Properties**, and look at the Audio Track checkboxes at the bottom of the properties dialog. This is where a microphone might be set to Track 2 only while the recording output writes Track 1 only.

## Inspect the actual file before changing anything

Confirm what streams the file contains. With FFmpeg installed, run:

```bash
ffprobe -hide_banner -show_streams -select_streams a recording.mkv
```

Each audio stream appears as a separate entry. If you see one audio stream and expected two, the file was written with one track. If you see two streams and one is silent, routing wrote an empty track. To check levels per stream:

```bash
ffmpeg -hide_banner -i recording.mkv -map 0:a:0 -af volumedetect -f null -
ffmpeg -hide_banner -i recording.mkv -map 0:a:1 -af volumedetect -f null -
```

A `mean_volume` near `-91 dB` indicates digital silence on that stream.

## Check the profile and logs

OBS stores profiles under the user configuration directory. On Windows that is `%APPDATA%\obs-studio\basic\profiles\<ProfileName>\basic.ini`; on macOS it is `~/Library/Application Support/obs-studio/basic/profiles/<ProfileName>/basic.ini`; on Linux it is `~/.config/obs-studio/basic/profiles/<ProfileName>/basic.ini`. Look for the `Track1`, `Track2`, and related keys under the audio section, and confirm the encoder track mask matches your intent.

Logs live in the same tree under `logs/`. Search the log for the recording start line and any encoder warnings:

```bash
grep -iE "audio track|encoder|recording start" ~/.config/obs-studio/logs/*.txt | tail -40
```

If the log shows the encoder initialized with fewer tracks than you assigned, the output settings are the culprit.

## Repair steps, verification, and rollback

Before editing anything, back up the profile. Close OBS, then copy the profile folder to a safe location:

```bash
cp -r ~/.config/obs-studio/basic/profiles/"Untitled" ~/obs-profile-backup-$(date +%Y%m%d)
```

On Windows, copy the equivalent folder from `%APPDATA%\obs-studio\basic\profiles\`.

Then apply fixes in this order:

1. In **Settings > Output > Recording**, enable every track you intend to write. Keep Track 1 enabled; many editors and players only read the first stream by default.
2. In each source's **Properties**, assign the source to the correct track or tracks. A microphone on Track 2 and desktop audio on Track 1 is a common, workable layout.
3. Choose a container that preserves multiple audio streams. MKV and MOV handle this reliably; MP4 support for multiple tracks varies by build and player.
4. Record a short test clip with both sources active and speaking or playing audio.

**Verification pass condition:** run `ffprobe` on the test clip and confirm the expected number of audio streams, then run `volumedetect` on each stream and confirm none reports `-91 dB` mean volume. If both conditions hold, routing is correct.

**Rollback:** if the test clip is worse, close OBS, delete the modified profile folder, and restore the backup copy. Reopen OBS and confirm your previous settings return.

## FAQ

### Why does OBS record only Track 1 even though I assigned other tracks?

Because the Recording tab in Output settings controls which tracks are written, independent of per-source assignment. Enable the additional track checkboxes there and re-record a test clip.

### Can I recover a silent track from an existing recording?

No. If the stream is digital silence, the audio was never written. Recovery is only possible when the stream contains audio that a player or editor is failing to expose, which you can confirm with `ffprobe`.

### Does remuxing an MKV to MP4 keep all audio tracks?

It depends on the mapping. A default remux may keep all streams, but some tools drop extras. Specify stream mapping explicitly and verify the output with `ffprobe` afterward.

### Why is one source silent in the mixer but fine in other apps?

The source is likely bound to a different device or blocked by OS permissions. Check the source properties and the system input settings before touching track routing.

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

If the fault is specific to a capture type rather than track routing, the related guides on [OBS Desktop Audio Not Recording](/guides/obs-separate-audio-tracks-help-obs-desktop-audio-not-recording-1794652170-1/) and [OBS Application Audio Capture Not Working](/guides/obs-separate-audio-tracks-help-obs-application-audio-capture-not-work-1794652181-4/) cover those paths. For broader capture issues where the meter moves but the file is silent, see [OBS Recording Audio](/guides/obs-separate-audio-tracks-help-obs-recording-audio-1794645716-3/).

For multi-machine or unusual capture chains, the [diagnostic kit](/diagnostic-kit/) collects the logs and stream data needed to isolate the fault. If you would rather walk through your setup directly, you can [book a session](/#consult).
