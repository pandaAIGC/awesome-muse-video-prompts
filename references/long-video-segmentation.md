# Long Video Segmentation: Building 30s, 45s, and 60s Pieces

Most video models are strongest at five to ten seconds. Longer pieces are not generated; they are assembled.
This guide covers how to plan segments, keep them continuous, chain frames between them, stitch them, and
check the joins.

## Core Principle

A 60-second video is six 10-second clips that agree with each other. Agreement comes from three things you
control:

1. A written plan made before any generation.
2. Identical anchor text pasted into every segment prompt.
3. Frame chaining, so each segment starts where the last one ended.

If any of the three is missing, you get six unrelated clips with similar vibes and visible seams.

## Step 1: Write the Beat Sheet First

Before generating, write one line per segment:

```text
Seg 1 (0-10s):  Hook. She arrives, looks at the place.
Seg 2 (10-20s): Discovery. She finds the object / person / view.
Seg 3 (20-30s): Interaction. She uses it, talks, reacts.
Seg 4 (30-40s): Complication or turn. Something changes.
Seg 5 (40-50s): Payoff action. The best visual moment.
Seg 6 (50-60s): Button. Quiet ending, look to camera, logo, walk off.
```

Rules for the beat sheet:

- One beat per segment. If a line needs the word "and then" twice, split it or cut it.
- The strongest visual goes late, not first. Hooks promise; payoffs deliver.
- Every segment ends on a stable, readable frame. You will chain from that frame, so plan endings you can
  actually use: subject still or moving slowly, face visible, no motion blur.

## Recipes by Total Length

### 30 Seconds: 3 x 10s

Best for ads, product stories, single-scene character moments.

```text
Seg 1: Establish. Wide or medium, subject enters or is revealed.
Seg 2: Action. The core activity, closest framing.
Seg 3: Resolve. Reaction, hero angle, or walk-off ending.
```

Example, coffee shop morning:

```text
Seg 1 (0-10s): She pushes open the cafe door, bell rings, morning light behind her, looks around for a seat.
Seg 2 (10-20s): Seated by the window, she wraps both hands around a steaming cup, closes her eyes, first sip.
Seg 3 (20-30s): She opens a notebook, writes one line, looks up and smiles at camera. Hold two seconds.
```

### 45 Seconds: 3 x 15s or 5 x 9s

Use 3 x 15s when your model holds identity well at 15 seconds and the action is slow. Use 5 x 9s when action
is busy or identity is fragile; more, shorter segments drift less per segment.

```text
Seg 1: Hook image, movement already in progress.
Seg 2: Context, where we are and why it matters.
Seg 3: Main action, part one.
Seg 4: Main action, part two or escalation.
Seg 5: Payoff and button ending.
```

### 60 Seconds: 6 x 10s

Best for mini-stories, tutorials, travel sequences, music pieces.

```text
Seg 1: Hook (0-10s)
Seg 2: Setup (10-20s)
Seg 3: Development (20-30s)
Seg 4: Turn (30-40s)
Seg 5: Climax (40-50s)
Seg 6: Resolution / button (50-60s)
```

If your model caps at 5 seconds, double the segment count and halve the action per segment. Never cram a
10-second beat into a 5-second generation; rushed motion is the first thing viewers feel.

## Step 2: Define Continuity Anchors

Anchors are text blocks pasted verbatim into every segment prompt. Write them once, freeze them, and resist
improving them mid-project.

### Character anchor

```text
One woman in her late twenties, long dark-brown wavy hair worn loose, light freckles across the nose, cream
ribbed-knit midi dress, thin gold hoop earrings, white leather sneakers.
```

### Scene anchor

```text
Narrow rainy side street in Tokyo at night, wet asphalt reflecting pink and cyan neon, closed ramen shop with
noren curtain on the left, stacked crates on the right.
```

### Style anchor

