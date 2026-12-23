---
name: add-captions
description: Use when the user wants to transcribe audio or video, generate word-level timestamps, or burn styled subtitles and captions into a video for TikTok, Reels or YouTube Shorts with MagicKoi.
---

# Add captions and transcribe media

Turn any spoken clip into a subtitled social video or structured transcript.

## Steps

1. Get a public https URL for the video or audio (upload at https://magickoi.com/upload if needed).
2. Call `transcribe` with `timestamps: true` to inspect the spoken text, word timings and speaker labels.
3. Show the user any questionable names or brand spellings so they can fix typos before burning captions in.
4. Call `add_subtitles` on the video with the corrected transcript/subtitles and requested style/position.
5. Return the finished subtitled MP4 link and credits spent.
