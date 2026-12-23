---
name: edit-images
description: Use when the user wants to change an existing image, such as replacing or removing the background, removing or adding objects, changing colours or clothing, restyling, extending the scene, or combining several images into one. Uses MagicKoi image generation with input images.
---

# Edit images

Edits are prompts plus input images. The model redraws the image, so say clearly what must stay the same.

## Steps

1. Get each image as a public https URL (upload at https://magickoi.com/upload if needed).
2. Write the edit as: what to keep → what to change → how it should look. For example: "Keep the woman, her pose and her face exactly the same. Replace the background with a sunny Lisbon street, warm late-afternoon light, matching shadows."
3. Call `generate_image` with the URLs in `input_image_urls`, `aspect_ratio: auto` to keep the original framing, and the default model `nano-banana-2`.
4. Show the result next to the original link and ask whether to refine.

## Combining images

Pass all images and refer to them by order: "Put the jacket from the second image on the person in the first image; keep the background from the first image."

## Model choice

- `nano-banana-2`: most edits, multi-image combinations, keeping faces and products.
- `gpt-image-2`: edits with exact text or layout, or a transparent background (1K only).
- `seedream-5.5`: photoreal fashion and portrait edits (each input image adds a credit).
- `flux-2-pro`: restyling into an art style.

Each edit is a new paid image, so mention the cost when the user asks for many small changes; combine several changes into one prompt where you can.
