---
name: social-visuals
description: Use when the user wants social media images such as Instagram posts, carousels, stories, YouTube thumbnails, LinkedIn or X banners, Pinterest pins, or blog header images in the correct sizes. Uses MagicKoi image generation.
---

# Social visuals

Images sized and composed for each platform.

## Sizes

| Placement | aspect_ratio |
|---|---|
| Instagram / Facebook feed | 4:5 (or 1:1) |
| Stories, Reels cover, TikTok cover | 9:16 |
| YouTube thumbnail, blog header, X post | 16:9 |
| LinkedIn / X banner | 21:9 (closest available wide ratio) |
| Pinterest pin | 2:3 |

## Steps

1. Confirm platform, message, audience and any text that must appear on the image (keep it to 2–6 words).
2. For text on the image use `nano-banana-2` or `gpt-image-2` and put the exact words in double quotes in the prompt.
3. For a carousel or a set, write all prompts first, keep one shared style line (colours, lighting, typography) in every prompt, quote the total with `estimate_cost`, then generate them one by one.
4. Show results inline and offer variations on the strongest one.

## Thumbnail pattern

"YouTube thumbnail, 16:9. [Subject with a strong expression] on the left third, [key object] on the right, bold headline text \"[3–5 WORDS]\" in thick white sans-serif with a dark outline, high contrast, saturated colours, clean background."
