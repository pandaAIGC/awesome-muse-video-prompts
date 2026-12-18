# Virtual Film Crew Workflow

A virtual film crew is a way of splitting one AI-video project into
specialist jobs, each with its own brief, deliverable, and review gate.
Instead of asking one prompt to invent the story, light the scene, move
the camera, and mix the sound at once, you run the project like a small
production company. One person (or one agent session) can play every
role, but the roles should still work in sequence and hand off written
artifacts, not vibes.

## Why Bother With Roles

- Separation of concerns: a story problem is fixed in the script, not
  by re-rolling a render twenty times.
- Reviewable artifacts: every phase produces a document someone can
  approve, reject, or revise before credits are spent.
- Consistency: a single art-direction sheet keeps palette, wardrobe,
  and props stable across dozens of generations.
- Reuse: technique cases and style sheets carry over to the next film.

## The Crew

### Director
Owns the intent. Writes the one-sentence promise of the piece, the
audience, the runtime, and the emotional arc. Approves or kills work at
each gate. The director never writes final prompts directly; they judge
whether a shot serves the promise.
Deliverable: `brief.md` (promise, audience, runtime, references, no-go list).

### Writer
Turns the brief into beats, then a script with timed scenes. Dialogue
is written for the ear and for lip-sync limits: short lines, one idea
per line, pauses marked. See `dialogue-audio.md`.
Deliverable: `script.md` with scene numbers and target durations.

### Storyboard Artist / Shot Designer
Breaks each scene into shots. For every shot: framing, subject action,
camera move, duration, and what must be readable at a glance. Flags
shots that current models cannot do (complex hand interaction, crowds
with dialogue, readable text) and redesigns them early.
Deliverable: `shot-list.md`, optionally with still keyframes.

### Director of Photography (DP)
Owns camera language: lens feel, framing, movement, lighting direction,
and exposure mood. Writes the camera and lighting clauses that get
pasted into every prompt. See `camera-moves.md`.
Deliverable: `camera-and-light.md` (lens, moves, lighting recipes).

### Art Director
Owns the look: palette, set dressing, wardrobe, props, typography, and
character sheets. Produces reference images and a short style block
that is reused verbatim in prompts so the world does not drift.
Deliverable: `art-direction.md` plus reference stills.

### Prompt Engineer
Translates shot list + DP notes + art direction into model-ready
prompts, one per shot, using the grammar in this repo. Adapts wording
per model (see `multi-model-adaptation.md`) and keeps a prompt log with
seeds and settings.
Deliverable: `prompts.md` and a generation log.

### VFX / Continuity Supervisor
Checks generated clips against the shot list: identity, wardrobe,
props, screen direction, light direction, and physics. Logs defects
with timestamps and decides fix-by-regeneration vs fix-in-edit.
See `troubleshooting.md`.
Deliverable: `continuity-report.md`.

### Sound Designer / Mixer
Owns dialogue recording or synthesis, ambience, effects, and music.
Works from the script, not from finished picture, so lines can be timed
before generation. See `dialogue-audio.md`.
Deliverable: `sound-plan.md`, stems, and final mix.

### Editor
Assembles approved clips, trims handles, adds transitions, titles, and
captions, and exports delivery versions. The editor reports shots that
cannot be cut together back to the director instead of hiding them.
Deliverable: edit project plus exports.

## Phase Pipeline

| Phase | Owner | Input | Output | Gate |
|---|---|---|---|---|
| 0. Idea | Director | Spark, reference, constraint | One-sentence promise | Is it filmable in the runtime? |
| 1. Script | Writer | Brief | Timed script with beats | Read aloud; does it land? |
| 2. Storyboard | Shot designer | Script | Shot list / keyframes | Every beat has a shot; no impossible shots |
| 3. Art direction | Art director + DP | Shot list | Style block, refs, camera rules | One look, stated in reusable words |
| 4. Prompts | Prompt engineer | All of the above | One prompt per shot | Each prompt stands alone |
| 5. Generation | Prompt engineer | Prompts | Candidate clips + log | Keep rate acceptable? |
| 6. Review | Director + continuity | Candidates | Approved selects, defect log | Identity and story read clearly |
| 7. Sound | Sound designer | Script + selects | VO, ambience, music, mix | Dialogue intelligible at low volume |
| 8. Assembly | Editor | Selects + mix | Rough cut, then final | Watch muted, then listen blind |
| 9. Delivery | Editor + director | Final cut | Exports, captions, poster frame | Specs checked per platform |

Rules that make the pipeline work:

1. No phase skips its gate. A beautiful clip that breaks the story is
   still a failed shot.
2. Changes flow backward on paper first. If generation reveals a story
   problem, fix the script and shot list before re-prompting.
3. Freeze the style block after phase 3. Wording drift is look drift.
4. Log everything: prompt, model, seed, settings, verdict. The log is
   how the next film gets cheaper.
5. Budget generations per shot in advance (for example, six attempts),
   then redesign the shot instead of gambling.

## The 38-Case Technique Library

Each case below is a famous ad or film moment reduced to one borrowable
technique. You are borrowing the mechanism, never the footage, script,
music, or brand assets.

### Advertising classics
1. Apple "1984" - one hero breaking a grey, synchronized crowd; borrow
   the single-act-of-defiance structure and desaturated-versus-color split.
2. Honda "Cog" - a chain reaction of real parts; borrow cause-and-effect
   escalation where each shot triggers the next.
