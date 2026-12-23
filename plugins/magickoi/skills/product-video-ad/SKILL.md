---
name: product-video-ad
description: Use when the user wants a video ad, product showcase, unboxing-style clip or animated product shot from a product photo or description, for TikTok, Reels, Shorts, Meta ads or a website. Uses the MagicKoi video tools.
---

# Product video ad

Make a short product video that keeps the real product recognisable.

## Steps

1. **Brief.** Confirm the platform and format (9:16 for TikTok/Reels/Shorts, 1:1 or 4:5 for feeds, 16:9 for web), length (5–15 s works best), the hook in the first second, and whether they want voice-over or music in the generated audio.
2. **Product image.** Get a public https URL of the product (upload at https://magickoi.com/upload if needed). If the photo is cluttered, first make a clean hero shot with the `product-photos` skill.
3. **Choose how to steer the model:**
   - The video should open on the product → `first_frame_image_url` = product shot.
   - The product should appear inside a new scene (held by a person, on a table in a café) → `reference_image_urls` = [product], and refer to it as [Image1] in the prompt.
4. **Quote and confirm.** `estimate_cost` with `kind: video`, the model (default `seedance-2.5`), `duration_seconds` and resolution. Suggest a 5 s 720p test first when the user is unsure.
5. **Generate** with `generate_video`, then poll `get_generation` (`wait_seconds: 45`) until it finishes. Share the link and the credits spent.

## Prompt template

"[Shot and camera move]. [Product] [action that shows the benefit]. [Setting and lighting]. [Style: e.g. clean premium commercial, bright UGC, cinematic]. Audio: [music mood / sound effects / voice-over line in quotes]."

Example: "Slow push-in on [Image1] standing on a wet black stone, water droplets sliding down the bottle, cold blue rim light, then the camera orbits to show the label. Premium cosmetic commercial. Audio: deep calm synth pad and a soft water splash."

## Tips

- One clear action per 5 seconds; list actions in order for longer clips.
- Keep text overlays out of the generated video; offer to describe captions the user can add in their editor.
- For several variants (different hooks), quote the full batch first.
