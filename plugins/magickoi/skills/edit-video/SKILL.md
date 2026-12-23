---
name: edit-video
description: Use when the user wants to trim a video, resize or change aspect ratio, merge clips with audio, or extract still frames from a video using MagicKoi.
---

# Edit and post-process video

Use MagicKoi's deterministic media tools for fast, exact video edits without re-generating footage:

- **Trim**: `trim_video` — cut start/end timestamps to tighten hooks or remove dead air.
- **Resize / reframe**: `scale_video` — convert resolution or aspect ratio for TikTok/Reels (9:16), YouTube (16:9) or feed (1:1).
- **Combine video + audio / clips**: `merge_media` — splice multiple clips or mux a new voiceover/music track onto video.
- **Extract keyframes**: `extract_frames` — pull crisp still images from a video for thumbnails, end cards or image-to-video continuity.

## Steps

1. Confirm each input is a public https URL (upload at https://magickoi.com/upload if needed).
2. State the exact timestamps, target resolution or clip order, then call the matching tool.
3. Return the finished media URL and offer captioning (`add-captions`) if the clip contains speech.
