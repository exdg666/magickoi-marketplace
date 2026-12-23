---
name: generate-music
description: Use when the user wants original background music, a jingle, ad soundtrack, or stem separation (splitting vocals and instrumentals) for videos and podcasts with MagicKoi.
---

# Generate music and separate audio stems

## Original music

1. Clarify mood, genre, tempo, duration and whether the track should be instrumental (recommended under voiceover) or include vocals.
2. Check cost with `estimate_cost` or `list_models` if generating multiple tracks and confirm before spending.
3. Call `generate_music` and return the playable audio URL.

## Separate vocals and instrumentals

When the user wants to isolate speech, remove vocals for karaoke/BGM, or extract clean instrumentals from an existing track or video:
1. Ensure the input media is a public https URL (https://magickoi.com/upload if needed).
2. Call `separate_audio` and return both separated stem links.
