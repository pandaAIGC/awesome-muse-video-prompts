# The Six-Part Prompt Framework for AI Video
A reliable AI video prompt is not a wish. It is a shot specification. Most failed generations fail for a
boring reason: the prompt left a decision open, and the model filled it with the most average, most unstable,
or most literal option available.

This framework divides every prompt into six slots. Fill all six, in order, and you remove most ambiguity
before you spend a credit. Skip a slot only on purpose, and know what you are delegating.

## The Six Slots at a Glance

| # | Slot | Question it answers | Typical length |
|---|------|---------------------|----------------|
| 1 | Subject | Who or what is on screen, exactly? | 20-50 words |
| 2 | Scene | Where and when, with what light? | 15-40 words |
| 3 | Action | What changes over time, in what order? | 20-60 words |
| 4 | Camera | Where is the lens, how does it move? | 10-30 words |
| 5 | Style | What does the footage look like it was shot on? | 10-25 words |
| 6 | Audio + Params / Negative | What is heard, what settings, what is banned? | 10-40 words |

Write them in this order. Models weight early tokens heavily, so identity and action should never be buried
after style adjectives.

## Slot 1: Subject
### What to specify
- Count: one person, two people, a crowd of about twenty.
- Age band, not an exact age: "woman in her late twenties."
- Hair: color, length, texture, how it is worn.
- Face anchors: one or two stable features, not a beauty list.
- Wardrobe: garment, color, material, fit, footwear.
- Distinguishing prop or accessory that survives motion.
- For objects: material, finish, color, size relative to a hand.

### Guidance
Use concrete nouns and materials. "Elegant outfit" is not a subject. "A cream ribbed-knit midi dress and white
leather sneakers" is.

Lock identity with a repeatable phrase you will paste verbatim into every segment of a longer piece. Changing
"dark brown hair" to "brunette hair" between clips is enough to drift a face.

Avoid stacking synonyms for attractiveness. "Beautiful, stunning, gorgeous, perfect" adds no visual
information and often pushes the model toward a generic, plastic face.

Weak:
```text
A beautiful girl in a nice dress smiling.
```
Strong:
```text
One woman in her late twenties, long dark-brown wavy hair worn loose over one shoulder, light freckles across
the nose, wearing a cream ribbed-knit midi dress, thin gold hoop earrings, and white leather sneakers. No bag,
no hat.
```
The strong version can be checked frame by frame. The weak one cannot.

## Slot 2: Scene
### What to specify
- Location type and era: "rainy Tokyo side street at night, present day."
- Time of day and season.
- Light source and direction: window light from camera left, neon from behind, overcast midday.
- Background elements, limited to three or four.
- Ground and weather state: wet pavement, fresh snow, dusty floor.
- Depth: what is foreground, midground, background.

### Guidance
Name the light, not just the mood. "Moody lighting" tells the model nothing it can render. "Single warm
practical lamp on the right, deep shadows on the left side of her face" does.

Limit background clutter. Every extra named object is another object that can morph, duplicate, or steal
focus. Three background anchors are usually enough to sell a place.

Weak:
```text
In a pretty city at night with nice lights.
```
Strong:
```text
A narrow rainy side street in Tokyo at night. Wet asphalt reflecting pink and cyan neon signs, a closed ramen
shop with a noren curtain on the left, stacked crates on the right, light steam rising from a street drain in
the midground.
```
## Slot 3: Action
### What to specify
- One primary action per short clip. Two at most.
- A start state, a change, and an end state.
- Timing beats for clips over five seconds: "0-3s ..., 3-7s ..."
- Hand and gaze direction. Hands and eyes are where models fail.
- Speed: slow, unhurried, brisk, sudden. Adverbs set tempo.
- What stays still while the action happens.

### Guidance
Write actions as visible verbs. "She feels nostalgic" cannot be filmed. "She stops, looks up at the sign, and
her smile fades" can.

Sequence beats instead of listing simultaneous actions. A character who walks, talks, waves, drinks, and turns
in six seconds will do all of them badly.

Give hands a job or take them out of frame. Idle hands invent fingers. Holding a cup, a railing, a phone, or
pockets is safer.

