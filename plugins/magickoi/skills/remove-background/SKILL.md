---
name: remove-background
description: Use when the user wants to cut out a subject, product, portrait or logo onto a clean transparent PNG background with MagicKoi.
---

# Remove background

Use `remove_background` when the user needs an isolated subject with a transparent PNG background (e-commerce product cutouts, profile portraits, stickers, logos or compositing layers).

## Steps

1. Make sure the source image is a public https URL (if the user attached a local image in chat, point them to https://magickoi.com/upload or `get_upload_url`).
2. Call `remove_background` with `image_url`.
3. Display the transparent PNG result as a Markdown image and offer natural follow-ups: placing the product into a studio scene (`product-photos`), upscaling (`upscale-image`), or animating into a product ad (`product-video-ad`).
