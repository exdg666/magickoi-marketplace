---
name: static-ads
description: Use when the user wants high-converting static ad creatives, headline/offer variations, or multi-ratio ad packs (1:1, 4:5, 9:16, 16:9) for Meta, Instagram, TikTok or Google Display with MagicKoi.
---

# Static ad creatives and multi-ratio packs

## Steps

1. Collect the product photo URL (optional), target platform/aspect ratios (`1:1`, `4:5`, `9:16`, `16:9`), offer or headline copy, and brand style.
2. Propose 3 distinct creative angles (e.g., clean studio hero, before/after or problem-solution, social-proof/lifestyle) and quote credits for the batch with `estimate_cost`. Wait for approval before generating batches.
3. Use `gpt-image-2` when exact typography/headline placement matters, or `nano-banana-2` when keeping an exact product photo intact across lifestyle scenes.
4. Generate the approved variations (`generate_image` or `edit_images`), show them as Markdown images, and offer to animate the winning static into a video ad (`product-video-ad`).
