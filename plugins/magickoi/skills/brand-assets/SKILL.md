---
name: brand-assets
description: Use when the user wants logo concepts, app icons, favicons, brand moodboards, mockups (t-shirts, mugs, signage, packaging, devices) or brand-consistent marketing visuals. Uses MagicKoi image generation.
---

# Brand assets

## Brand basics first

Collect the brand name, what it does, audience, 2–3 adjectives for the personality, colours (hex if known) and any existing logo URL. Reuse this "brand line" in every prompt, for example: "Brand: Lumen, calm and premium, colours #0F172A and #F59E0B, rounded geometric sans-serif."

## Logos and icons

- Use `gpt-image-2` or `nano-banana-2`, 1:1, and ask for "flat vector style, solid colours, plain white background, centred, no mockup".
- Put the exact brand name in double quotes and check the spelling in the result.
- Generate 3–4 directions as separate images after quoting the batch, then iterate on the chosen one by passing it in `input_image_urls`.
- `gpt-image-2` at 1K can make a transparent background when the prompt asks for one.
- Generated logos are concepts: recommend a designer vectorises the final one and that the user checks trademark availability.

## Mockups

Pass the logo URL in `input_image_urls` and describe the object: "Place the logo from the image on a white ceramic mug on a wooden café table, soft morning light, logo undistorted."

## Consistent campaign visuals

Keep the brand line identical across prompts and pass one approved visual as an input image for new ones.
