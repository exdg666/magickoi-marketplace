---
name: upscale-image
description: Use when the user wants to sharpen, enhance or upscale a low-resolution image, product photo, portrait or AI generation to 2K or 4K resolution with MagicKoi.
---

# Upscale image

Use `upscale_image` to turn a small, soft or compressed image into a crisp high-resolution asset ready for e-commerce listings, print, thumbnails or video keyframes.

## Steps

1. Confirm the source image is a public https URL (upload via https://magickoi.com/upload if needed).
2. If upscaling a batch of multiple images, check the cost with `estimate_cost` and confirm with the user first.
3. Call `upscale_image` with `image_url` (and target scale/resolution options from `list_models` when requested).
4. Return the upscaled image link alongside credits spent.
