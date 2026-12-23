---
name: ugc-video-ad
description: Use when the user wants a UGC-style ad, creator testimonial, talking-head review, or a person speaking to camera about a product or app, with generated speech. Uses MagicKoi video generation with native audio.
---

# UGC video ad

Creator-style clips where a person talks to camera, made with Seedance 2.5's native audio.

## Steps

1. **Script first.** Write a 1–3 line script with the user: hook (problem or surprising claim), the product moment, a call to action. About 2.5 spoken words per second: 15 s fits roughly 35 words.
2. **Pick the creator.** Describe age range, look, outfit, setting (bathroom mirror, car, kitchen, desk) and tone. If the same creator must appear in several ads, use the `consistent-character` skill to make a reference portrait first.
3. **Product.** If the product must be visible, get its public https URL and pass it in `reference_image_urls`.
4. **Quote and confirm** with `estimate_cost` (`kind: video`, `seedance-2.5`, 9:16, the duration). 
5. **Generate** with `generate_video` (`aspect_ratio: 9:16`, `generate_audio: true`), then poll `get_generation`.

## Prompt template

"Handheld vertical selfie video, [creator description] in [setting], natural window light, authentic phone-camera look. She looks into the camera and says: \"[line 1]\" She holds up [Image1] and says: \"[line 2]\" Ends with a smile and says: \"[line 3]\" Natural room tone, no music."

## Tips

- Put every spoken line in double quotes and say who speaks it.
- Keep claims honest: no medical, financial or guaranteed-result claims, and do not imitate a real person or celebrity.
- Make 2–3 hook variants as separate videos for ad testing, after quoting the batch.
