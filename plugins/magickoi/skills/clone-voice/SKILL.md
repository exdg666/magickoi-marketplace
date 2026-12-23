---
name: clone-voice
description: Use when the user wants to clone a consented voice recording or design a custom reusable synthetic voice and attach it to a saved character in MagicKoi.
---

# Clone or design a reusable voice

## Design a new synthetic voice

1. Ask for age, gender, accent, tone, pacing and a sample line from the real script.
2. Call `design_voice` (returns three auditions). Let the user listen and choose one.
3. Save the chosen voice onto a character with `update_character` or `create_character`.

## Clone a real voice

1. Require explicit confirmation that the speaker gave consent to clone their voice.
2. Collect 10–20 seconds of clean speech (5–60 seconds supported, minimal background noise) as a public https MP3, WAV or M4A URL (https://magickoi.com/upload).
3. Call `clone_voice` attached to the speaker's character, then test it with a short `generate_speech` line.

Never clone or imitate a real person's voice without consent.
