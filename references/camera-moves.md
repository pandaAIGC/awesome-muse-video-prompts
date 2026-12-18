# Camera Moves: Vocabulary and Prompt Phrasing

Camera language is the cheapest production value in AI video: the same
subject reads as a documentary, an advertisement, or a thriller purely
from how the camera behaves. This reference lists the core moves, when
to use each, and phrasing that generation models reliably understand.

General rules before the table:

- One primary move per shot. "Pan left while dollying in and tilting
  up" produces mush. Combine at most two, and sequence them ("then").
- State start and end framing: "from wide shot to medium close-up"
  gives the model a destination.
- State speed in human terms: slow, gentle, brisk, whip-fast. Add
  duration when the tool accepts it.
- Say what the camera follows or reveals. Moves need a subject or a
  target, not just a direction.
- Keep the subject's action and the camera's action in separate
  sentences so the model does not merge them.

## The Vocabulary

| Move | What it does | Use it when | Prompt phrasing |
|---|---|---|---|
| Static / locked-off | Camera does not move | Deadpan comedy, tableaux, product hero shots, letting action perform | "locked-off static camera, tripod shot, no camera movement" |
| Pan | Rotates left/right on a fixed axis | Following lateral action, revealing a landscape, scanning a room | "slow pan right, following her as she crosses the room" |
| Tilt | Rotates up/down | Revealing height, looking from object to face, vertigo | "tilt up from her boots to her face" |
| Dolly in / push-in | Camera physically moves closer | Growing intimacy or dread; the classic emphasis move | "slow dolly push-in from medium shot to close-up" |
| Dolly out / pull-back | Camera moves away | Revealing context, isolation, a twist in the wider frame | "steady pull-back revealing the empty stadium around him" |
| Tracking / trucking | Moves alongside the subject | Walking-and-talking, journeys, keeping pace with energy | "tracking shot moving alongside her at walking pace, profile view" |
| Follow shot | Moves behind the subject | Entering a space with the character, games, exploration | "camera follows behind him through the doorway" |
| Crane / jib up | Rises (or descends) vertically | Openings, endings, god's-eye reveals, musical numbers | "crane shot rising from street level to above the rooftops" |
| Aerial / drone | High, sweeping flight | Geography, scale, travel, establishing a world | "aerial drone shot sweeping over the coastline toward the lighthouse" |
| Orbit / arc | Circles the subject | Product spins, hero moments, romantic emphasis | "slow 90-degree arc around her as she turns to camera" |
| Handheld | Natural shake, operator presence | Documentary realism, urgency, vlog intimacy | "handheld camera, subtle natural shake, documentary feel" |
| POV | Camera is a character's eyes | Immersion, horror, product-in-hand demos, boyfriend/girlfriend POV formats | "first-person POV, hands visible reaching for the cup" |
| Over-the-shoulder | Behind one character toward another | Dialogue coverage, confrontations, reading a screen | "over-the-shoulder shot, her shoulder soft in foreground" |
| Whip pan | Very fast pan, motion blur | Transitions, energy, comedy punctuation | "whip pan right, motion blur, landing on the doorway" |
| Rack focus | Focus shifts between planes | Redirecting attention without moving the camera | "rack focus from the letter in foreground to her face behind it" |
| Zoom in / out | Lens focal length changes, camera still | Surveillance feel, retro zooms, sudden emphasis | "slow zoom in on the window" (note: different feel from dolly) |
| Dolly zoom | Dolly one way, zoom the other | Vertigo, realization, dread | "dolly zoom, background stretching away as his face stays the same size" |
| Dutch angle | Tilted horizon | Unease, madness, stylized action | "dutch angle, horizon tilted, uneasy mood" |
| Low angle | Camera below subject, looking up | Power, heroism, monumentality | "low-angle shot looking up at her against the sky" |
| High angle / top-down | Camera above, looking down | Vulnerability, patterns, tabletop and food shots | "top-down overhead shot of the desk, hands arranging photos" |
| Push-through / pass-through | Camera passes through an object or opening | Seamless transitions, entering a screen or mirror | "camera pushes through the keyhole into the room beyond" |
| SnorriCam / body mount | Camera fixed to subject, background moves | Disorientation, intoxication, stylized music video | "camera rigged to his chest, his face steady while the street sways behind him" |

## Framing Sizes (Say These Too)

A move without a framing is half an instruction. Pair them:

- Extreme wide: subject small in a landscape; scale and loneliness.
- Wide / full shot: whole body and setting; geography and choreography.
- Medium shot: waist up; the workhorse of dialogue and action.
- Medium close-up: chest up; conversation with emotion.
- Close-up: face; reaction and decision.
- Extreme close-up: eyes, hands, a detail; emphasis and inserts.
- Insert / cutaway: an object that carries story information.

Example: "Medium close-up, slow push-in to close-up as she decides."
That single sentence gives start, end, move, and motivation.

## Lens Feel

Models respond to lens language as a mood shorthand:

- "35mm lens, natural perspective" - honest, documentary-adjacent.
- "50mm lens, shallow depth of field" - portrait intimacy, soft background.
- "85mm portrait lens, creamy bokeh" - beauty and fashion close-ups.
- "24mm wide-angle, deep focus" - interiors, energy, slight distortion.
- "Anamorphic lens, horizontal flares, widescreen" - epic cinema signal.
- "Macro lens" - texture, products, insects, food detail.
- "Fisheye" - skate, music video, playful distortion; use sparingly.

Do not stack contradictory lens claims ("macro wide-angle anamorphic").
Pick one and let it set the look.

## Combinations That Work

- Push-in + rack focus: attention narrows twice; good for realizations.
- Tracking + handheld: energetic realism; good for markets, streets,
  behind-the-scenes.
- Crane up + pull-back: the classic ending reveal; pairs with music swell.
- Static wide, then cut to close-up: let editing, not movement, create
  emphasis. Often stronger than a zoom.
- Orbit + slow motion: product and fashion hero shots.
- POV + push-through: entering phones, mirrors, paintings, memories.
- Whip pan as transition: end shot A whipping right, start shot B
  whipping in from the left; the blur hides the cut.
- Foreground wipe: subject or object passes close to lens, filling the
  frame; cut behind it to a new scene. Reliable with generated clips.

## Combinations That Fight

- Pan + orbit + zoom at once: the model averages them into drift.
- Handheld shake on a product hero shot: reads as a mistake, not style.
- Fast moves with dialogue: lip-sync and identity both degrade.
- Aerial moves for intimate beats: scale kills emotion.
- Constant movement in every shot: when everything moves, nothing is
  emphasized. Static shots make moving shots mean something.

## Motivating the Move

Ask what changes for the audience during the move:

- Push in = "pay attention, this matters / feel closer".
- Pull back = "see the bigger truth / feel the isolation".
- Pan to reveal = "there is more than you thought".
- Tilt up = "this is bigger than you".
- Handheld = "this is really happening".
- Locked-off = "watch what happens inside the frame".

If you cannot finish the sentence "the camera moves because...", make
the shot static and spend the effort on subject action instead.

## Prompt Checklist for Camera

- [ ] Framing size stated (start, and end if it changes)
- [ ] One primary move, named with standard vocabulary
- [ ] Direction and target stated (pan right to the window)
- [ ] Speed stated in plain words
- [ ] Lens feel stated once, consistently with the style block
- [ ] Subject action in a separate sentence
- [ ] Move is motivated by the beat
