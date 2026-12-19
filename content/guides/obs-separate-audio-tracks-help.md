---
title: "OBS Only Records One Audio Track: Fix Multi-Track Routing"
description: "Diagnose why OBS writes only one audio track, verify per-source track assignments, and confirm multi-track output in the recorded file."
seo_title: "OBS Only One Audio Track Recorded? Check Track Routing"
seo_description: "Diagnose why OBS writes only one audio track, verify per-source track assignments, and confirm multi-track output in the recorded file."
keywords:
  - "obs only one audio track"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Video Recording"
category_slug: "video-recording"
---

If OBS writes a recording with a single audio track, the usual cause is not a broken encoder or a missing device. It is track routing: every source is still assigned to Track 1, and the Advanced Audio Properties window was never changed, or the change was made in a scene collection that is not the one currently active. **obs only one audio track** is a routing symptom first and an encoding symptom second, so check routing before touching bitrate, codec, or container settings.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Recording has one audio stream, mixer shows several active sources | All sources left on Track 1 only | Advanced Audio Properties track checkboxes |
| Track 2–6 exist in settings but are empty in the file | Sources not assigned to those tracks | Per-source checkbox state, not the global track count |
| Multi-track worked yesterday, single track today | Scene collection, profile, or OBS version changed | Active profile and scene collection name |
| Source meters move but its track is silent | Source assigned to a track that is muted or unused | Track mute state and output mode |
| Multi-track file plays as one mixed stream in an editor | Container or editor is downmixing on import | Container format and import behavior |
| Only one track after remuxing | Remux kept a single track or dropped empty tracks | Remux source file and selected tracks |

## How OBS decides which tracks get written

OBS separates two things that are easy to confuse: the number of tracks the output is allowed to carry, and which sources feed each track. The first lives in Settings, the second lives per source in Advanced Audio Properties.

Open **Settings → Output → Recording** and look at the Audio Track count. That value only sets how many tracks the recorder may write. It does not assign anything. If the count is 1, no amount of per-source work will produce a second track. If the count is 6 but every source still has only Track 1 ticked, the file will contain one populated track and several empty ones, which many players and editors present as a single track.

Then open **Advanced Audio Properties** (the gear or three-dot menu in the Audio Mixer dock, or **Edit → Advanced Audio Properties**). Each row is a source, and the columns Track 1 through Track 6 are checkboxes. A source contributes to a track only when its box is ticked and the track is not muted. This is the single most common place where the setup silently collapses back to one track.

Two more details matter. First, the assignment is stored per scene collection, so switching collections can revert you to a single-track layout. Second, the output mode affects what is available: Simple mode hides most of this, so switch to **Settings → Output → Output Mode: Advanced** before troubleshooting.

## Diagnostic and reproduction steps

Work through these in order and note the result of each. The goal is to reproduce the single-track output deliberately, then confirm which layer is responsible.

1. Confirm the output mode. **Settings → Output → Output Mode** must be **Advanced**. In Simple mode, track count and per-source routing are largely out of your hands.
2. Confirm the track count. **Settings → Output → Recording → Audio Track** should be 2 or higher. Write down the number.
3. Inspect routing. Open **Edit → Advanced Audio Properties** and record which tracks each source has ticked. If every row shows only Track 1, you have found the cause.
4. Check track mute state. In the same window, confirm no track you intend to use is muted.
5. Record a short 20–30 second test with two clearly different sources (for example, a microphone and desktop audio) assigned to different tracks.
6. Inspect the resulting file outside OBS.

Use `ffprobe` to count the audio streams in the recording. This is the authoritative check, because it reads the container rather than trusting the mixer.

```bash
# Count audio streams in the recording
ffprobe -v error -select_streams a -show_entries stream=index,codec_name,channels -of csv=p=0 recording.mkv

# Show the full stream layout
ffprobe -hide_banner recording.mkv
```

