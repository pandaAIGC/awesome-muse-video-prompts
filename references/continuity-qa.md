# Continuity and QA for AI Video

Continuity is the difference between a clip and a piece of footage.
Viewers forgive a soft image; they do not forgive a face that
changes, a cup that teleports between hands, or sunlight that flips
sides between cuts. This guide covers identity locks, consistency
tests, a failure taxonomy, a QA checklist, and a fix table.

## Part 1: Character Consistency Locks

A character lock is a frozen text block, plus optionally a reference
image, that defines identity across every generation.

### The text lock

Include, in this order:

1. Count and age band: "One woman in her late twenties"
2. Hair: color, length, texture, how worn
3. Face anchors: one or two stable features
4. Build and posture notes if relevant
5. Wardrobe: garment, color, material, fit, footwear
6. Accessories and signature prop
7. Explicit absences: "no bag, no hat, no glasses"

Example:

```text
One woman in her late twenties, long dark-brown wavy hair worn
loose over one shoulder, light freckles across the nose, cream
ribbed-knit midi dress, thin gold hoop earrings, white leather
sneakers, holding a paper coffee cup in her right hand. No bag,
no hat.
```

### Lock rules

- Paste verbatim. Never paraphrase between segments. Synonyms are
  new instructions, and the model obeys them by changing the person.
- One lock per character. Two characters need two locks, each with
  a distinguishing silhouette or color so the model can keep them
  apart: "taller man in a red jacket" versus "shorter man in navy."
- Wardrobe changes are planned events, not accidents. If the outfit
  changes, write lock version 2, note the segment where it applies,
  and keep hair and face anchors identical across versions.
- Props have state. A cup is full, half, or empty; a candle is lit
  or unlit; a phone screen is on or off. Track prop state in the
  beat sheet, segment by segment.
- Absences prevent inventions. If she has no bag in segment 1 and
  the prompt never says so, a bag will eventually appear.

### The reference image lock

When the tool accepts image input:

- Use a clean, front-facing, evenly lit reference for identity.
- Use last-frame chaining for pose and scene continuity. These are
  different jobs; do not expect one image to do both perfectly.
- If both inputs are accepted, identity reference plus chained
  frame is the strongest combination for long pieces.
- Regenerate the reference if it contains hands, props, or dramatic
  light. The model will faithfully reproduce those accidents.

### Seed and settings discipline

- Record seed, model version, duration, ratio, and motion settings
  for every accepted segment.
- Same seed plus same prompt does not guarantee the same result
  across model versions. Treat the log as evidence, not a promise.
- Change one variable per retry so the log teaches you something.

## Part 2: Spatiotemporal Consistency Tests

Run these tests on extracted frames, not on playback. Motion hides
drift; stills expose it.

Extract first, middle, and last frames per segment:

```bash
ffmpeg -i seg1.mp4 -vf "fps=1" seg1_%02d.png
ffmpeg -sseof -0.1 -i seg1.mp4 -vframes 1 seg1_last.png
```

### Test 1: Identity strip

Place one clear face frame from every segment in a row. Check eyes,
nose shape, freckles or marks, age, hairline, and hair parting.
Pass condition: a stranger would say it is the same person in all
frames without hesitation.

### Test 2: Wardrobe and prop audit

List wardrobe items and props per segment in a table. Every cell
should match the lock, or match a planned change. Pay attention to
accessories: earrings, rings, watches, and glasses flicker first.

### Test 3: Spatial layout test

Sketch or note the scene layout: door on the left, window behind,
crates on the right. Compare against each segment's frames.
Background anchors that migrate, duplicate, or vanish break the
sense of place even when viewers cannot articulate why.

### Test 4: Light direction test

Note the key light direction and color temperature per segment:
"warm window light from camera right." Shadows must fall on the
same side, and skin tone must not shift warm to cool between cuts
unless the story motivates it, such as walking indoors.

### Test 5: Screen direction test

If she walks left to right in segment 1, she should enter segment 2
still moving left to right, unless a turn is shown. Crossing the
axis without a shown turn makes viewers feel she reversed direction.
Check gaze direction the same way: looking camera-left, then cut to
looking camera-left at the thing she was looking at.

### Test 6: Temporal state test

Track anything that changes over time: cup fill level, candle
length, wet versus dry pavement, daylight fading, a door open or
closed. State must move forward only, never reset at a join.

### Test 7: Join test

View the last frame of segment N beside the first frame of segment
N+1. Then play the stitched join at full speed three times: once
watching the face, once watching the hands, once watching the
background. Each pass catches a different class of seam.

### Test 8: Audio continuity test

Listen with eyes closed. Ambience level, room tone, music tempo,
and voice character should not reset at joins. A picture-perfect
stitch with an audio pop still reads as broken.

## Part 3: Failure Taxonomy

Naming failures precisely makes fixes faster and logs useful.

### Identity failures

- Face drift: features soften or shift toward a generic face.
- Age drift: subject gains or loses ten years between segments.
- Hair drift: length, parting, or color changes mid-piece.
- Wardrobe morph: garment changes color, cut, or fabric in motion.
- Accessory flicker: earrings, glasses, or rings appear and vanish.
- Duplicate person: a second copy of the subject enters the frame.
- Person swap: two characters exchange faces or outfits.

### Body and motion failures

- Extra or missing fingers, fused hands, hands through objects.
- Limb duplication during fast movement or dance.
- Foot sliding: feet glide instead of planting on the ground.
- Weightlessness: jumps and turns with no gravity or momentum.
- Rubber joints: elbows and knees bending past plausible angles.
- Frozen background extras: crowd members stop moving entirely.

