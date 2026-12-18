---
name: muse-video-prompts
description: Write, adapt, reverse-engineer, and QA AI video prompts (Muse Video, Veo, Kling, Seedance, Wan, Hailuo, Grok). Use for text-to-video and image-to-video prompts, realistic street/POV/vlog/selfie/portrait shots, long multi-segment videos, animated shorts, storyboard planning, character consistency, dialogue/audio direction, and prompt troubleshooting.
---

# Muse Video Prompts

## Routing

| Task | Load |
|---|---|
| Write any single prompt | `references/six-part-framework.md` |
| Street / POV / vlog / selfie / portrait / landscape / dance / product / ASMR / period / fantasy / transition | `references/shot-type-templates.md`, then proven wording in `prompts/` (Chinese originals: `prompts/zh/`) |
| Video longer than one generation (30s+) | `references/long-video-segmentation.md` |
| Character drift, morphing, consistency | `references/continuity-qa.md` + `references/troubleshooting.md` |
| Full production: script, storyboard, art direction | `references/virtual-crew-workflow.md` |
| Animated short film | `references/animation-pipeline.md` + `examples/animation/` |
| Turn an existing video into a prompt | `references/reverse-prompt.md` |
| Camera language | `references/camera-moves.md` |
| Spoken lines, voice, music, SFX | `references/dialogue-audio.md` |
| Port a prompt to another model | `references/multi-model-adaptation.md` |
| Deep universal skills (QA, adapters, editing, assembly) | `skills-library/` |

## Core rules

1. Structure every prompt in six parts: Subject, Scene, Action (timed beats), Camera, Style/Light, Audio + Parameters + Negative.
2. One clear action per beat; time-stamp beats for multi-shot prompts.
3. Lock identity with concrete anchors (face, hair, outfit, one signature accessory) repeated verbatim in every segment; prefer reference images over text alone.
4. Specify camera as a physical device and movement ("handheld phone, slight natural shake"), not an abstract style word.
5. Direct audio explicitly: dialogue lines in quotes, ambient bed, music or "no music", no captions/watermark unless wanted.
6. For long videos, segment at natural cuts, chain first/last frames, and QA extracted frames before stitching.
7. Never promise exact face lock, exact dialogue wording, or readable on-screen text; flag these as verify-yourself items.
8. When reusing a library prompt, keep the author's credit and source link.
