# Shot-Type Template Library
Fourteen reusable templates for common AI video shot types. Each entry gives a use case, a fill-in template
with bracketed slots, and one ready-to-paste prompt. Replace the brackets, keep the structure.

General rules for every template: keep the subject phrase identical across segments of one piece; one camera
move per clip, one primary action per clip.
- End every prompt with a short, specific negative list.
- Set duration and aspect ratio in the tool if it offers controls; repeat them in text only when it does not.

## 1. Street Photography
**When to use:** candid city life, travel openers, fashion in a real environment, any shot that should feel
observed rather than staged.

**Template:**
```text
[Subject lock] crossing / waiting / walking through [city location] at [time of day], [weather and ground
state], [two or three background anchors], [small candid action with a prop], shot as street photography,
[lens feel], [camera position and move], [film or digital style], ambient city sound, no dialogue. Negative:
no posing at camera, no duplicate people, no text, no watermark, no deformed hands.
```
**Ready prompt:**
```text
A man in his thirties, short black hair, olive field jacket, dark jeans, holding a folded newspaper, crossing
a zebra crossing in Lisbon at golden hour, long shadows on warm stone pavement, a yellow tram blurred in the
background, cafe umbrellas on the right. He glances up at the tram, steps onto the curb, and keeps walking.
Street photography, 35mm lens feel, camera at waist height tracking sideways with him, Kodachrome-like warm
color, fine grain. Horizontal 16:9. Ambient traffic and tram bell, no dialogue. Negative: no posing, no extra
limbs, no readable text, no watermark.
```
## 2. POV
**When to use:** first-person experience, hands-only tasks, walking into a place, product use, horror or
wonder reveals.

**Template:**
```text
First-person POV, we see only [hands / arms / feet] of [implied person] as they [primary action] in [scene
with light], [object interaction in beats], camera moves like a head: [look direction changes], natural micro-
sway, [lens feel, deep focus], [style]. Audio: [close, intimate sounds]. Negative: no visible face, no third
person, no floating objects, no extra fingers.
```
**Ready prompt:**
```text
First-person POV, we see only the hands of a woman with red nail polish and a thin silver ring as she unlocks
a heavy wooden door, pushes it open, and steps into a sunlit courtyard with a stone fountain. Camera moves
like a head: down at the key, up as the door opens, slow look left across the courtyard. Natural micro-sway,
24mm feel, deep focus, bright true-to-life color. Vertical 9:16. Audio: key turning, door creak, fountain
water, birds. No dialogue. Negative: no visible face, no third person, no extra fingers, no floating objects,
no text.
```
## 3. Phone Documentary Vlog
**When to use:** authenticity, reviews, day-in-the-life, comedy, anything that must not look like an
advertisement.

**Template:**
```text
Shot on a phone front camera, [subject lock] talking to the lens while [walking / sitting / doing a simple
task] in [real location], slight handheld shake, [lighting imperfection], auto-exposure shifts as [light
change], she says: "[one short line]". Unfiltered color, deep focus, vertical 9:16. Audio: close voice,
[location ambience]. Negative: no beauty filter, no cinematic blur, no subtitles, no watermark.
```
**Ready prompt:**
```text
Shot on a phone front camera, a woman in her twenties with curly brown hair and a denim jacket walking through
a morning market, holding the phone at arm's length, slight handheld bounce with each step, harsh sunlight
alternating with stall shade, auto-exposure shifting as she passes under an awning. She laughs and says:
"Okay, this is the best breakfast in the whole city, watch." Unfiltered color, deep focus, vertical 9:16.
Audio: close voice, market chatter, sizzling food nearby. Negative: no beauty filter, no cinematic blur, no
subtitles, no watermark, no face morphing.
```
## 4. Selfie
**When to use:** social-native clips, before/after, reactions, character introductions where the frame itself
is the joke or hook.

