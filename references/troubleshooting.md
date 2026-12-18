# Troubleshooting AI Video

Most generation failures are not random bad luck; they are predictable
responses to shot design, prompt wording, or duration. This guide lists
the common failure modes, why they happen, and fixes in the order to
try them: cheapest first. The universal first fixes are always the
same - shorten the clip, simplify the action, widen the framing, and
strengthen the reference still.

## Face Drift

Symptoms: the character's face slowly changes age, features, or
identity across a clip or between shots.

Causes: weak or missing reference image, identity described with
adjectives instead of countable facts, long duration, extreme angles,
strong expressions, occlusions the model must invent behind.

Fixes:
- Start from a character sheet still (image-to-video) instead of text.
- Repeat the identity block verbatim in every prompt; do not paraphrase.
- Shorten clips; drift compounds with time. Cut on movement.
- Keep faces three-quarter or frontal; avoid full profile turns and
  looking straight down.
- Reduce expression range in the prompt ("soft smile", not "ecstatic
  laughter") and add emotion in the edit with music and reaction cuts.
- Regenerate the worst shot rather than grading around a stranger.

## Identity Swap Between Characters

Symptoms: two characters trade faces, clothes, or positions mid-clip;
a background person becomes the lead.

Causes: similar-looking characters, crossing paths, occlusion when one
passes in front of the other, prompts that name characters without
distinguishing details.

Fixes:
- Differentiate ruthlessly: hair silhouette, height, costume color.
  Two characters in similar outfits will merge.
- Avoid crossing and overlapping; stage characters in separate zones.
- One speaking character per clip; others react in cutaways.
- Describe positions ("the woman in red on the left") in every prompt.
- Split two-shots into singles and let editing imply togetherness.

## Extra Fingers and Broken Hands

Symptoms: six fingers, fused hands, hands melting into objects.

Causes: hands are small, articulated, and often occluded; models guess.

Fixes:
- Design shots that need less hand detail: wider framing, hands in
  pockets, holding large simple objects, gloves or mittens in winter
  scenes (a classic animation cheat).
- Specify the grip simply: "both hands wrapped around the mug" beats
  "fingers delicately tracing the rim".
- Avoid counting actions: typing, piano, counting on fingers, and
  intricate crafts are high-risk; show the result or a reaction instead.
- Use negative prompts where supported: "extra fingers, deformed hands".
- Freeze-frame check hands before approving; audiences screenshot.

## Morphing and Melting

Symptoms: objects change shape, backgrounds breathe, a door becomes a
window, textures crawl.

Causes: long clips, fast camera moves, busy backgrounds, ambiguous
prompts that let the model re-decide what things are.

Fixes:
- Shorten duration and slow the camera; stability loves stillness.
- Name background elements explicitly so they are decided once:
  "a blue door on the left, one round window".
- Reduce background population: crowds and traffic multiply morphing.
- Image-to-video from a locked keyframe anchors geometry.
- Cut before the melt: many clips are clean for four seconds and soup
  by seven. Use the clean part.

## Garbled Text

Symptoms: signs, labels, and screens show almost-letters.

Causes: models render text as texture unless specifically strong at it.

Fixes:
- Keep generated text out of frame: blank signs, turned labels,
  out-of-focus backgrounds.
- Add real text in the editor: titles, labels, and UI overlays are
  crisp, spellable, and revisable there.
- If text must exist in-world, keep it to one short word, large, and
  frontal, and budget retakes. Verify letter by letter.
- Blur or darken background signage in the grade to hide near-text.

## Physics Failures

Symptoms: liquids pour upward, cloth ignores wind, balls bounce
wrong, weightless walking, objects passing through tables.

Causes: models imitate the look of motion, not its causes; complex
interactions exceed their simulation.

Fixes:
- One physical interaction per shot; chain reactions get one link per
  clip, cut on impact.
- Describe cause and effect in order: "the cup tips, coffee spills
  across the table, she jumps back".
- Slow motion hides a multitude of physics sins and looks intentional.
- Choose camera angles that hide contact points (feet behind a counter,
  hands out of frame at the moment of grasp).
- Sound sells physics: a solid thud and cloth rustle convince the ear,
  and the eye follows.

## Wardrobe and Prop Inconsistency

Symptoms: jacket changes color, hat appears and vanishes, the red
mug becomes blue.

Causes: wardrobe mentioned once and forgotten, similar colors in the
palette, long sequences without reference.

Fixes:
- Put wardrobe inside the identity block, repeated every prompt.
- Pick signature colors that do not appear elsewhere in the scene.
- Sheet props like characters: one reference still, named consistently
  ("the chipped red enamel mug").
- Check first and last frames of adjacent clips side by side before
  assembly; mismatches hide at cut points.

## Camera Misbehavior

Symptoms: the camera drifts, orbits when asked to pan, zooms instead
of dollying, or moves through walls.

Causes: stacked move instructions, vague verbs ("cinematic movement"),
subject action confused with camera action.

Fixes:
- One move, standard vocabulary, start and end framing (see
  `camera-moves.md`).
- Separate sentences for subject action and camera action.
- Add "steady", "smooth", or "locked-off" explicitly; stillness must
  be requested, not assumed.
- If a move keeps failing, generate static and add a slow scale or pan
  in the editor. A post move is perfectly smooth and free.

## Lip-Sync and Audio Failures

Symptoms: mouths flap off-beat, voices change, dialogue is gibberish
or masked by music.

Fixes: shorten lines, one speaker per clip, reaction cutaways, voice
settings documented and reused, music ducked under speech. Full
treatment in `dialogue-audio.md`.

## Style Drift

Symptoms: shot three looks like a different film - glossier, darker,
more "3D" than the rest.

Causes: paraphrased style blocks, mixing models without a unifying
grade, reference stills from different sessions.

Fixes:
- Freeze the style block verbatim after art direction.
- Generate all keyframes in one session from the same references.
- Apply one color grade across the edit; grade is the great equalizer.
- Keep a style anchor frame and compare every new shot against it.

## When to Stop Regenerating

Set an attempts budget per shot before you start. When it is spent,
the shot - not your luck - is the problem. Redesign options, in order:

1. Shorter or wider version of the same shot.
2. Split into two shots with a cutaway between.
3. Show the result instead of the process.
4. Move the information to narration, a title, or sound.
5. Change models for this shot (see `multi-model-adaptation.md`).
6. Cut the shot; if the story survives, it was decoration.

Log the failure and the fix that worked. A personal failure log,
reviewed monthly, is the fastest prompt education available: patterns
you have named are patterns you stop paying for.
