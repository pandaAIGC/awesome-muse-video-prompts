# Attribution and Provenance

This repository integrates eight open-source projects into one skill. Duplicated techniques were deduplicated; overlapping prompt categories were merged. Per-file provenance headers mark copied material.

## Upstream sources

1. **masonmosen/muse-video-prompt-skill** (MIT, Copyright (c) 2026 Mason Mosen)
   Six-part prompt structure, multi-segment long-video stitching, frame-extraction QA loop.
   Integrated into: `references/six-part-framework.md`, `references/long-video-segmentation.md`, `references/continuity-qa.md` (original English synthesis).

2. **apimodels/muse-video-prompts** (CC BY 4.0)
   205 field-tested prompts across 13 categories, collected from X with author credits.
   Integrated into: `prompts/catalog-index-205.md` (full index, English titles, source links) and `prompts/apimodels-*.md` (English-language prompts reproduced in full with author credit). Non-English originals are indexed with English titles and source links. Prompt copyright belongs to the original authors.

3. **LuoJiangYong/muse-video-skill** (MIT, Copyright (c) 2026 Jiang Yong Luo)
   Virtual film-crew workflow (director/writer/DP/art/VFX/sound), 38-case technique library, multi-model compiler.
   Integrated into: `references/virtual-crew-workflow.md` (original English synthesis), `sources/virtual-crew-readme-en.md` (upstream English README, copied with attribution).

4. **museaigen/awesome-muse-prompts** (MIT, Copyright (c) 2026 Muse AI Generator)
   126 image/video prompts across 9 topics with English prompt text.
   Integrated into: `prompts/museaigen-*.md` (English prompt text reproduced with attribution).

5. **sonlovinbot-team/Muse-animated-short-film** (MIT, Copyright (c) 2026 Dang Huu Son)
   Animated-short pipeline: character sheets, story/script, keyframes, mega-prompts, VO, assembly.
   Integrated into: `references/animation-pipeline.md` (original English synthesis), `examples/animation/` (English translations of upstream references and the worked example, with attribution).

6. **dichenxiang/muse-video-prompt** (no license file)
   Director-interview storyboard expansion, video-to-prompt reverse engineering, continuity validation.
   Integrated into: `references/reverse-prompt.md` — ideas only, entirely original wording; no upstream text copied.

7. **svenkatreddy/universal-video-skills** (MIT, Copyright (c) 2026 Smarty)
   Ten universal video skills: prompt craft, cinematic direction, character consistency, dialogue/audio, model adapters, video QA, assembly/delivery, editing existing footage, story/shots.
   Integrated into: `skills-library/` (copied with attribution), `references/camera-moves.md`, `references/dialogue-audio.md`, `references/multi-model-adaptation.md` (original English synthesis).

8. **imagineVid/Awesome-muse-video-prompts-and-skills** (CC BY 4.0, Copyright (c) 2026 ImagineVid)
   Real-clip prompt cases focused on spatiotemporal consistency and camera-move breakdowns.
   Integrated into: `prompts/imaginevid-consistency-cases.md`, `sources/imaginevid-*.md` (copied with attribution). Case rights belong to their creators.

## Chinese prompts (`prompts/zh/`)

Original Chinese prompts are reproduced in `prompts/zh/` under their upstream licenses, credited per file/entry: apimodels (CC BY 4.0, 168 prompts, prompt text © original authors), museaigen (MIT, 126 prompts), imagineVid (CC BY 4.0, 9 cases), LuoJiangYong (MIT, 38 cases + 1 index), masonmosen (MIT, 8 template/workflow files). dichenxiang has no license file, so none of its text is reproduced.

## License of this repository

Original synthesis, organization, templates, and examples in this repository are MIT-licensed; see `LICENSE`. Copied upstream material remains under its original MIT or CC BY 4.0 terms as noted above.
