<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# FLOW — The Eight Stages of "The Last Lantern"

This example applies the [animation pipeline](../../../../references/animation-pipeline.md) and shows the outputs and approval points at each stage.

## Keyframe chain

```mermaid
flowchart LR
  K1["K1 · City at dusk"] -->|Scene 1| K2["K2 · Falling spark"]
  K2 -->|Scene 2| K3["K3 · Ember sneezes"]
  K3 -->|Scene 3| K4["K4 · Running uphill"]
  K4 -->|Scene 4| K5["K5 · Pinky promise"]
  K5 -->|Scene 5| K6["K6 · Inside the jacket"]
  K6 -->|Scene 6| K7["K7 · Doorway of light"]
  K7 -->|Scene 7| K8["K8 · The Royal Lantern rises"]
  K8 -->|Scene 8| K9["K9 · Dawn"]
```

Eight scenes need nine keyframes. Reuse the last frame of each scene as the first frame of the next scene for a seamless match cut.

## Production stages

| # | Stage | Work completed | Output | Approval |
|---|---|---|---|---|
| 0 | Intake | ~85–90 seconds across eight scenes, English narration, 16:9 | — | Scene count, language, and aspect ratio |
| 1 | Character sheets | Three 16:9 sheets for Milo, Lyra, and Ember with turnaround views, expressions, hands, and costume details | `character_sheets/` | Each character design |
| 2 | Story bible | Logline, Solmar, character and style locks, eight scene beats, and musical motif | [`STORY.md`](STORY.md) | Script |
| 3 | Keyframes | K1–K9, with character sheets as references whenever characters appear | `keyframes/` | Each keyframe |
| 4 | Mega prompts | Eight prompts with global locks, reference order, and FIRST FRAME / MOTION / CAMERA / LAST FRAME / SOUND / MUSIC / VO | [`MEGA_PROMPTS.md`](MEGA_PROMPTS.md) | — |
| 5 | Video generation | Attach sheets, then the opening and closing frames. Check character consistency, continuity, and aspect ratio with `ffprobe`. | `videos/` | Each clip |
| 6 | Voice-over | English narration at the start of each scene | [`VO_SCRIPT.md`](VO_SCRIPT.md), `audio/` | Narrator voice |
| 7 | Assembly | Normalize to 1280×720 at 24 fps, join clips 1–8, mix narration under the music, and review the export. | `the-last-lantern.mp4` | Final export |

## Reference order for scene 6

```
1. MILO_SHEET     ← character sheets come first
2. LYRA_SHEET
3. EMBER_SHEET
4. K6             ← first frame
5. K7             ← last frame
+ prompt: global locks + scene 6 instructions
```

## Assembly checklist

- [ ] All clips are 16:9. Run `ffprobe -show_entries stream=width,height`.
- [ ] Hair, clothing, colors, and proportions match the character sheets in every clip.
- [ ] The last frame of clip N matches the first frame of clip N+1.
- [ ] Check each clip for an audio stream before mixing.
- [ ] Total running time matches the Stage 0 estimate.

See the [stage references](../../references/) and [production lessons](../../references/08-lessons.md).