### Spatial failures

- Background morph: buildings, shelves, or signs reshape in place.
- Object teleport: a prop jumps position or changes hands.
- Scale drift: doors, furniture, or the subject change size.
- Text gibberish: signs and labels with unreadable pseudo-letters.
- Reflection errors: mirrors show the wrong person or no person.
- Shadow flip: light direction reverses without motivation.

### Temporal failures

- State reset: cup refills, candle regrows, rain stops and starts.
- Loop stutter: a gesture repeats identically, visibly cycling.
- Speed ramp accident: motion suddenly slows or accelerates.
- Join pop: pose, framing, or exposure jumps at a stitch point.
- Audio reset: ambience or music restarts at each segment.

### Camera failures

- Unrequested zoom or pan drifting through the shot.
- Warping wide angle: faces stretch at frame edges.
- Focus hunting: sharpness pulses with no subject movement.
- Rolling wobble: straight lines bend during camera moves.

## Part 4: QA Checklist

Run per segment, then once on the stitched piece.

### Per segment

- [ ] Face matches the identity strip
- [ ] Hair length, parting, and color match the lock
- [ ] Wardrobe and accessories match, absences still absent
- [ ] Hands have five fingers and plausible joints in clear frames
- [ ] Prop in the correct hand with the correct state
- [ ] Background anchors present, unmoved, unmorphed
- [ ] No readable gibberish text, no watermark, no logo errors
- [ ] Light direction and color match neighboring segments
- [ ] Action completes: start, change, and end state all present
- [ ] Final frame stable and chainable: slow motion, face visible
- [ ] Dialogue complete inside the segment, lip-sync plausible
- [ ] No duplicate people, no frozen extras

### Stitched piece

- [ ] Every join passed the three-pass test: face, hands, background
- [ ] Screen direction consistent, turns shown not implied
- [ ] Temporal states move forward only, nothing resets
- [ ] One continuous audio bed, no pops or restarts at joins
- [ ] Exposure and color matched across segments
- [ ] Pacing holds at full speed, full screen, watched start to end
- [ ] First frame hooks, last frame lands and holds
- [ ] Export settings match the platform: ratio, resolution, captions

## Part 5: Fix Table

| Failure | First fix | If it persists |
|---------|-----------|----------------|
| Face drift | Re-paste lock verbatim, add reference image | Shorten segments, chain frames, reduce face size in frame |
| Age drift | State age band in every segment prompt | Add face anchors: lines, freckles, grey at temples |
| Hair drift | Specify parting and how hair is worn | Tie hair up; loose hair drifts most |
| Wardrobe morph | Name material and fit, ban color change | Simpler garment, solid color, no patterns or logos |
| Accessory flicker | List accessories in lock, or remove them | Remove small jewelry; keep one bold accessory |
| Duplicate person | State exact count, ban extra people | Empty the background, tighten framing |
| Extra fingers | Give hands a prop or pockets | Frame hands out, shorten hand close-ups |
| Foot sliding | Slow the walk, name ground contact | Crop above knees, or cut on steps |
| Background morph | Reduce named background objects to three | Shallower depth of field, darker background |
| Object teleport | Track prop state in beat sheet | Chain frames, keep prop in one hand throughout |
| Text gibberish | Ban text and signs in negative list | Turn signs away, blur background, add real text in edit |
| Shadow flip | Name light direction in scene anchor | Locked camera, single light source scenes |
| State reset | Write prop state into each segment prompt | Hide the state: opaque cup, closed book |
| Join pop | Trim heads/tails, cut on action | Crossfade 4-8 frames, or insert a cutaway |
| Audio reset | One audio bed under the whole piece | Generate ambience separately, lay under all segments |
| Unrequested zoom | State locked camera, no zoom | Shorter segment, simpler action competing less |
| Focus hunting | State deep focus or fixed focus point | Brighter scene, less background detail |
| Loop stutter | Vary the action beats, add a turn or glance | Shorten segment so the loop never completes |
| Lip-sync drift | One short line per segment | Voiceover instead of on-camera dialogue |

## Regeneration Protocol

1. Log the failure using taxonomy names, not "looks weird."
2. Apply the first fix from the table. Change one variable only.
3. Regenerate. Compare against the same extracted frames.
4. Cap attempts at three per segment. After that, rewrite the beat:
   simpler action, different shot size, or a cutaway to hide the join.
5. Never fix identity in the edit. Color and timing can be fixed in
   post; a different person cannot.

## Severity Guide

- Ship-blockers: identity change, duplicate person, deformed hands
  in close-up, gibberish text on a hero product, audio resets.
- Fix if time allows: accessory flicker in wide shots, minor
  background morph in soft focus, small exposure differences.
- Acceptable: slight grain variation, background extras changing in
  a crowd, prop state differences hidden by a cut on action.

Judge severity by screen size and attention. A flaw invisible on a
phone feed may be glaring on a television, and a flaw in the first
three seconds costs more than one in the last three.

## Keeping a Project QA File

One small file per project prevents repeating old mistakes:

```text
Project: Tokyo street, 30s, vertical
Character lock: [frozen text]
Scene anchor: [frozen text]
Style anchor: [frozen text]
Negative anchor: [frozen text]
Beat sheet: [one line per segment]
Segment log: seg, settings, verdict, failure names, fix applied
Join notes: which joins are cuts on action, which are chained
```

Update it as you accept segments, not at the end from memory. The
file is what lets a project survive a break, a model update, or a
handoff to another person.
