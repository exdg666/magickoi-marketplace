# Models and prompt tips

Call `list_models` for current options and prices; this page explains when to pick each model.

## Images

| Model id | Pick it for | Notes |
|---|---|---|
| `nano-banana-2` | Default. Prompt following, readable text in images, editing and combining up to 10 images | `aspect_ratio: auto` follows the first input image. 1K is enough for chat and social; 2K/4K for print and hero images |
| `gpt-image-2` | Precise layouts: posters, infographics, UI, packaging, product shots with exact text | Transparent background is possible at 1K. Up to 16 input images |
| `seedream-5.5` | Photorealistic people, fashion and lifestyle scenes, good value | Prompt needs at least 5 characters. Each input image adds a credit |
| `flux-2-pro` | Illustration, painterly and stylised art, product renders | Up to 8 input images. Only 1K and 2K |

Image prompt pattern: subject → setting → composition and camera → lighting → style → text to render (in quotes) → what to avoid.

## Videos

| Model id | Pick it for | Notes |
|---|---|---|
| `seedance-2.5` | Default. Best motion, native audio and speech, up to 30 s, up to 30 reference images | Refer to reference images in the prompt as [Image1], [Image2] … |
| `seedance-2.0` | Cinematic 1080p up to 15 s | |
| `seedance-2.0-fast` | Faster drafts | |
| `seedance-2.0-mini` | Cheapest tests | |
| `kling-4.0` | Realistic people and physics, 1080p, up to 30 s | 720p or 1080p |
| `minimax-h3` | Sharp 2K scenery and product shots | |
| `minimax-h3-max` | Low cost text-to-video or first-frame video | No reference images |

Video prompt pattern: shot type and camera move → subject and action, in order → setting and lighting → style → sound and dialogue (put spoken lines in quotes and name the speaker).

Ways to steer a video:
- **First frame** (`first_frame_image_url`): the video starts exactly on this image. Best for product shots and continuing a scene.
- **First + last frame**: the video moves from one image to the other.
- **Reference images** (`reference_image_urls`): keeps characters, products or style without fixing the first frame. Cannot be combined with first/last frame.

Start with 5 seconds at 720p to check the idea, then make the longer or higher resolution version once the user likes it.
