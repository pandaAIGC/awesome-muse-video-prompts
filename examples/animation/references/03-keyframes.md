<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Stage 3 — Keyframes

## Purpose

Generate the opening and closing images for each scene in advance. A film with N scenes uses N+1 keyframes, from K1 to K(N+1).

## Workflow

1. List the keyframes from `STORY.md`. K1 opens scene 1, K2 closes scene 1 and opens scene 2, and K(N+1) closes the final scene.
2. Generate each keyframe at the agreed aspect ratio. **Attach the sheets of the characters appearing in the frame first**, then provide the prompt.

   ```
   /opt/hatch/bin/media-generation --media-subagent-output-type image \
     --orientation landscape \
     --image-file <path/character-sheet.webp> \
     --output-dir <project>/keyframes \
     "<keyframe description, style lock, and character lock copied from STORY.md>"
   ```

3. Check each keyframe's aspect ratio, compare character details against their sheets, and check the lighting and mood against the scene beat.
4. Use clear filenames such as `k1-city-dusk.webp` and `k2-spark-falls.webp`.

## Checklist

- [ ] Every keyframe from K1 to K(N+1) exists.
- [ ] Scene N's last frame and scene N+1's first frame use the same file.
- [ ] All characters match their reference sheets.
- [ ] All images use the agreed aspect ratio.
