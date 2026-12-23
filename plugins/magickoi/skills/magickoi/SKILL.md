---
name: magickoi
description: Use when the user wants to create or edit images, videos, voice-overs or talking videos with MagicKoi, asks which AI image or video model to use, what a generation costs, how many credits they have, or where a past generation is. Routes to the specific creative skills and covers account, credits, models and the rules every generation follows.
---

# MagicKoi

MagicKoi gives you image, video, speech and lip-sync models through the `magickoi` MCP tools. Every generation spends the user's MagicKoi credits, so cost and consent come first.

## Tools

| Tool | Use it to |
|---|---|
| `get_account` | See the signed-in email, current credit balance and history links |
| `list_models` | See models, options and prices. Check it instead of guessing limits |
| `estimate_cost` | Quote credits for an image or video before spending |
| `generate_image`, `edit_images` | Make or batch-edit images. Usually returns the finished image |
| `upscale_image`, `remove_background` | Upscale resolution or cleanly remove image backgrounds |
| `generate_video` | Start a video. Returns an id; the video takes 1–5 minutes |
| `get_generation` | Get status and the result for an `img_…`, `vid_…` or `job_…` id |
| `list_generations` | Find recent images, videos and audio on the account |
| `create_character`, `update_character`, `delete_character`, `list_characters` | Save a person or mascot with a character sheet and voices, and reuse it by name via `character_ids` |
| `list_voices` | Search the voice library and the user's own saved voices |
| `generate_speech` | Voice-over or multi-voice dialogue from text. Usually returns the audio |
| `design_voice` | Three new voice auditions from a description |
| `clone_voice` | Clone a consented recording onto a character |
| `lip_sync` | A photo or video speaks given audio (talking video). Returns a `job_…` id |
| `transcribe` | Transcript of audio or video, optional word timestamps |
| `generate_music`, `separate_audio` | Generate background music tracks or separate vocals and instrumentals |
| `create_film_project`, `update_film_project`, `get_film_project`, `list_film_projects` | Plan a multi-shot film: script, shots, keyframes, clips, narration, approvals, next step |
| `assemble_film` | Join approved shots with narration, subtitles, music and end card into one MP4 |
| `merge_media`, `add_subtitles`, `trim_video`, `scale_video`, `extract_frames` | Edit finished media |
| `upload_asset`, `get_upload_url` | Bring the user's own photos, footage or audio into storage |
| `submit_feedback` | Report a bug or feature request directly to the MagicKoi team |

If the tools are missing, the connector is not connected: tell the user to add MagicKoi from the connectors or plugins menu and sign in.

## Rules for every generation

1. **Quote before you spend.** For any video, any batch of more than one item, or anything over 20 credits, call `estimate_cost`, tell the user the total and their balance, and wait for a yes. A single image under 20 credits can go ahead when the user clearly asked for it.
2. **Never retry silently.** If a generation fails, say why. Failed generations are refunded automatically; only retry after the user agrees or after changing what caused the failure.
3. **Inputs must be public https URLs.** If the user attached a file in chat, you cannot pass it to the tools directly. Ask for a public link, or point them to https://magickoi.com/upload to upload it and paste the link back.
4. **Out of credits:** say how many credits are needed and the user's current balance, and let them know they can top up their MagicKoi account balance directly on https://magickoi.com before retrying. Do not suggest workarounds.
5. **Show results.** Show image URLs as Markdown images and give video URLs as links. Mention the credits spent.
6. **Videos are asynchronous.** After `generate_video`, tell the user it has started, then call `get_generation` with `wait_seconds` 45 until it succeeds or fails. Do not start the same video again while one is processing.

## Picking a model

Default to Nano Banana 2 for images and Seedance 2.5 for video unless the user names a model or the task fits another one better. See [references/models.md](references/models.md) for strengths and prompt tips.

## Which skill to use

- Store or catalog product shots from a product photo → `product-photos`
- High-converting static ad packs and multi-ratio creatives → `static-ads`
- A product video ad or product showcase clip → `product-video-ad`
- A creator-style talking ad or testimonial → `ugc-video-ad`
- Posts, thumbnails, banners and stories in the right sizes → `social-visuals`
- Changing an existing image (background, objects, style, combining images) → `edit-images`
- Cutting out a subject onto a transparent PNG background → `remove-background`
- Upscaling or sharpening a low-res image to 2K/4K → `upscale-image`
- The same person, mascot or character across many images and videos → `consistent-character`
- A finished multi-shot video with script, narration and subtitles (promo, brand film, property film) → `make-film`
- An apartment, rental, hotel or property introduction video → `property-tour-video` (uses `make-film` for assembly)
- A multi-shot story, trailer or short film → `short-film`
- Voice-overs, dialogue, character voices or transcripts → `voiceover`
- Cloning a consented voice or designing a custom voice → `clone-voice`
- Making a portrait or video speak an audio track (lip-sync) → `lip-sync-video`
- Transcribing video/audio and burning styled captions → `add-captions`
- Original background music or vocal/instrumental stem separation → `generate-music`
- Trimming, resizing, merging clips or extracting video frames → `edit-video`
- Logos, icons, mockups and brand visuals → `brand-assets`
