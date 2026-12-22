<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Stage 1 — Character Sheets

## Purpose

Create a visual reference for each character. Attach the sheet to every subsequent image or video generation featuring that character to keep the design consistent.

## Aspect ratio

Create each character sheet at the ratio agreed in Stage 0, either 16:9 or 9:16. The reference conditions both character design and video framing. Include the strict aspect ratio lock in the prompt. Use `--orientation landscape` for 16:9 or `--orientation vertical` for 9:16.

## Prompt template

```
Character reference sheet, [16:9 landscape | 9:16 vertical] orientation, soft 2D Disney/Pixar
animation style, clean rounded shapes, warm cinematic lighting.
STRICT ASPECT RATIO LOCK: the sheet MUST be exactly [16:9 | 9:16]. This sheet
will directly condition video output framing — no other ratio is acceptable.
Character: [age, gender, hair, eyes, each garment, exact colors, accessories,
and distinctive features]
Show: front view, side view, back view, 3/4 view, plus 3 expression close-ups
(happy, sad, determined). Same outfit and colors in every view, consistent
proportions. Plain soft neutral background, no text, no watermark.
```

## Workflow

1. Describe the character precisely, including clothing colors, hairstyle, and accessories. Get the user's approval before generating the sheet.
2. Generate the image with the CLI.

   ```
   /opt/hatch/bin/media-generation --media-subagent-output-type image \
     --orientation landscape --output-dir <project>/character_sheets \
     "<character sheet prompt>"
   ```

3. Verify the aspect ratio with `ffprobe` or an image viewer. Check that clothing and colors agree across all views. Revise the prompt and regenerate if needed.
4. Save each sheet under a clear name such as `milo-sheet-16x9.webp` or `lyra-sheet-16x9.webp`.

## Checklist

- [ ] Each main character has a sheet at the agreed aspect ratio.
- [ ] The user has approved each character description.
- [ ] Each sheet includes the required views and expressions on a plain background without text.