Weak:
```text
She walks around happily and looks at things.
```
Strong:
```text
0-3s: She walks toward camera at an unhurried pace, holding a paper coffee cup in her right hand. 3-6s: She
slows, glances left at the ramen shop window, and smiles briefly. 6-10s: She looks back at the lens, raises
the cup in a small toast, and keeps walking past camera.
```
## Slot 4: Camera
### What to specify
- Shot size: extreme close-up, close-up, medium, full body, wide.
- Angle: eye level, low angle, high angle, overhead, POV.
- Lens feel: 24mm wide, 35mm, 50mm, 85mm portrait compression.
- Movement: static, slow push-in, dolly, pan, tilt, tracking, orbit, handheld, gimbal-smooth, drone rise.
- Framing rule: subject centered, rule of thirds, headroom, lead room.
- Focus behavior: shallow depth of field, rack focus, everything sharp.

### Guidance
One camera move per clip. "Dolly in while orbiting and tilting up" is three moves and usually becomes a
wobble.

State what the camera does not do when stability matters: "locked-off tripod, no pan, no zoom." Negations in
the camera slot are often more effective than in the negative prompt.

Match lens language to the format. Phone footage wants "24mm equivalent, deep focus, slight handheld sway." A
portrait film wants "85mm, shallow depth of field, creamy background blur."

Weak:
```text
Cinematic camera movement, dynamic angle.
```
Strong:
```text
Medium shot at eye level, 35mm lens feel, slow gimbal tracking backward in front of her, keeping her centered
with modest headroom. Shallow depth of field; neon signs soften into bokeh behind her. No zoom, no whip pan.
```
## Slot 5: Style
### What to specify
- Capture medium: shot on 35mm film, phone video, broadcast news, 16mm documentary, clean digital cinema.
- Color treatment: warm highlights, teal shadows, faded Kodachrome, neutral true-to-life color, high-contrast
  monochrome.
- Texture: fine film grain, clean and sharp, slight VHS softness.
- Era or genre reference, used sparingly: 1970s road movie, modern skincare commercial, nature documentary.
- Aspect ratio and orientation if the tool does not set it separately.

### Guidance
Pick one style anchor and commit. "Cinematic, anime, photorealistic, vintage, futuristic" is not a style; it
is an argument.

Style words should agree with the camera slot. Handheld phone camera plus "anamorphic cinema lenses" will
fight, and the result usually looks like neither.

Weak:
```text
Ultra realistic, cinematic, 8K, masterpiece, trending.
```
Strong:
```text
Shot on 35mm film, fine grain, warm skin tones against cool neon, gentle halation on bright signs, natural
contrast, no beauty filter. Vertical 9:16.
```
Quality tags such as "8K" and "masterpiece" rarely add detail in video models. Spend those tokens on light and
material instead.

## Slot 6: Audio, Parameters, and Negative
### What to specify
- Dialogue: exact line in quotes, speaker, language, delivery.
- Ambience: rain, traffic, room tone, crowd murmur, wind.
- Sound effects tied to visible events: cup lid clicks, footsteps.
- Music: genre, tempo, instrumentation, or explicitly no music.
- Parameters the tool exposes: duration, aspect ratio, seed, motion intensity, reference image role.
- Negative list: the specific failures you are banning.

### Guidance
If the model generates audio, silence is also a decision. Write "no dialogue, no music, only rain and distant
traffic" rather than leaving audio blank.

Keep dialogue short. One sentence per ten seconds is comfortable. Long lines cause lip-sync drift and rushed,
robotic delivery.

Build the negative list from your last failure, not from a generic wall of words. A focused list of eight to
twelve items beats forty.

Useful default negative set:
```text
No extra fingers, no deformed hands, no face morphing, no identity change, no duplicate people, no text, no
watermark, no logo, no sudden camera jump, no flickering lights, no warped background.
```
Add scene-specific bans: "no umbrellas" in a rain scene where hands must stay free, "no other cars" on an
empty road, "no subtitles" when dialogue is present.

## Putting It Together: The Assembly Order
1. Subject sentence, pasted verbatim from your character lock.
2. Scene sentence with place, time, and light.
3. Action beats with timings.
4. Camera sentence: size, angle, lens, one move.
5. Style sentence: medium, color, texture, ratio.
6. Audio sentence, then parameters, then the negative list.

Read the assembled prompt once as a camera operator. If you could not shoot it with a real camera and one
actor, the model cannot either. Simplify until you could.

