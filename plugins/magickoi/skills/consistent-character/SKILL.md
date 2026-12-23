---
name: consistent-character
description: Use when the user needs the same person, mascot, avatar or presenter to look the same across several images or videos, such as a spokesperson for a promo video, a recurring creator in ads, a brand mascot, a comic or a series. Saves a MagicKoi character with a character sheet and reuses it by name.
---

# Consistent character

MagicKoi stores characters on the user's account. A saved character carries face photos, an outfit and a generated **character sheet** (front, three-quarter, side and back views plus close-ups, wearing the outfit). Passing it by name adds those references to every generation automatically.

## Is there one already?

Call `list_characters` first. If the user names a character that exists, use it; do not create a duplicate.

## Create a character

1. Collect:
   - a name, for example "Lin"
   - 1–4 clear face photos as public https URLs (upload at https://magickoi.com/upload if the user only attached them in chat)
   - optional outfit photos: screenshots of clothes are fine, and only the clothes are used, not the person wearing them
   - a short outfit description, for example "cream knit cardigan, beige silk blouse, brown wide-leg trousers"
   - a short description of what must not change, for example age range, hair and build
2. **Real people.** If the photos show a real person, set `is_real_person: true` and ask the user to confirm that they are that person or have their permission. Only then set `consent_confirmed: true`. Never assume consent, and never build a character of a celebrity or public figure from their photos.
3. Tell the user the character sheet costs credits (the tool description gives the number), then call `create_character`. Show the sheet and ask whether the face and outfit look right. If not, fix the photos or description with `update_character` and `regenerate_sheet: true`.

Users can also create and manage characters at https://magickoi.com/characters.

## Use the character

- Images: `generate_image` with `character_ids: ["Lin"]` and a prompt that names her: "Lin stands at the reception desk and smiles…".
- Videos: `generate_video` with `character_ids: ["Lin"]`. Characters of real people switch to Seedance 2.5 real-person mode automatically (480p or 720p, 5–30 s). Write the prompt with her name; the character references are added before any other reference images, and your own `[ImageN]` references are renumbered for you.
- To start a video on an exact composition, first make a keyframe with `generate_image` and `character_ids`, then call `generate_video` with that image as `first_frame_image_url` and `real_person: true` (for real people), without `character_ids`.

## Tips

- Change one thing at a time: pose, or setting, or outfit.
- Up to 3 characters per generation.
- A new outfit is a new look: update the character (or save a second one, for example "Lin – evening") instead of describing a different outfit in each prompt.
