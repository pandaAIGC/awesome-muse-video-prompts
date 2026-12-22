<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Stage 4 — Scene Mega Prompts

## Purpose

Write one reusable prompt per scene. Include the style and character locks, opening and closing frames, action, camera movement, sound, music, and narration.

## Prompt structure

```
<Style lock>, 16:9.
FIRST FRAME: <opening frame description matching the opening keyframe>
MOTION: <actions in chronological order>
CAMERA: <camera movement, such as a push-in, orbit, or aerial follow>
LAST FRAME: match <closing keyframe>
SOUND: <specific sounds such as wind, footsteps, and crackling flames>
MUSIC: <how the music develops during the scene>
VO (warm narrator): "<narration from STORY.md>"
```

## Global locks

Prepend these constraints to every prompt.

```
Soft 2D Disney/Pixar animation, clean rounded shapes, warm cinematic lighting,
painterly rich backgrounds, [16:9 landscape 1280x720 | 9:16 vertical 720x1280],
no text, no watermark.
STRICT ASPECT RATIO LOCK: the output MUST be exactly [16:9 | 9:16] — the same
ratio locked in project intake. All attached references already share this
ratio; never introduce a mismatched one.
<Character locks for the characters in the scene, copied verbatim from STORY.md>
Keep every character exactly on-model with the attached sheets in all frames.
```

## Reference order

1. Sheets for the characters in the scene, such as MILO_SHEET and LYRA_SHEET.
2. Opening keyframe.
3. Closing keyframe.

Enter the prompt after attaching the references.

## Physical plausibility

Describe how the action happens. Examples from the project include the following.

- To light a glass lantern, open the glass panel, touch a taper to the wick, then close the panel.
- In a storm, wind tears the paper lanterns. The flames flicker in the rattling glass enclosures before going out.
- The large lantern has a bottom opening and an iron fire tray. The character enters through the opening and reaches the tray before the lantern lights up.

Review every action in the MOTION section and rewrite any step that could not happen as described.

## Checklist

- [ ] Each scene has one mega prompt covering all seven sections from FIRST FRAME through VO.
- [ ] Each prompt includes character and style locks.
- [ ] Attach character sheets before the opening and closing keyframes.
- [ ] Check all actions for physical plausibility.