On Windows, OBS logs live in `%APPDATA%\obs-studio\logs\`. On macOS, `~/Library/Application Support/obs-studio/logs/`. On Linux, `~/.config/obs-studio/logs/`. The current log is named with a timestamp; search it for the encoder and audio setup lines:

```bash
# Linux/macOS: confirm the encoder and audio track configuration
grep -iE "audio|track|encoder" ~/.config/obs-studio/logs/$(ls -t ~/.config/obs-studio/logs/ | head -1)
```

If `ffprobe` reports one audio stream while the log shows multiple tracks configured, the problem is routing. If the log shows only one track configured, the problem is the output settings or the active profile.

For source-specific silence where the meter moves but the recorded track is empty, the routing layer is still the first suspect, but the source itself may also be misconfigured. The guides on [capture card audio in OBS](/guides/obs-separate-audio-tracks-help-capture-card-audio-obs-1794664422-2/) and [game audio capture in OBS](/guides/obs-separate-audio-tracks-help-game-audio-capture-obs-1794664451-8/) cover the source-side checks that apply after routing is confirmed.

## Safe repair, verification, and rollback

Before changing anything, back up your configuration. OBS stores profiles and scene collections as JSON under the user data folder:

```bash
# macOS example: back up profiles and scenes before editing
cp -R "$HOME/Library/Application Support/obs-studio/basic" \
  "$HOME/obs-basic-backup-$(date +%Y%m%d)"
```

On Windows, copy `%APPDATA%\obs-studio\basic` to a dated folder. On Linux, copy `~/.config/obs-studio/basic`.

Repair steps, in order:

1. Set **Settings → Output → Output Mode** to **Advanced**.
2. Set **Settings → Output → Recording → Audio Track** to the number of tracks you actually need (2 is usually enough; 6 is the maximum).
3. Open **Edit → Advanced Audio Properties** and tick the correct track box for each source. Keep Track 1 as your mixed reference track and assign isolated sources to Track 2 and above.
4. Confirm no intended track is muted.
5. Record a fresh test clip. Do not reuse an old file for verification.

Verification pass condition: `ffprobe` lists the expected number of audio streams, and each populated track contains the source you assigned to it. A track that exists but is silent is a failure, not a pass. Play the file in a player that exposes track selection, or import it into an editor and confirm the tracks appear separately.

Rollback: close OBS, restore the backed-up `basic` folder over the current one, and reopen OBS. This returns profiles, scene collections, and routing to the pre-change state. If you only changed checkboxes, you can also revert them manually in Advanced Audio Properties, but the folder restore is faster and less error-prone.

## Container and editor behavior that mimics a routing fault

Some single-track reports are not OBS faults at all. Certain containers and import paths downmix or expose only one stream. If `ffprobe` shows multiple audio streams but your editor shows one, the file is fine and the import is the problem. Re-import with explicit track selection, or remux to a container that preserves all streams. Conversely, if `ffprobe` shows one stream, no editor setting will recover the missing tracks.

If you are troubleshooting a complex environment with multiple capture devices, virtual audio cables, or a streaming plus recording workflow, the [diagnostic kit](/diagnostic-kit/) walks through the layered checks in a structured order. For hands-on help with a specific setup, you can [book a consultation](/#consult).

![An OBS audio mixer showing separate microphone and desktop tracks](/images/service-detail-960.webp "OBS audio track routing check")

## FAQ

### Why does OBS record only Track 1 even though I enabled six tracks?

Enabling six tracks only sets the maximum the recorder may write. Each source still needs its track boxes ticked in Advanced Audio Properties. If every source has only Track 1 ticked, the file will contain one populated track and empty extras.

### Where is the multi-track setting stored, and why does it keep reverting?

Track assignments are stored per scene collection in the `basic` folder under your OBS user data directory. Switching scene collections, profiles, or restoring a backup can revert routing to a single-track layout. Check the active collection name before assuming the setting was lost.

### Can I fix a single-track recording after the fact?

No. If the file contains one audio stream, the other tracks were never written. Remuxing or re-encoding cannot recreate audio that is not in the container. You must correct routing and record again.

### Does the recording format affect how many tracks I get?

Yes, in practice. Some containers and editors handle multiple audio streams differently. Use a container that preserves all streams, and verify with `ffprobe` rather than relying on how a player displays the file.

### Why is Track 2 present but silent?

A silent track usually means a source is assigned to it but muted, or the source itself is not producing audio. Check the track mute state first, then confirm the source meter moves during recording. If the meter moves but the track stays silent, review the source-specific guides linked above.