```text
Shot on 35mm film, fine grain, warm skin against cool neon, gentle halation, natural contrast, no beauty
filter. Vertical 9:16.
```

### Negative anchor

```text
No extra fingers, no deformed hands, no face morphing, no identity change, no duplicate people, no text, no
watermark.
```

Rules:

- Paste, do not retype. Retyping introduces synonyms, and synonyms drift identity.
- Wardrobe, hair, and props belong in the character anchor, not in individual segment prompts.
- If the scene changes mid-piece, write a second scene anchor and note the exact segment where it takes over.
- Keep anchors in a project file next to the beat sheet so a later session can resume without reconstructing
  them from memory.

## Step 3: Write Segment Prompts

Each segment prompt is anchors plus three segment-specific parts: the action beats, the camera, and the audio.

Template:

```text
[Character anchor] [Scene anchor]
Action: 0-3s ... 3-7s ... 7-10s end on [stable end state].
Camera: [shot size, angle, lens feel, one move].
[Style anchor]
Audio: [ambience, dialogue if any].
Negative: [negative anchor plus segment-specific bans].
```

Segment-specific guidance:

- Begin each segment in the end state of the previous one: same pose, same prop position, same gaze direction.
- Describe the first second explicitly. "She is already seated, cup in both hands" prevents the model from re-
  staging the scene.
- End states matter more than start states. A clean final frame is your next segment's first frame.
- Vary shot size between segments (wide, medium, close, medium) so the edit feels intentional, but change one
  variable at a time.
- Keep dialogue to one short line per segment, and never put a line across a join. Mouths do not survive
  stitching mid-sentence.

## Step 4: First / Last Frame Chaining

Frame chaining is the strongest continuity tool available. The last frame of segment N becomes the first frame
(image-to-video input) of segment N+1.

### Workflow

1. Generate segment 1 from text or from a reference image.
2. Extract its final clean frame (see QA loop below for how).
3. Generate segment 2 as image-to-video from that frame, with the segment 2 prompt describing motion forward
   from that exact pose.
4. Repeat. Each segment inherits pose, wardrobe, light, and framing.

### Prompt adjustments when chaining

- Describe only what changes. The image already says who and where; the prompt's job is motion, camera, and
  audio.
- Still include the character and style anchors. They restrain drift even when an image is provided.
- Name the starting pose: "Starting from this exact pose, she lowers the cup and turns toward the window."
- If the next segment needs a different shot size, do not chain directly. Generate a new angle from the
  character anchor plus a reference image, and cut on action instead.

### When chaining hurts

- Fast motion at the join: a blurred last frame poisons the next segment. Plan slow endings, or chain from a
  frame two or three frames before the end.
- Accumulated softness: each generation slightly degrades detail. By segment six, faces can go waxy. Counter
  with a sharp reference image in later segments if the tool allows both inputs.
- Locked framing: chaining tends to preserve composition. If every segment looks identical, that is why.
  Alternate chained segments with fresh-angle segments cut on movement.

## Step 5: Stitch Workflow

1. Generate all segments before editing any of them. You need the full set to judge pacing.
2. Trim heads and tails. Most generations wobble in the first and last half second. Cutting 0.3-0.5s from each
   end usually improves every join.
3. Overlap chained joins by a few frames and crossfade 4-8 frames if a hard cut pops. If the chain worked, a
   hard cut is invisible.
4. Cut on action for fresh angles: mid-turn, mid-step, hand raising. Motion hides the change of viewpoint.
5. Lay one continuous audio bed under the whole piece: ambience or music recorded or generated once, not per
   segment. Per-segment audio resets are the most audible seams.
6. Add dialogue and effects after picture lock, timed to mouths and visible events.
7. Color-match segments last. Small exposure differences between generations read as sloppiness even when
   viewers cannot name why.
8. Export a review copy and watch it at full speed, full screen, before frame-level inspection. Pacing
   problems only show in motion.

## Step 6: Frame-Extraction QA Loop

