---
name: lip-sync-video
description: Use when the user wants to animate a portrait, avatar or existing presenter video so the person speaks a script or audio track with synchronized lip movement using MagicKoi.
---

# Lip-sync talking video

## Steps

1. Confirm the visual source: a clear front-facing portrait URL, a saved character (`list_characters`), or an existing single-speaker video URL (`video_url`).
2. Confirm the audio source: an existing public audio URL, or generate speech first via `generate_speech` (using a library voice or saved character voice).
3. Pick the model:
   - `kling-avatar` (default): natural presenter up to 5 minutes (720p/1080p)
   - `omnihuman-1.5`: expressive gestures and acting, best under 15 seconds
   - `video-lipsync`: dub or re-voice an existing video
4. Quote total credits based on audio duration and wait for user approval.
5. Call `lip_sync`, then poll `get_generation` with `wait_seconds: 45` until finished. Offer `add_subtitles` as an optional next step.

## Consent rule

Never lip-sync a real person without the user's confirmation that the person consented.
