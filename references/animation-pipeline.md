# Animated Short Pipeline

This document describes an end-to-end workflow for making a short
animated film (roughly 30 seconds to 3 minutes) with image and video
generation models. It is written from production experience: the order
of operations matters more than any single prompt trick. Text, stills,
and sound are cheap; video generations are the expensive, fragile step,
so everything that can be decided before generation should be.

## Overview

```text
Idea -> Story & script -> Character sheets -> Keyframes (stills)
     -> Mega-prompts -> Video generation -> Voice-over
     -> Assembly -> Sound mix -> Export
```

Two principles run through every stage:

1. Lock identity in stills before asking for motion. A character who is
   not stable in a still will not become stable in video.
2. Generate shots, not scenes. Each clip is one camera setup, one
   action, a few seconds long. Editing creates the scene.

## Stage 1: Story and Script

Write the story as a sequence of visible events. Animation audiences
read action, not interior monologue, so every beat should be something
a camera can see.

- Logline: one sentence with a character, a want, and an obstacle.
- Beat sheet: 5-9 beats (setup, inciting event, escalation, lowest
  point, turn, climax, resolution). For a 60-second short, 5 beats is
  plenty.
- Script: scene headings, action lines in present tense, dialogue kept
  short. Note the target duration of each scene; total runtime is the
  sum of shots you can afford to generate.
- Silent test: mute the dialogue in your head. If the story still reads,
  the film will survive weak lip-sync. If it does not, add visual beats.

Deliverable: `STORY.md` with logline, beats, script, and a shot count
estimate. Gate: someone who has not heard the idea can retell it after
one read.

## Stage 2: Character Sheets

A character sheet is a set of reference stills plus a written identity
block. Both halves matter: models use the images, and the text block
keeps prompts consistent when images cannot be attached.

For each main character, produce:

- Front, three-quarter, and profile views on a plain background.
- A full-body shot showing proportions, costume, and footwear.
- Three expressions (neutral, happy, worried) at the same angle.
- A size comparison if characters share frames (heights side by side).
- Detail callouts: signature prop, hairstyle silhouette, color codes.

Write the identity block once and reuse it verbatim, for example:
"a round-faced girl of about eight, black bob haircut with a red
ribbon, mustard-yellow raincoat, teal boots, holding a paper lantern".
Specific, countable details (one ribbon, two boots) survive generation
better than adjectives like "cute".

Also sheet the recurring locations and props: the room, the street, the
vehicle. Backgrounds drift just as faces do.

Gate: generate the character in a new pose from the sheet alone. If a
stranger would say it is the same character, proceed.

## Stage 3: Keyframes

A keyframe here is a still image that defines a shot's composition: the
first frame, and for bigger moves, the last frame too. Image-to-video
generation from a strong keyframe beats text-to-video for consistency
in almost every case.

- One keyframe per shot, matching the storyboard framing.
- Keep the style block identical across keyframes: same rendering
  description, palette words, and lighting words.
- Check screen direction now: characters who look left should keep
  looking left in the next shot unless the story turns them around.
- Leave headroom and look-room; video models crop and drift.
- For transitions, design matched pairs: end frame of shot A rhymes
  with start frame of shot B (same shape, color, or camera angle).

Gate: lay the keyframes in a row. The film should already read as a
comic strip. Fix story problems here, where fixes cost one still.

## Stage 4: Mega-Prompts

A mega-prompt is the complete, self-contained prompt for one shot,
assembled from reusable blocks so nothing is forgotten. A reliable
block order:

```text
[Style block] [Character identity block] [Location block]
[Action, in beats] [Camera move] [Lighting/mood]
[Duration and pacing] [Negative constraints]
```

Example skeleton:

```text
Soft 2D storybook animation, gouache texture, warm palette.
A round-faced girl of about eight, black bob haircut with a red
ribbon, mustard-yellow raincoat, teal boots. Rainy lane at dusk,
paper lanterns reflected in puddles. She lifts her paper lantern,
it flickers, she shields it with her free hand and smiles.
Slow push-in from medium shot to close-up. Gentle, hopeful mood.
Five seconds, calm pacing. No text, no extra characters,
no costume change.
```

Rules for mega-prompts:

- One action chain per shot. "She runs, jumps, and waves" becomes
  three shots or one confused clip.
- Describe motion in beats with cause and effect ("the lantern
  flickers, so she shields it") rather than a list of poses.
- Repeat identity details even when a reference image is attached;
  text and image reinforce each other.
- Put camera language in its own sentence (see `camera-moves.md`).
- End with negatives that match known failure modes for this shot.
- Keep a file of mega-prompts with shot numbers; this file is the
  film's source code and makes regeneration trivial.

## Stage 5: Video Generation

- Generate in shot order but review in story order; a missing middle
  shot is easier to spot in sequence.
- Budget attempts per shot (for example 4-8). When the budget is spent,
  simplify the shot: shorter action, wider framing, fewer characters.
- Prefer image-to-video from keyframes; use text-to-video for
  establishing shots and effects where identity matters less.
- Save every candidate with its prompt and seed. Today's reject is
  tomorrow's cutaway.
- Check the first and last frames of each clip for clean edit points:
  a blink, a held pose, or a camera settle makes cutting easy.
- Watch at full speed, then frame-step the action. Morphing hides at
  full speed and screams in slow motion; audiences pause too.

Gate: an assembly of raw selects, no sound, tells the story.

## Stage 6: Voice-Over and Dialogue

Decide early whether the film is narrated, dialogue-driven, or silent
with music. Narration is the most forgiving: no lip-sync, easy timing
changes, one voice to keep consistent.

- Record or synthesize VO before final assembly; picture cuts to the
  voice, not the other way around.
- One voice per character, documented with settings (voice ID, speed,
  pitch) so pickups match weeks later.
- Leave breaths and pauses in the script; a wall of speech forces
  frantic cutting.
- If characters speak on camera, keep lines short, mouths partly
  obscured or in profile where possible, and expect to cheat with
  cutaways. See `dialogue-audio.md`.

## Stage 7: Assembly

- Build the edit from selects and VO first (radio cut), then refine
  picture: trim heads and tails, add transitions only where motivated.
- Use sound bridges: next scene's ambience starting under the current
  shot hides a multitude of visual seams.
- Add music after structure works; music should not be load-bearing.
- Titles and credits last, in a font that matches the art direction,
  with text rendered in the editor, never generated in-frame.
- Export a review copy at delivery resolution and watch it on a phone,
  full screen, with sound. Small screens expose weak staging.

## Lessons Learned

- Stills are the cheapest place to be wrong. Every hour in keyframes
  saves several in regeneration.
- Consistency is a writing discipline before it is a model feature:
  verbatim identity and style blocks outperform clever paraphrase.
- Shorter shots fail less. Two clean 3-second clips beat one ambitious
  8-second clip that melts at second six.
- Hands, text, crowds, and mirrors are the four horsemen; design shots
  that need less of them, or accept stylization that hides them.
- The keep rate is the real budget. Track attempts per approved shot;
  if it climbs, the shot design, not the model, is usually at fault.
- Sound sells animation. A modest clip with confident ambience and
  music reads as intentional; a gorgeous clip in silence reads broken.
- Finish small. A complete 45-second film teaches more and travels
  further than an abandoned 5-minute epic.
- Archive the project: story, sheets, keyframes, mega-prompts, log,
  selects, and mix. The archive is the sequel's head start.
