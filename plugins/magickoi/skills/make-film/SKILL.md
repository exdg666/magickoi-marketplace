---
name: make-film
description: Use when the user wants a finished multi-shot video with MagicKoi, such as a property or apartment promo, a brand film, an ad with a presenter and voice-over, a narrated story, or a short film, especially when they bring a script, reference video, location photos or existing footage. Plans it in a film project and guides the user step by step through script, keyframes, narration, clips and the assembled cut, with approval and a cost quote before every paid step.
---

# Make a film

A film project (`create_film_project`) holds the brief, script, characters, voice and every shot. Each project response has a `nextStep`; follow it. The user approves the script, each keyframe and each clip, and says yes to every paid step.

## 1. Brief (ask, keep it short)

- What it is for and where it will be posted → aspect ratio: 9:16 for Douyin, TikTok, Reels, Xiaohongshu; 16:9 for websites and listings.
- Length, and the script or key message. If the user gives a script, keep their wording; never rewrite a client's script without asking.
- A reference video for style: describe its structure back to the user (opening, middle, ending, pace, narration and subtitles) and say how you will follow it.
- Who appears: an existing character (`list_characters`) or new photos. Real people need consent (`consistent-character` skill).
- Materials: location photos, logos, footage already made by the team. Footage must be a public https link; `upload_asset` copies it into storage, or the user uploads at https://magickoi.com/upload.
- Budget: for a first pass, offer a short test (for example 15 s) on a cheap model before the full film.

Then write down the **intent** in one or two sentences and save it in the brief: who the video is for, what it should make them feel or do, and who the presenter is in this place (for example: "a promo for an apartment brand; the presenter is the host who welcomes residents home; viewers should feel warmly received"). Every shot's action and every prompt must come from this intent and the real setting, not from a generic pose.

Then `create_film_project` with title, brief (including the intent), aspect ratio, characters and the script.

## Requirements log (always)

Every time the user states a requirement, constraint, preference or decision (the client's needs, exact wording, style, length, budget, model, which take they approved), append it to the project at once with `update_film_project` `add_note`, in their words. When the user comes back, or asks what the task was, call `list_film_projects` / `get_film_project` and recap: the client and goal, the requirements log, the script, and what is done and what is next. Do not rely on chat history.

## 2. Script and shot list → approval

Split the script into shots of one idea each, 3–8 s. For every shot write: description (subject, action, camera, setting), the spoken `lines` (narration), or `on_screen_text` for a silent shot, and where existing footage or photos fit. About 4.5 Chinese characters or 2.5 English words per second of narration.

Show it as a numbered table. Save it with `update_film_project` (`shots`). After the user approves, set `script_status: "approved"`.

## 3. Voice

Pick the narration voice with the `voiceover` skill (library voice, designed voice, or the character's own cloned voice with consent) and save it as the project `voice_id`.

## 4. Keyframes → approval (cheap, do this before any video)

For each shot that needs a new video, `generate_image` with the character and location photos as references, the project aspect ratio, and "no text, no captions" in the prompt. Save each as `keyframe` (`shot_updates`). Show them all together and ask what to change. Edit with another `generate_image` using the keyframe as input. Mark approved ones `keyframe_approved`. Shots made of the team's existing footage use that footage as the clip directly.

## 5. Narration first

`generate_speech` for each shot's lines with the project voice; save each id as `narration`. The narration length decides how long each clip must be, so do this before rendering video. Play the audio to the user.

## 6. Clips → show settings, prompt and price, get a yes, render, review

1. For each shot: pick the model (`list_models`, `kind: "video"`) and a duration at least the narration length (rounded up to what the model supports). For a test or tight budget use the cheapest model that supports the inputs you need.
2. Write the video prompt in five parts, plainly:
   - **Subject**: who and where (the keyframe already shows them; do not re-describe the outfit).
   - **Action**: one simple, natural action for the whole clip that this person would really do in this place, given the intent (a host at a reception desk greets a guest walking in; a chef plates a dish; a tutor turns from the whiteboard). Offer the user two or three such actions with the feeling each gives, and let them choose. Avoid stiff, posed or robotic moves, and actions nobody would do on camera (staring at the desk, freezing mid-gesture, talking to empty air).
   - **Camera**: one slow move (push-in, gentle arc, slow pan) or a locked shot.
   - **Style**: light, mood, lens, pace.
   - **Constraints**: keep the set and any signage exactly as in the first frame, no new text or captions, no music.
3. **Before rendering, show the user a table for every shot: model, resolution, seconds, first frame, the full prompt (and a one-line translation in the user's language), and the estimated credits from `estimate_cost`, plus the total and the balance. Wait for an explicit yes.** Change the prompt and show it again if they ask; never render a prompt they have not seen.
4. **A presenter who speaks on camera**: lips must match the words. Either put the exact line in quotes in the prompt of a model that generates speech with the video (MiniMax H3 / H3 Max, Seedance with audio) so it lip-syncs natively, or render the clip and then `lip_sync` it (`video-lipsync`) with the shot's narration. Never lay narration over a clip where the person's mouth moves to nothing. If the presenter does not speak, say so in the prompt (mouth closed, listening, smiling) and use the narration as voice-over.
5. `generate_video` with the approved keyframe as the first frame. Save each id as `clip`.
6. Poll with `get_generation`. Show each clip; check face, outfit, location, motion and lips. Mark good ones `clip_approved`. A retake is a new paid generation: show the changed prompt and price, and ask first.

Existing footage: save its URL as the shot's `clip`; use `clip_start`/`clip_end` to pick a part (or `trim_video`). It needs no keyframe.

## How to write a natural shot (think this through before every prompt)

1. **Diagnose first.** If a previous take looked stiff or fake, name the cause: an action with no reason, a mouth moving to no words, a pose nobody holds. Fix the cause, not just the wording.
2. **Start from the intent and the real place.** Ask who this person is here and what would naturally happen next. A host behind a reception desk with a "welcome home" sign greets someone who just walked in: looks up, smiles, leans in a little, speaks. Every beat needs a reason the viewer can feel.
3. **Give the camera a viewpoint.** Treat it as someone's eyes (the guest walking up to the desk → a slow push-in), not a random move.
4. **Plan the sound.** Speaking on camera → the exact line in quotes for a model with native speech, so lips match; no music in the clip if narration or music is added later.
5. **Block the failures you expect.** Write them as constraints: never looks down, signage and text unchanged, no captions, no new objects.
6. **Prefer safe actions.** Hands, fast moves and props often break; offer a version without them.
7. **Say what is uncertain and the fallback** before spending: the generated voice may differ from the narration voice (clone it with `clone_voice`, or `lip_sync` to the narration), the line may run long or short, a gesture may deform.

Explain this reasoning to the user in a few lines together with the prompt, so they can correct the intent before credits are spent.

## 7. Assemble → review

Optional: an `end_card` (brand name and slogan, with a location photo as background) and `music_url`. Then `assemble_film`. It joins the approved clips in order, plays each shot's narration over it, holds or trims clips to fit, burns subtitles from the lines, and adds music and the end card. It costs a few credits; it does not generate missing shots.

Show the cut. Fix single shots or wording and assemble again; mark the project `status: "final"` when the user is happy. For another platform, `scale_video` to 9:16 or 16:9.

## Rules

- No paid generation without showing its settings, full prompt and price, and getting a yes. Never retry a failed or rejected generation silently.
- Keep the client's script word for word unless they ask for edits. Do not add prices, guarantees or claims they did not give.
- A real person's face or voice only with their consent. Do not make anyone appear to say things they did not agree to.
- References guide consistency but do not guarantee it; tell the user and review every clip.