Do not trust playback alone. Extract frames and compare them side by side; drift that is invisible in motion
is obvious in stills.

### Extract

Using ffmpeg, pull the first and last frame of every segment, plus one mid frame:

```bash
ffmpeg -i seg1.mp4 -vf "select='eq(n\,0)'" -vframes 1 seg1_first.png
ffmpeg -sseof -0.1 -i seg1.mp4 -vframes 1 seg1_last.png
ffmpeg -i seg1.mp4 -vf "fps=1" seg1_%02d.png
```

### Compare

Build a contact sheet of segment boundaries: last frame of N next to first frame of N+1, for every join.
Check:

- [ ] Same face: eyes, nose, freckles, age
- [ ] Same hair: length, parting, color, how it is worn
- [ ] Same wardrobe: color, fit, accessories present or absent
- [ ] Same prop: in the same hand, same fill level, same state
- [ ] Same light: direction, color temperature, shadow side
- [ ] Same background anchors in the same positions
- [ ] Pose continuity: gaze direction and hand position plausible
- [ ] No new people, objects, or text appeared at the join

### Decide

- Pass: keep the segment, move on.
- Minor drift (prop moved, background object changed): acceptable if the cut is on action; note it and
  continue.
- Identity drift (face, hair, wardrobe): regenerate that segment from the previous segment's last frame with
  anchors re-pasted. Do not try to fix identity in the edit.
- Repeated failure at the same join: the planned action is too complex. Simplify the beat, shorten the
  segment, or insert a cutaway (hands, object, landscape) to hide the transition.

### Regeneration discipline

- Change one variable per retry: seed, action wording, or camera.
- Keep a log: segment, seed or settings, verdict, reason. Without a log you will regenerate the same failure
  twice.
- Budget retries. Three attempts per segment is a sane cap; after that, rewrite the beat rather than rolling
  dice.

## Worked Example: 30-Second Product Story

Beat sheet:

```text
Seg 1: Bottle on counter before dawn, condensation forming.
Seg 2: Hand lifts bottle, carries it to a gym bag by the door.
Seg 3: Bottle in a bike cage at sunrise, rider's hand grabs it.
```

Anchors: matte black 750 ml steel bottle, white circular logo near base; clean digital cinema, neutral color,
16:9; negative anchor with no warped logo, no duplicate bottles.

Segment 2 prompt (chained from segment 1 last frame):

```text
Starting from this exact frame, a hand enters from the right, grips the matte black steel bottle, and lifts it
off the dark stone counter. Camera follows the bottle in a smooth tracking move toward a doorway where a gym
bag waits in soft morning light. The bottle is lowered into the bag's side pocket. Clean digital cinema,
neutral color, shallow depth of field. Audio: quiet room tone, soft footsteps, fabric rustle. Negative: no
warped logo, no extra bottles, no deformed hand, no text, no watermark.
```

Note the scene change is motivated by carrying the product, so the background may change while the product
anchor holds identity.

## Common Long-Form Failures

- Planning segments after generating: always beat sheet first.
- Retyping anchors with synonyms: paste verbatim.
- Dialogue across a join: one line per segment, fully inside it.
- Every segment same shot size: vary size, change one variable.
- Per-segment music: one audio bed for the whole piece.
- Chaining from a blurred frame: plan slow, stable endings.
- Fixing identity drift in the edit: regenerate instead.
- No log: keep segment, settings, verdict, reason.

## Quick Checklist

- [ ] Beat sheet written, one beat per segment
- [ ] Character, scene, style, negative anchors frozen as text
- [ ] Each segment starts in the previous end state
- [ ] Each segment ends on a stable, chainable frame
- [ ] Dialogue contained within single segments
- [ ] Heads and tails trimmed before judging joins
- [ ] One continuous audio bed under the full piece
- [ ] Contact sheet of all joins inspected frame by frame
- [ ] Retry log kept, three attempts max per segment
