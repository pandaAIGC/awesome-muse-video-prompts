# Dialogue and Audio for AI Video

Sound is half the film and most of the credibility. Audiences forgive a
soft image; they do not forgive unintelligible dialogue, a voice that
changes between lines, or a silent room that should echo. This guide
covers writing lines that models and synthesizers can perform, the
current limits of lip-sync, and directing ambience, effects, and music.

## Decide the Audio Strategy First

Pick one primary strategy per film, before generating picture:

1. Narration-led: a voice-over carries story; characters rarely speak
   on camera. Most forgiving, best for explainers, ads, and shorts.
2. Dialogue-led: characters speak on camera with lip-sync. Highest
   risk; budget for retakes and cutaways.
3. Silent with music and effects: gesture and score carry emotion.
   Ideal for animation, product films, and cross-language release.
4. Native model audio: the video model generates speech and sound with
   the picture. Convenient, but voice and mix control are limited.
5. Hybrid: generate picture silent, add synthesized or recorded voices,
   ambience, and music in the edit. Maximum control; the professional
   default for anything longer than one clip.

## Writing Dialogue That Survives Synthesis

- Short lines. One idea per line, ideally under twelve words. Long
  sentences invite rushed delivery and lip-sync drift.
- Write for the ear: contractions, plain words, names used sparingly.
  If a line is hard to say aloud, it will sound worse synthesized.
- Mark performance in the script: pauses with ellipses or line breaks,
  emphasis with italics in your notes (not in the spoken text),
  emotional direction in parentheses before the line.
- Avoid tongue-twisters, dense numbers, and spelled-out abbreviations.
  Write "twenty twenty-six", not "2026", if that is how it should sound.
- Give each character a verbal fingerprint: sentence length, favorite
  words, formality level. Consistency of writing sells consistency of
  voice even when synthesis wobbles.
- Subtext over exposition. "You kept the key" beats "As you know, we
  used to live here together three years ago."
- Leave air. A beat of silence before an answer is acting; fill every
  second with speech and the film feels like a podcast with pictures.

Example, written for synthesis:

```text
MARA (quiet, not looking up): You came back.
JONAH (a beat too late): The train was... right there.
MARA: It is always right there.
```

## Lip-Sync: Limits and Cheats

Current models handle short, frontal, well-lit lines best. Expect
trouble with: profile angles, fast speech, overlapping dialogue,
singing, shouting, beards and hands over mouths, and lines longer than
about five seconds in one take.

Design around the limits:

- Cut on lines, not within them. One speaker per clip where possible.
- Use reaction shots: hear the line over the listener's face. This is
  standard film grammar and hides sync entirely.
- Shoot speakers in three-quarter view, medium close-up; extreme
  close-ups expose every phoneme error.
- Let characters turn away, walk, or handle props during longer lines.
- Keep mouths unobstructed and evenly lit; avoid backlight silhouettes
  for speaking shots.
- If a line matters and sync fails, re-record it as narration or put
  the words on screen as a designed title, not as an apology.
- Check sync at full speed with sound, then muted: muted viewing
  reveals mouth shapes that do not match any speech at all.

## Voice Consistency

A character whose voice changes pitch, accent, or age between lines
breaks the film faster than any visual flaw.

- One voice per character, chosen once, documented: provider, voice
  ID, language, speed, pitch, and any style prompt used.
- Generate all of a character's lines in one session with identical
  settings; pickups weeks later are where drift creeps in.
- Keep a reference line: a saved clip of the character saying a neutral
  sentence. Compare every new line against it before approving.
- Watch emotional range: many synthetic voices flatten under strong
  direction ("screaming with joy") or jump to a different persona.
  Direct with smaller steps ("brighter, smiling").
- For native-audio models, describe the voice identically in every
  prompt: age range, accent, timbre, pace. Verbatim repetition is the
  only casting control you have.
- Cast against confusion: two similar voices in one scene will blur.
  Contrast pitch, pace, or accent between speakers.

## Ambient Sound

Ambience is the glue between generated clips, which otherwise sound
like they were filmed in different universes.

- Build a bed per location: room tone, street, rain, cafe murmur,
  forest. Lay it under the whole scene, across cuts, at low level.
- Start the next scene's ambience a few frames before the picture cut
  (a sound bridge) to smooth transitions.
- Match ambience to picture logic: a tiled bathroom echoes, a carpeted
  bedroom does not; wind outdoors should move clothing and hair too.
- Specific beats general: one distant dog, one passing scooter, and a
  kettle clicking off tell a story; generic "city noise" tells nothing.
- Silence is a sound. Dropping ambience before a reveal focuses
  attention better than adding a sting.

## Music Direction

- Brief music like a scene partner: genre, instrumentation, tempo feel,
  emotional job, and what it must not do ("no lyrics under dialogue").
- Decide entry and exit points in the script, not in the mix. Music
  that starts on a story turn feels composed; music that starts at
  second zero and never stops feels like stock.
- Duck music under dialogue automatically and manually; if a word is
  masked, the mix is wrong regardless of how good the track is.
- A simple motif (three notes, one instrument) repeated at story turns
  beats a different track per scene.
- Respect rights: use licensed, generated-with-rights, or original
  music, and keep the license or generation record with the project.
  A named artist in a prompt ("in the style of...") is both a rights
  risk and a refusal trigger; describe the sound instead.

## Sound Effects

- Sync effects to visible impacts: footsteps, doors, glass, fabric.
  One frame early feels eager; three frames late feels broken.
- Foley sells generated motion: cloth rustle and breath make a
  weightless CGI character feel physical.
- Exaggerate selectively: the one object the story cares about (the
  lantern, the key, the phone) gets a slightly larger-than-life sound.
- Avoid library cliches at full volume: record-scratch, cartoon boing,
  and stock whooshes date a film instantly unless comedy is the point.

## Mix and Delivery Checklist

- [ ] Dialogue intelligible on a phone speaker at half volume
- [ ] No line clipped, distorted, or buried under music
- [ ] Ambience continuous across cuts within each scene
- [ ] Voice identity stable per character across the whole film
- [ ] Music entries and exits land on story beats
- [ ] Effects synced to impacts; no orphan sounds without a source
- [ ] Loudness consistent scene to scene; no sudden jumps
- [ ] Captions written from the final script, timed to the final cut
- [ ] A muted viewing still tells the story; a blind listen still
      tells the story. Both tests should pass.
