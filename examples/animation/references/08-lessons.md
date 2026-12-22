<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Lessons From "The Last Lantern"

These production lessons came from regenerating and reviewing clips for the example film.

## 1. Approve the script before generating artwork

Changing a story detail after generation means remaking the keyframes and clips for affected scenes. Get the user's approval on `STORY.md` in Stage 2.

## 2. Describe character details precisely

“A young man in a blue jacket” can yield a different jacket in every scene. In the character lock, name each garment and its colors. For example, use “blue double-breasted keeper's jacket with gold buttons and gold trim, brown trousers, brown boots.”

## 3. Attach character sheets first

Reference order affects character consistency. Attach the character sheets before the keyframes to reduce visual drift.

## 4. Check each action for physical plausibility

A character lighting a lantern must open the glass panel, light the wick, and close the panel. In a storm, show paper lanterns tearing or flames flickering in rattling glass housings before they go out. Describe the visible steps in MOTION.

## 5. Plan match cuts at the keyframe stage

Use the same file for scene N's closing keyframe and scene N+1's opening keyframe. Editing joins the clips, and the shared keyframe gives the editor a consistent cut point.

## 6. Revise the prompt after two or three attempts

If the clip still drifts, check for vague motion instructions, missing character details, or physically implausible action before generating again.

## 7. Inspect the source audio before mixing

Some generated clips already have wind or music. Use `ffprobe` to see which clips carry audio, then decide which sound to keep and duck under narration.

## 8. Normalize before concatenation

Mixing 1248×704 and 1280×720 clips in one concatenation can cause an error or distorted framing. Standardize the resolution, frame rate, and codecs first.

## 9. Leave room for the image and score

An 80-second film can use about 45 seconds of narration. Let visuals and music carry the emotional high point.

## 10. Name files by scene

Use names such as `scene1-fading-light.mp4` to make the right clips easy to find as the collection grows.

## 11. Lock the aspect ratio at intake

Choose 16:9 or 9:16 before generating references. Use the same ratio for character sheets, keyframes, and video clips.