3. Sony Bravia "Balls" - thousands of colored objects in a real street;
   borrow spectacle through quantity and slow motion, not effects gloss.
4. IKEA "Lamp" - anthropomorphize an object, then undercut the emotion;
   borrow the tonal swerve in the final line.
5. John Lewis "The Bear and the Hare" / Penguin - wordless animal
   friendship; borrow emotion carried by gesture and music alone.
6. Chanel No.5 films - perfume as a short romance; borrow elliptical
   storytelling where mood replaces plot explanation.
7. Guinness "Surfer" - waiting as drama; borrow patience, then a single
   explosive release shot.
8. Nike "Write the Future" - one decision branching into futures; borrow
   the what-if montage around a single moment.
9. Old Spice "The Man Your Man Could Smell Like" - impossible set
   transitions in one take; borrow seamless environment swaps on camera moves.
10. Cadbury "Gorilla" - one performer, one song, total commitment;
    borrow the confidence of a single unbroken idea.
11. Volkswagen "The Force" - a child, a costume, a small payoff; borrow
    scale contrast and a reveal the audience completes.
12. Dove "Real Beauty Sketches" - two descriptions, two portraits; borrow
    the split-test structure that proves the message visually.
13. Always "Like a Girl" - redefining a phrase on camera; borrow the
    before/after performance of the same action.
14. Thai life-insurance ads - a long emotional build, product in the
    last seconds; borrow delayed branding after earned emotion.
15. Levi's "Odyssey" / flat-eric era spots - surreal body movement;
    borrow choreography that ignores normal physics on purpose.
16. Absolut / Smirnoff print-to-film - a shape hidden in the world;
    borrow the find-the-silhouette visual game.
17. Evian "Roller Babies" - one impossible skill, played straight;
    borrow deadpan execution of an absurd premise.
18. Metro Trains "Dumb Ways to Die" - cute song, dark subject; borrow
    contrast between form and content for memorability.

### Film and animation
19. Blade Runner 2049 - vast negative space and one accent color per
    scene; borrow color discipline and tiny human scale.
20. Wong Kar-wai (In the Mood for Love) - frames within frames, clocks,
    withheld contact; borrow longing through obstruction and repetition.
21. The Wandering Earth - industrial scale and machinery as landscape;
    borrow believable engineering detail to sell impossible size.
22. Pixar "Luxo Jr." - a desk lamp with feelings in two minutes; borrow
    character through posture and timing, no face needed.
23. Pixar features generally - the "what if" premise plus a flaw that
    drives the plot; borrow premise-plus-wound story construction.
24. OK Go music videos - one elaborate practical mechanism per video;
    borrow the single-take Rube Goldberg escalation.
25. Mad Max: Fury Road - center-framed action so the eye never hunts;
    borrow composition that survives fast cutting.
26. Children of Men - long takes that refuse to cut away; borrow tension
    from duration and background detail.
27. Amelie - saturated palette and playful camera address; borrow a
    narrator-like visual whimsy tied to one character's viewpoint.
28. Spirited Away - transformation through work and ritual; borrow
    showing rules of a world by doing a job inside it.
29. Spider-Verse - mixed frame rates and print textures; borrow style
    shifts that mark different characters or worlds.
30. La La Land opening - one-take musical geography; borrow a camera
    path that introduces a whole location as choreography.
31. Gravity - sound design in a vacuum, breath as score; borrow audio
    restriction to create immersion.
32. Her - warm minimal sets, technology kept off-screen; borrow
    restraint: show the feeling, hide the gadget.
33. Parasite - one house, vertical class geography; borrow a set whose
    layout is the argument.
34. The Grand Budapest Hotel - symmetrical frames and chapter cards;
    borrow strict geometry as comedy and order.
35. 1917 - hidden cuts inside continuous movement; borrow stitching
    generations with whip pans and foreground wipes.
36. Everything Everywhere All at Once - match cuts across universes;
    borrow identical action, different world, as a transition engine.
37. Wallace and Gromit - handmade imperfection as charm; borrow visible
    craft texture instead of chasing photorealism.
38. Studio Ghibli food scenes - lingering on small rituals; borrow
    sensory close-ups that make a world feel lived in.

## How to Invoke a Case

Name the case, the mechanism, and the mapping to your material. A case
invocation belongs in the brief and in the prompt engineer's notes, not
as a name-drop inside the generation prompt itself (models do not know
what you mean, and named works can trigger refusals or imitation).

Template:

```text
Case: Honda "Cog" (chain-reaction escalation)
Mechanism: each object triggers the next; camera follows the energy.
Mapping: our kitchen gadgets pass a marble from toaster to kettle to
fridge door, ending on the product. One continuous-feeling sequence,
cut on impacts.
Not borrowing: their parts, music, logo reveal, or exact staging.
```

Workflow: pick at most two cases per film (one structural, one visual),
write the invocation at phase 0, check at the storyboard gate that the
mechanism is actually visible in the shot list, and check at review
that the finished piece reads as your story, not as a remake.

## Small-Team Shortcuts

- Solo creator: keep the roles, shrink the documents to one page total,
  but still write the promise, shot list, and style block before
  generating anything.
- Two people: split director/writer/editor from DP/art/prompt/sound so
  the person generating is not the only person judging.
- Agent-assisted: give each role its own instruction file and require
  the artifact before the next role starts. The gates are the point.
