---
name: product-photos
description: Use when the user wants e-commerce or catalog product images from a product photo, such as white-background shots, lifestyle scenes, different angles, colour variants or Amazon, Shopify and marketplace listing images. Uses the MagicKoi image tools.
---

# Product photos

Turn one product photo into store-ready images while keeping the product exactly as it is.

## Steps

1. **Get the product image as a public https URL.** If the user only attached it in chat, ask them to upload it at https://magickoi.com/upload and paste the link.
2. **Agree on the set.** Ask, or propose, what they need. A common set:
   - Clean white background, centred, soft shadow (marketplace main image)
   - Lifestyle scene where the product is used
   - Close-up of the key detail or texture
   - Scale shot in a hand or next to a familiar object
3. **Quote.** Call `estimate_cost` with `kind: image` and `count` set to the number of shots, then confirm.
4. **Generate one shot per call** with `generate_image`, passing the product URL in `input_image_urls`. Default model `nano-banana-2`; use `gpt-image-2` when exact packaging text matters.
5. Show each image as it arrives. Offer to redo any shot that changed the product.

## Prompt guidance

- Start with: "Keep the product from the image exactly the same: shape, colours, logo and label text."
- Then describe the new setting, surface, lighting (for example "soft diffused studio light from the left") and camera ("85mm, eye level, shallow depth of field").
- Marketplace main images: "pure white background (#FFFFFF), product fills about 85% of the frame, no props, no text".
- Aspect ratios: 1:1 for marketplaces, 4:5 for Instagram, 16:9 for website banners.
- Use 2K when the user will print or zoom; 1K otherwise.

## Check before showing

Look at the result against the original: if the logo, text or shape changed, say so and offer a retry with a stronger "keep identical" instruction or with `gpt-image-2`.
