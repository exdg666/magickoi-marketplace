---
name: short-film
description: Use when the user wants a multi-shot video such as a short film, trailer, music-video sequence, explainer or story told across several scenes. Plans shots, makes keyframes and generates each clip with MagicKoi.
---

# Short film

Plan, then generate shot by shot so each clip can be approved before spending more.

## Steps

1. **Treatment.** Agree on the story in 3–5 sentences, the look (for example "35mm film, warm grade"), aspect ratio and total length.
2. **Shot list.** Break it into 3–8 shots of 5–10 s. For each: camera, action, setting, sound or dialogue.
3. **Characters.** If people recur, build references with the `consistent-character` skill first.
4. **Keyframes (recommended).** Generate one still per shot with `generate_image` in the film's aspect ratio. This is cheap and lets the user approve the look before video.
5. **Quote the whole film** with `estimate_cost` (one line per shot, `kind: video`) and confirm the total.
6. **Generate each shot** with `generate_video`, using its keyframe as `first_frame_image_url` (or the character references as `reference_image_urls`). Start the next shot while earlier ones are processing if the user agreed to the full budget; poll each with `get_generation`.
7. Deliver the clip links in order with the shot list, and explain that clips can be joined in any editor.

## Continuity

- Repeat the same style line in every shot prompt.
- Use the last frame idea: make the keyframe for shot N+1 by editing a still of shot N (`edit-images`).
- Keep dialogue to one or two short lines per shot.