## Worked Example 1: Street POV
```text
Subject: One woman in her late twenties, long dark-brown wavy hair worn loose, light freckles, cream ribbed-
knit midi dress, thin gold hoop earrings, white leather sneakers, holding a paper coffee cup in her right
hand.
Scene: Narrow rainy side street in Tokyo at night, wet asphalt reflecting pink and cyan neon, closed ramen
shop with noren curtain on the left, stacked crates on the right, steam from a street drain.
Action: 0-3s she walks toward camera, unhurried. 3-6s she glances left at the shop window and smiles. 6-10s
she looks into the lens, raises the cup in a small toast, and walks past camera.
Camera: Medium shot, eye level, 35mm feel, slow gimbal tracking backward, subject centered, shallow depth of
field, neon bokeh. No zoom.
Style: 35mm film, fine grain, warm skin against cool neon, gentle halation, natural contrast, no beauty
filter. Vertical 9:16.
Audio: Rain on pavement, distant traffic, soft footsteps. No dialogue, no music.
Negative: No extra fingers, no deformed hands, no face morphing, no duplicate people, no umbrellas, no text,
no watermark.
```
Why it works: one person, one prop, one camera move, three beats, and a background limited to three anchors.

## Worked Example 2: Product Film
```text
Subject: A matte black insulated steel water bottle, 750 ml, brushed texture, minimal white circular logo near
the base, condensation droplets on the lower half. No hands in the first half.
Scene: Dark stone countertop in a quiet kitchen before dawn, single window with cool blue early light from
camera left, blurred kettle and wooden board far in the background.
Action: 0-4s the bottle stands still as condensation beads grow and one droplet slides down. 4-7s a hand
enters from the right, grips the bottle, and lifts it slowly. 7-10s the bottle tilts toward camera and the
logo catches the window light.
Camera: Close-up, slightly low angle, 50mm feel, very slow push-in for the first four seconds, then locked
off. Shallow depth of field.
Style: Clean digital cinema, neutral color, crisp highlights on wet metal, deep clean shadows. Horizontal
16:9.
Audio: Quiet room tone, one soft droplet tick at 3s, faint metal contact sound when lifted. No music, no
voiceover.
Negative: No warped logo, no changing text, no extra bottles, no deformed hand, no reflections of a camera or
crew, no watermark.
```
Why it works: the product is described like a character, the hand appears late and does one thing, and logo
stability is explicitly protected in the negative list.

## Worked Example 3: Portrait
```text
Subject: One man in his mid-sixties, short silver hair, trimmed silver beard, deep smile lines, weathered
hands, wearing a faded indigo work shirt with sleeves rolled to the forearm.
Scene: Sunlit workshop interior, late afternoon. Warm window light from camera right, dust motes in the light
shaft, out-of-focus shelves and hand tools behind him, wooden workbench in the lower foreground.
Action: 0-4s he looks down, turning a small wooden block slowly in both hands. 4-8s he raises his eyes to the
lens and gives a small, knowing nod. 8-10s he looks back down and resumes turning the block.
Camera: Medium close-up, eye level, 85mm feel, locked-off tripod, shallow depth of field, eyes on the upper
third of frame.
Style: 16mm documentary film, fine grain, warm highlights, soft contrast, honest skin texture, no retouching.
Horizontal 16:9.
Audio: Quiet workshop room tone, faint wood-on-skin friction, a distant bird outside. No dialogue, no music.
Negative: No face morphing, no age change, no extra fingers, no smoothing of skin, no text, no watermark, no
camera movement.
```
Why it works: age, texture, and stillness are the point, so the prompt bans smoothing and camera movement
instead of asking for more action.

## Common Failure Patterns
- Two primary actions competing: cut one, or split into two clips.
- Style and camera contradicting each other: align the medium.
- Dialogue longer than the clip can hold: shorten the line.
- Background with ten named objects: keep three, imply the rest.
- Identity described differently in each segment: paste the lock.
- Negative list copied from the internet: rebuild it from failures.
- Every slot filled, but no end state: add where the action lands.

## Quick Checklist Before You Generate
- [ ] Subject countable, clothed, and repeatable word for word
- [ ] Scene has place, time, and a named light source
- [ ] One primary action with a start, change, and end
- [ ] Hands and gaze given a job or removed from frame
- [ ] One camera move, with shot size and lens feel
- [ ] One style anchor that agrees with the camera
- [ ] Audio decided, including deliberate silence
- [ ] Negative list short, specific, and failure-driven
- [ ] A real crew could shoot this as written

If every box is checked and the result still fails, change one slot at a time. Changing everything teaches you
nothing about which slot was broken.
