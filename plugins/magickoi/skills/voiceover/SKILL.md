---
name: voiceover
description: Use when the user wants a voice-over, narration, dialogue between characters, a character that always speaks with the same voice, a new voice designed from a description, a cloned voice, a talking-head or lip-synced video, or a transcript. Picks voices from the MagicKoi voice library, saves them on characters, and generates speech and talking videos.
---

# Voice-over, character voices and talking videos

## Pick a voice

1. If the speaker is a saved character, check `list_characters`: a character with voices speaks with its first voice, so pass the character name as `voice`.
2. Otherwise call `list_voices` with a short query from the brief ("warm female narrator", "british", "energetic ad", `language: "zh"`). Offer 2–3 voices with their preview links and let the user choose. Library previews are free to play.
3. No good match: `design_voice` with a description (age, gender, accent, tone, pace) and a line from the real script as `preview_text`. It returns three auditions for 4 credits; let the user listen and pick.
4. The user's own voice or an employee's: `clone_voice` on their character, only after the user confirms the speaker consented. Needs 10–20 s of clean speech (5–60 s allowed) as a public https MP3, WAV or M4A (https://magickoi.com/upload).

Save the chosen voice on the character with `update_character` (`voice_ids`, first = default) or `create_character`. Saving is free, and every later `generate_speech` with that character sounds the same.

## Generate speech

- One speaker: `generate_speech` with `text` and `voice`.
- Dialogue: `turns`, one per line, each with its own `voice` (voice id or character). All voices in one request must come from the same engine: ElevenLabs (`el_…`), Gemini (`gm_…`) or Qwen and custom voices (`qw_…`, `cv_…`). Split mixed casts into separate requests.
- Direction: `style` per line ("warmly", "whispering", "excited"). ElevenLabs v3 also reads tags inside the text such as `[laughs]`, `[sighs]`, `[whispers]`; Gemini reads `<laugh>`, `<sigh>`, `<short pause>`.
- Pacing for video: about 2.5 English words or 4 Chinese characters per second. A 30 s ad is about 75 words.
- Price is per 1,000 characters (see `list_models` with `kind: "speech"`). Quote long scripts with the character count before generating.

## Talking video

`lip_sync` makes a photo speak the audio: pass `audio` (the `job_…` id from `generate_speech`, or a public audio URL) and `image_url` or `character`. Models:
- `kling-avatar` (default): natural presenter, 720p, or 1080p (Pro), up to 5 minutes; JPG or PNG photo
- `omnihuman-1.5`: most lifelike acting and gestures, best under 15 s
- `video-lipsync`: re-voice an existing video of one person (`video_url`)

It is priced per second of audio: quote it with the audio length first. It takes one to several minutes: poll `get_generation` with `wait_seconds: 45`.

## Transcripts

`transcribe` with a public audio or video URL (or a speech id). Set `timestamps: true` for word timings and speaker labels, for example to make subtitles.

## Rules

- Never clone or imitate a real person's voice without their consent, and never make someone appear to say something they did not agree to.
- Do not put prices, guarantees or claims in generated speech unless the user supplied them.
