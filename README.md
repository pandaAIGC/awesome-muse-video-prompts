# Awesome Muse Video Prompts

A comprehensive Agent Skill for AI video generation: prompt frameworks, copy-paste templates, 300+ field-tested prompts, a virtual film-crew workflow, an animation pipeline, continuity QA, and multi-model adaptation — integrated and deduplicated from eight open-source collections.

## What is inside

| Section | Contents |
|---|---|
| `SKILL.md` | Agent routing: which reference to load for which task |
| `references/six-part-framework.md` | The six-part prompt structure with worked examples |
| `references/shot-type-templates.md` | Templates: street, POV, vlog, selfie, portrait, landscape, dance, product, ASMR, period, fantasy, transitions |
| `references/long-video-segmentation.md` | 30s/45s/60s recipes, segment chaining, stitch + frame QA |
| `references/continuity-qa.md` | Character locks, consistency tests, failure taxonomy, QA checklist |
| `references/virtual-crew-workflow.md` | Director/writer/DP/art/VFX/sound roles, phase pipeline, 38-case technique library |
| `references/animation-pipeline.md` | Animated short: character sheets to final assembly |
| `references/reverse-prompt.md` | Video-to-prompt reverse engineering + storyboard expansion |
| `references/camera-moves.md` | Camera vocabulary and prompt phrasing |
| `references/dialogue-audio.md` | Dialogue, lip-sync, ambient sound, music direction |
| `references/multi-model-adaptation.md` | Muse Video / Veo / Kling / Seedance / Wan / Hailuo / Grok differences |
| `references/troubleshooting.md` | Failure modes and fixes |
| `prompts/` | Prompt libraries by category + a 205-prompt catalog index with source links |
| `prompts/zh/` | 300+ original Chinese prompts （中文提示词） by category/topic, with author and source credit — see `prompts/zh/README.md` |
| [`prompts/zh/luojiangyong-cases/`](prompts/zh/luojiangyong-cases/INDEX.md) | LuoJiangYong’s film and advertising techniques (38 cases + 1 index) |
| `examples/` | End-to-end worked examples and a full animated-short example |
| `skills-library/` | Ten universal video skills (prompt craft, cinematic direction, character consistency, dialogue/audio, model adapters, QA, assembly, editing, story/shots) |
| `sources/` | Upstream English documentation kept for provenance |

## Quick start

As an Agent Skill: install this folder where your agent loads skills, then ask in plain language:

- "Write a 10-second street-photography POV prompt, photorealistic, handheld."
- "Plan a 30-second product film in three segments with continuity anchors."
- "Reverse-engineer this video into a reusable prompt."
- "Run the virtual crew: storyboard a sci-fi short like Blade Runner 2049."

Without an agent: start with `references/six-part-framework.md`, grab a template from `references/shot-type-templates.md`, and steal proven wording from `prompts/`.

## Honest limits

- Face/identity lock across segments is best-effort, never guaranteed; use reference images and continuity anchors, then QA extracted frames.
- Dialogue lip-sync and exact spoken wording vary by model; verify audio yourself.
- Prompt results are model- and version-dependent; a prompt that tested well once can drift.

## Sources and license

Integrated from eight open-source projects; see `ATTRIBUTION.md` for per-section provenance and each upstream license. This repository's original synthesis is MIT-licensed (`LICENSE`). Upstream MIT/CC BY 4.0 material remains under its original terms with credit preserved; individual prompt copyright belongs to the original authors, who are credited with source links.
