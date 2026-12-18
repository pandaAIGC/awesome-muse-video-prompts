# Reverse Prompting: From Video to Prompt

Reverse prompting means watching an existing clip and writing the
prompt that could have produced it. It is a study method, a recreation
tool, and a diagnostic: if you cannot describe a shot precisely, you
cannot reliably generate one like it. This document covers a manual
workflow, a director-interview method for expanding a storyboard, and a
continuity checklist for validating the result.

Note on ethics and rights: reverse prompting is for learning technique
and for recreating your own material. Do not use it to clone another
creator's distinctive work, characters, or branding for publication.
Borrow mechanisms, as in the case library in
`virtual-crew-workflow.md`, and make the result your own.

## Step 1: Watch in Passes

Do not try to capture everything in one viewing. Use four passes:

1. Story pass (sound on, full speed): What happens? What is the beat?
   Write one sentence.
2. Camera pass (muted): Where is the camera, how does it move, when
   does it cut? Note framing changes with timestamps.
3. Subject pass (pause and scrub): Who or what is in frame, wardrobe,
   props, action beats, expressions, and what changes over time.
4. Light and sound pass: Light direction, color palette, time of day,
   ambience, music, dialogue, and where sound leads or follows picture.

Extract stills at the first frame, midpoint, and last frame of each
shot. These three frames usually contain everything a prompt needs:
setup, peak action, and end state.

## Step 2: Fill the Shot Template

Write one block per shot. Be concrete and countable; vague words are
where recreations drift.

```text
Shot #:        duration, aspect ratio
Subject:       identity details, wardrobe, props (countable facts)
Setting:       location, era, key set elements, background activity
Action beats:  start state -> change -> end state, with timing
Camera:        framing, angle, lens feel, movement, speed
Lighting:      source, direction, hardness, color temperature feel
Palette:       3-5 dominant colors
Style:         medium (live action, 2D, 3D, stop motion), texture
Audio:         dialogue lines, ambience, music character, effects
Negatives:     what is notably absent (no text, no crowds, no cuts)
```

Distinguish observation from inference. "Golden-hour backlight" is an
observation; "shot on film" is an inference about process. Prompts
should contain observations, phrased as instructions.

## Step 3: Convert Observation to Prompt Language

- Present tense, active verbs: "she turns toward the window", not
  "she turned" or "a woman turning".
- Order matters: subject and action first, then setting, camera,
  lighting, style. Models weight early words heavily.
- Replace brand and celebrity names with descriptions. Names trigger
  refusals or imitation; descriptions transfer.
- Turn camera observations into standard vocabulary (see
  `camera-moves.md`): "the camera drifts closer" becomes "slow dolly
  push-in from medium shot to close-up".
- Quantify pacing: "over five seconds", "a beat of stillness, then a
  sudden turn". Duration words change motion speed.
- Keep one shot per prompt. If the reference cuts, you write two
  prompts and note the cut point.

## Step 4: Test, Compare, Iterate

Generate from your prompt, then compare side by side with the reference
stills. Score the differences in a fixed order:

1. Composition: framing, subject size, screen direction.
2. Identity: face, hair, wardrobe, props.
3. Action: beats present, in order, at the right speed.
4. Camera: move type, direction, smoothness.
5. Light and palette.
6. Style and texture.

Fix the highest-ranked mismatch first; lower fixes often resolve once
composition and identity lock. Change one variable per iteration and
log it. Two or three disciplined iterations teach more than twenty
random re-rolls.

Common translation errors:

- Describing the edit instead of the shot ("montage of...") in a
  single-clip prompt.
- Adjective piles ("beautiful, stunning, cinematic") with no concrete
  facts for the model to render.
- Forgetting the end state, so the clip wanders after the action.
- Copying dialogue into a visual prompt for a model without audio;
  move lines to the sound plan instead.

## Director-Interview Storyboard Expansion

When a storyboard is thin - a few frames and a vague idea - interview
it like a director. Ask the questions a crew would ask, answer in
writing, and let the answers become shots. This works solo, with a
collaborator, or with an AI assistant playing the crew roles from
`virtual-crew-workflow.md`.

Interview rounds:

### Round 1: Intent
- What should the audience feel at the end, in one word?
- What is the single image they will remember tomorrow?
- What must never appear (tone, content, style no-go list)?

### Round 2: Story
- What does the character want in this scene, and what blocks them?
- What changes between the first and last frame? If nothing changes,
  why is the scene in the film?
- Where is the turn - the moment the situation flips?

### Round 3: Coverage
- What is the widest shot that establishes place, and the closest shot
  that carries emotion?
- Which action needs a cutaway or insert (hands, object, reaction)?
- What can be shown instead of said? Which line can be deleted?

### Round 4: Camera and light
- Does the camera observe, participate, or confront? (Static, tracking,
  or handheld POV.)
- Where does light come from in the story world, and what does it mean?
- What color belongs to this scene, and what color must not enter it?

### Round 5: Sound
- What do we hear before we see the source?
- Is there a sound motif that returns at the climax?
- Where is silence more powerful than music?

Expansion rule: every answer that implies a visual becomes a shot or a
note on an existing shot. A two-frame board typically grows to six to
ten shots: establishing, character introduction, goal, obstacle,
reaction, turn, payoff, button. If it grows past twelve shots for a
short scene, you are probably writing a second scene.

Worked mini-example: board shows "girl, rainy street, lantern".
Interview answers: she is protecting the last lit lantern (want), wind
and rain threaten it (obstacle), a stranger's umbrella appears (turn),
she shares the light (payoff). Shots: wide rainy lane; close on hands
shielding flame; gust, flame bends; her face, decision; umbrella edge
enters frame; two-shot under umbrella; lantern steadies; wide, two
figures walk into warm light. Eight shots, each promptable.

## Continuity Validation Checklist

Run this before approving a recreated or expanded sequence. Mark each
item pass, fix-in-edit, or regenerate.

### Identity and wardrobe
- [ ] Same face, hair, age, and build in every shot
- [ ] Wardrobe identical: colors, layers, accessories, footwear
- [ ] Props consistent in shape, color, and which hand holds them
- [ ] No extra or missing characters between cuts

### Space and direction
- [ ] Screen direction preserved (movement left-to-right stays so)
- [ ] Eyelines match: characters look at who or what they address
- [ ] Background geography stable: doors, windows, landmarks unmoved
- [ ] Camera axis respected; no accidental mirror-flip of the set

### Light and color
- [ ] Light direction and time of day consistent across cuts
- [ ] Palette matches the art-direction block
- [ ] Exposure and contrast do not jump between adjacent shots

### Action and physics
- [ ] Action beats complete: start, change, end state all present
- [ ] Hands and fingers plausible at pause points
- [ ] Objects keep weight: liquids pour, cloth drapes, doors swing
- [ ] No morphing, melting, or identity swap mid-clip

### Sound
- [ ] Dialogue lines match script; voice consistent per character
- [ ] Ambience continuous across cuts, no sudden room-tone changes
- [ ] Music entries and exits motivated, levels under dialogue
- [ ] Effects synced to visible impacts

### Story
- [ ] Each shot earns its place; removing it would lose information
- [ ] The turn is visible, not only explained
- [ ] First and last frames make clean edit points
- [ ] A muted viewing still tells the story

A sequence that passes this list is ready for assembly. A sequence
that fails identity or direction items should be regenerated, not
rescued in the edit; audiences forgive soft focus, not teleporting
props.