**Template:**
```text
Selfie framing, phone held [high / at eye level / low] by [subject lock], face large in frame, [background
visible over one shoulder], she [one expressive action: reacts, shows object, turns to reveal], [light on
face], phone front-camera look, slight wide-angle distortion at frame edges, vertical 9:16. Audio: [voice line
or reaction sound]. Negative: no third-person camera, no extra arms, no face morphing, no text.
```
**Ready prompt:**
```text
Selfie framing, phone held high in her left hand, a young woman with a black bob haircut and a striped shirt,
face large in frame, the Eiffel Tower visible over her right shoulder at dusk, warm street light on her face.
She grins, points back at the tower with her free thumb, and mouths "finally" to the lens. Phone front-camera
look, mild wide-angle distortion, vertical 9:16. Audio: city ambience, her short laugh. No dialogue. Negative:
no third-person camera, no extra arms, no deformed hand, no text, no watermark.
```
## 5. Portrait / Fashion
**When to use:** beauty, editorial, lookbooks, character posters in motion, any shot where skin, fabric, and
light are the subject.

**Template:**
```text
[Subject lock in detailed wardrobe] in [minimal scene with one light source], [slow, deliberate movement:
turn, chin lift, fabric catching air], medium close-up, [85mm feel], locked or very slow push-in, shallow
depth of field, [editorial style and color], [hair and fabric motion note]. Audio: [silence, room tone, or
soft music]. Negative: no skin smoothing, no face morphing, no warped jewelry, no text.
```
**Ready prompt:**
```text
A woman in her thirties, sleek dark hair in a low ponytail, wearing a tailored ivory blazer over bare skin,
small pearl earrings, standing against a warm grey studio wall, single soft window light from camera left. She
turns her chin slowly toward the light, blinks once, and a faint breeze lifts two loose strands of hair.
Medium close-up, 85mm feel, extremely slow push-in, shallow depth of field, editorial fashion film, muted warm
color, honest skin texture. Vertical 9:16. Audio: quiet room tone only, no music, no dialogue. Negative: no
skin smoothing, no face morphing, no warped earrings, no text, no watermark.
```
## 6. Landscape / Documentary
**When to use:** establishing shots, travel films, nature, scale and weather, transitions between human
scenes.

**Template:**
```text
Wide landscape of [place] at [time], [weather and atmosphere], [foreground anchor], [midground movement:
water, animals, vehicles], [background landform], [camera: slow drone rise / locked wide / slow pan],
[documentary style], natural color. Audio: [wind, water, wildlife]. Negative: no people close to camera, no
text, no artificial structures unless named, no flicker.
```
**Ready prompt:**
```text
Wide landscape of a misty fjord at dawn, low cloud drifting between dark green slopes, still black water in
the foreground with one red wooden cabin on the left shore, a thin waterfall moving in the midground, snow-
dusted peaks behind. Slow drone rise revealing more of the fjord, 24mm feel, deep focus, nature documentary
style, cool natural color, soft contrast. Horizontal 16:9. Audio: faint wind, distant water, one bird call. No
music, no dialogue. Negative: no people, no boats, no text, no watermark, no flicker.
```
## 7. Dance
**When to use:** music clips, social trends, choreography tests. Dance exposes every weakness: feet, timing,
body continuity.

**Template:**
```text
[Subject lock in movement-friendly wardrobe] performing [dance style] in [clear space with plain background],
full body always in frame, [four-count movement description, simple and repeatable], camera [locked wide /
slow orbit], [frame rate feel], [style]. Audio: [beat description, tempo]. Negative: no extra limbs, no foot
sliding through floor, no body morphing, no crowd.
```
**Ready prompt:**
```text
A woman in her twenties, hair in a high ponytail, black crop top, loose cargo pants, white sneakers, dancing
hip-hop in an empty sunlit studio with a plain white wall and wooden floor. Full body always in frame. She
steps right, rolls her shoulders, drops low with one hand brushing the floor, and rises into a sharp arm wave,
landing on the beat. Camera locked wide at eye level, 35mm feel, clean digital color, slight motion blur on
fast moves. Vertical 9:16. Audio: punchy hip-hop beat at 100 BPM, sneaker squeaks. Negative: no extra limbs,
no deformed hands, no feet through floor, no body morphing, no other people, no text.
```
Tip: describe counts, not feelings. "Sharp, on the beat" plus four named moves beats a paragraph about energy.

