---
name: property-tour-video
description: Use when the user wants a promotional or introduction video for an apartment, rental, hotel, homestay, show flat, office or other property, often with a presenter or host walking through the rooms. Plans the shots, keeps the presenter consistent with a MagicKoi character, and generates each clip.
---

# Property tour video

Plan and assemble it as a film project with the `make-film` skill; this skill adds what is specific to properties.

A short tour made of 4–8 clips of 5–10 seconds, usually with the same presenter in every shot.

## 1. Brief

Ask for, or propose:
- the property name and the one feeling it should give (for example "a warm home after work")
- format: 9:16 for Douyin, TikTok, Reels and Xiaohongshu; 16:9 for websites and listing pages
- total length (30–60 s is typical) and whether the presenter speaks (generated speech) or there is only music and ambience
- **real photos of the property**: entrance, lobby or reception, living room, bedroom, kitchen, balcony or view. Ask for these as public https URLs (upload at https://magickoi.com/upload). Promotional videos for real properties should show the real place; generated rooms that do not exist would mislead renters or buyers, so only invent rooms when the user says it is a concept or mood film.

## 2. Presenter

Use the `consistent-character` skill: check `list_characters`, or create the presenter with face photos, outfit photos and outfit description. Real people need their consent. Approve the character sheet before any video.

## 3. Shot list

Write a numbered shot list and agree on it before spending credits. A common structure:

1. Arrival: exterior or entrance, presenter walks in (establishing shot)
2. Reception or lobby: presenter greets the camera, says the property name
3. Living room: presenter walks through, camera follows, warm light
4. Bedroom or window seat: presenter sits by the window, calm moment
5. Kitchen or amenities: a detail that sells the place
6. Closing: presenter at the sign or logo wall, open-handed welcome, call to action line

For each shot: camera move, presenter action, which property photo it uses, and the spoken line if any (in double quotes; about 2.5 words or 4 Chinese characters per second).

## 4. Keyframes (recommended, cheap)

For each shot, `generate_image` with `character_ids: [presenter]`, the room photo in `input_image_urls`, and the film's aspect ratio. Prompt pattern: "Lin stands in the room from the last input image, [action], keep the room's layout, furniture and windows exactly as in that photo, [lighting], photorealistic." Show the keyframes and let the user approve or adjust them.

## 5. Quote and generate

1. `estimate_cost` for every shot (`kind: video`, `seedance-2.5`, duration, 720p; add `real_person: true` for a real presenter) and confirm the total with the user.
2. For each approved keyframe: `generate_video` with `first_frame_image_url` = the keyframe, `real_person: true` for a real presenter, `aspect_ratio` matching the film, and a prompt describing the motion and the spoken line.
3. If a shot has no keyframe, use `character_ids` plus the room photo in `reference_image_urls` instead.
4. Poll each with `get_generation` (`wait_seconds: 45`), save each as the shot's clip, and finish with `assemble_film` (narration, subtitles, music and an end card with the property name and slogan).

## 6. Voice-over (optional)

For narration in the presenter's own voice, use the `voiceover` skill: give the presenter a voice once (library voice, `design_voice`, or `clone_voice` with consent), then `generate_speech` with `voice` set to the presenter. For a shot where the presenter talks to camera with exact lip movement, `lip_sync` with the keyframe as `image_url` and the speech id as `audio`.

## Writing tips

- One action per 5 seconds. Slow, smooth camera moves suit property videos: push-in, slow pan, follow from behind.
- Keep the presenter's outfit identical in every shot by always using the same character.
- Do not put prices, availability or claims in generated speech unless the user supplied them.