## 8. Product
**When to use:** ads, store pages, launch teasers, unboxings. The product is the character; treat it with
subject-lock discipline.

**Template:**
```text
[Product lock: material, color, size, logo position] on [surface] in [scene with one light source], [beat 1:
still or environmental change], [beat 2: hand or mechanism interacts], [beat 3: hero angle], close-up, [slow
push-in or locked], shallow depth of field, [commercial style]. Audio: [material sounds]. Negative: no warped
logo, no changing text, no duplicate product, no crew reflections.
```
**Ready prompt:**
```text
A frosted glass perfume bottle with a brushed gold cap, pale amber liquid, minimal black serif label, standing
on wet black slate, single shaft of morning light from the right, fine mist drifting behind it. 0-4s the
bottle is still as mist curls around the base. 4-7s a hand with bare nails enters and lifts it slowly. 7-10s
the bottle tilts toward camera and light glows through the amber liquid. Close-up, 50mm feel, very slow push-
in, shallow depth of field, luxury commercial style, deep shadows, crisp highlights. Vertical 9:16. Audio:
soft room tone, faint glass-on-slate contact. No music, no voiceover. Negative: no warped label, no changing
text, no extra bottles, no deformed hand, no watermark.
```
## 9. ASMR
**When to use:** sensory close-ups, food, craft, skincare, sleep content. Sound design carries these clips;
picture stays simple.

**Template:**
```text
Extreme close-up of [hands / object / surface] doing [slow, repetitive, tactile action] on [material], [warm
practical light], camera locked, shallow depth of field, slow deliberate pace, no face or face softly out of
focus. Audio is the focus: [specific close-mic sounds, no music, no dialogue]. Negative: no fast cuts, no
camera shake, no talking, no text.
```
**Ready prompt:**
```text
Extreme close-up of hands with short clean nails slicing a ripe peach on a wooden board, juice glistening on
the blade, warm kitchen window light from the left, blurred linen cloth in the background. Each slice is slow
and deliberate, the knife pausing between cuts. Camera locked, 85mm feel, shallow depth of field, soft natural
color. Vertical 9:16. Audio is the focus: close-mic knife through soft fruit, juice on wood, quiet room tone.
No music, no dialogue. Negative: no fast movement, no camera shake, no extra fingers, no text, no watermark.
```
## 10. Period / Historical
**When to use:** historical scenes, nostalgia, costume drama. Era accuracy lives in wardrobe, props, and the
absence of modern objects.

**Template:**
```text
[Subject lock in era-accurate wardrobe] in [period location, year or decade], [period light source: candles,
gaslight, early electric], [one historically plausible action], [background with period props only], camera
[locked or slow dolly], [film stock of the era or modern historical-drama style]. Audio: [period ambience].
Negative: no modern objects, no phones, no plastic, no modern hairstyles, no text.
```
**Ready prompt:**
```text
A woman in her forties, hair in a low bun, wearing a dark wool dress with a white lace collar, seated at a
wooden desk in a Victorian study in 1890, oil lamp glowing on her right, tall bookshelves and a globe behind
her. She dips a steel-nib pen in an inkwell and writes slowly in a leather ledger, pausing to think. Medium
shot, eye level, slow dolly in, 50mm feel, warm chiaroscuro lighting, fine film grain, muted color. Horizontal
16:9. Audio: pen scratching paper, clock ticking, rain on the window. No dialogue. Negative: no modern
objects, no electric light, no plastic, no modern hairstyle, no readable text, no watermark.
```
## 11. Fantasy / Animation
**When to use:** stylized worlds, creatures, magic, anything where physics and style rules must be stated
because reality will not help.

**Template:**
```text
[Character lock with species / costume / signature feature] in [fantasy location with one impossible element],
[action that shows the magic rule], [style: 2D animation / painterly 3D / stop-motion look, with line and
color notes], camera [move], [lighting that sells the world]. Audio: [score or ambience]. Negative: no
photorealism (if stylized), no style mixing, no extra limbs, no text.
```
**Ready prompt:**
```text
A small fox with cream fur and a tiny brass lantern hanging from its collar trotting through a bioluminescent
forest at night, giant glowing mushrooms in teal and violet, fireflies drifting upward. The fox stops, looks
up, and the lantern flares gently, lighting the path ahead. Painterly 2D animation, visible brush texture,
rich saturated color, soft rim light on the fur. Camera tracks sideways at fox height, 35mm feel. Horizontal
16:9. Audio: gentle orchestral strings, forest night sounds, tiny lantern chime. Negative: no photorealism, no
humans, no extra legs, no text, no watermark, no style shift.
```
## 12. Transitions / Outfit Change
**When to use:** before/after, day-to-night, location jumps, wardrobe reveals. The transition device must be
named and timed.

**Template:**
```text
[Subject lock, outfit A] in [scene A], [action that motivates the transition: spin, hand cover lens, jump,
door close] at [timestamp], match cut to [same subject lock, outfit B] in [scene B] continuing the same
motion, camera [locked in identical framing / same move continued], [style held constant across the cut].
Audio: [beat drop or whoosh on the cut]. Negative: no face change, no framing jump except the intended cut, no
morphing clothes mid-shot.
```
**Ready prompt:**
```text
A woman with long black hair in a grey hoodie and jeans stands in a plain bedroom, facing camera, full body.
She claps once above her head at 3 seconds; on the clap, match cut to the same woman, same framing and pose,
now in a red evening gown and heels in a marble hotel lobby. She lowers her arms, smiles, and turns slowly so
the gown moves. Camera locked in identical framing for both halves, 35mm feel, clean bright color. Vertical
9:16. Audio: room tone, sharp clap, then a confident pop beat. Negative: no face change, no body change, no
morphing fabric, no extra people, no text.
```
## 13. Boyfriend / Girlfriend POV
**When to use:** romantic or playful partner-perspective clips, date content, "he filmed me" social formats.
The camera is a person.

**Template:**
```text
Filmed by her boyfriend / his girlfriend, handheld phone, [subject lock] [playful action directed at the
camera person: reaching for the lens, stealing a bite, laughing at an off-camera remark] in [date location],
camera reacts: [small pull-back, tilt, shake with laughter], warm imperfect light, vertical 9:16. Audio: [her
line], [off-camera laugh, no clear second voice if unwanted]. Negative: no tripod smoothness, no third person
visible, no face morphing.
```
**Ready prompt:**
```text
Filmed by her boyfriend on a handheld phone at a night market, a woman in her twenties with wavy brown hair
and a yellow sundress holds up a skewer of grilled corn toward the lens, takes a big bite herself instead, and
laughs with her mouth full, eyes on the camera person. The camera pulls back slightly and shakes with his
laughter. Warm stall lighting, busy blurred market behind her, phone video look, deep focus, vertical 9:16.
Audio: market ambience, her laugh, she says: "Sorry, it was too good." Negative: no tripod smoothness, no
visible cameraman, no beauty filter, no subtitles, no watermark.
```
## 14. One-Liners
**When to use:** quick tests, mood probes, seed hunting, social hooks where speed matters more than control. A
one-liner still needs subject, action, camera, and style in a single sentence.

**Template:**
```text
[Subject] [one verb phrase] in [scene], [camera move], [style], [ratio].
```
**Ready prompts:**
```text
A lighthouse keeper climbs spiral stairs with a lantern during a storm, camera following from below, moody 35mm film, 16:9.

A cat in a tiny raincoat crosses a puddle-strewn alley at dawn, low tracking shot, soft storybook animation, 9:16.

Steam rises from a bowl of ramen on a wooden counter, slow push-in close-up, warm documentary light, 9:16, ASMR broth sounds.

A skateboarder lands a kickflip under a highway overpass at sunset, side tracking shot, gritty 16mm film, 16:9.
```
Use one-liners to find a direction, then rebuild the winner with the full six-part framework before spending
on longer segments.

## Choosing and Combining Templates
- Combine at most two templates: POV plus ASMR works; dance plus period plus fantasy usually collapses.
- When combining, one template owns the camera, the other owns the action. Decide which before writing.
- If a template keeps failing, simplify the action before changing the style. Motion complexity is the usual
  culprit.
- Save your own filled versions with the seed and settings that worked. A personal library of proven prompts
  beats any generic one.
