# Multi-Model Adaptation

The same shot rarely survives a model change word-for-word. Each video
model has its own prompt grammar, strengths, duration habits, and
failure modes. This guide explains what to change when moving a prompt
between Muse Video, Veo, Kling, Seedance, Wan, Hailuo, and Grok, and
how to keep a portable master prompt that adapts cleanly.

Model capabilities change quickly. Treat the profiles below as starting
assumptions and verify with a two-clip test before committing a project:
one dialogue close-up and one wide action shot reveal most differences.

## Keep a Portable Master Prompt

Write every shot once in a model-neutral master form, then adapt:

```text
Subject: [identity block, verbatim]
Setting: [location, time, key props]
Action: [beats, start -> change -> end]
Camera: [framing, move, speed]
Light/palette: [source, direction, colors]
Style: [medium, texture, lens feel]
Audio: [dialogue lines, ambience, music] (if supported)
Duration/aspect: [seconds, ratio]
Negatives: [known failure modes for this shot]
```

Adaptation is then a translation exercise: reorder blocks, change
phrasing density, move audio in or out, and swap parameter syntax.
Never adapt from another adaptation; always go back to the master, or
small compromises compound into a different shot.

## What Changes Per Model

### Muse Video
- Strengths: character consistency from reference images, clean
  product and portrait work, forgiving natural-language prompts.
- Prompt style: full sentences, subject first. Identity blocks and
  style blocks paste in verbatim and hold well.
- Watch: keep action chains simple; elaborate multi-character blocking
  benefits from splitting into shorter shots.
- Audio: plan sound in post unless your workflow provides native
  audio; write the sound plan alongside the prompt.

### Veo (Google)
- Strengths: native audio including dialogue, strong physics, good
  prompt adherence on detailed scene descriptions.
- Prompt style: structured description works well - subject, context,
  action, style, camera, composition, ambience. Put dialogue in quotes
  with speaker attribution: `She says: "You came back."`
- Watch: dialogue lines must be short; long speeches drift. Describe
  voices explicitly and identically across shots.
- Parameters: duration and aspect ratio are settings, not prompt text;
  do not waste words asking for them in prose.

### Kling
- Strengths: character consistency with reference elements, expressive
  human motion, good image-to-video from keyframes.
- Prompt style: concise subject + action + scene, then camera. It
  rewards clear motion verbs and penalizes contradictory instructions.
- Watch: negative prompts matter here; list the specific defects you
  fear (extra fingers, warped face, text). Keep one action per clip.
- Modes: quality modes change motion smoothness; test the same prompt
  in both before a long project.

### Seedance
- Strengths: multi-shot sequences from one prompt, strong camera-move
  vocabulary, good subject consistency across cuts in a single
  generation.
- Prompt style: shot-by-shot description with explicit cut points
  ("Shot 1: ... Cut to Shot 2: ...") is understood and useful.
- Watch: the more shots per generation, the less control per shot.
  For hero moments, still generate single shots and edit yourself.
- Timing language ("in the first two seconds") is honored better than
  average; use it for beats.

### Wan (open models)
- Strengths: local or hosted open-weight flexibility, fine control via
  parameters, no content surprises from a closed platform, good for
  stylized and anime work with the right variant.
- Prompt style: detailed descriptive prompts; quality tags and style
  descriptors carry weight. Negative prompts are important and often
  long.
- Watch: identity consistency depends on your reference workflow
  (first/last frame, character LoRA, control nets) rather than the
  prompt alone. Budget setup time; results vary by variant and host.
- Parameters: steps, guidance, and seed are part of the prompt log;
  record them or the shot is not reproducible.

### Hailuo (MiniMax)
- Strengths: expressive faces, energetic motion, good value for
  character-driven social content.
- Prompt style: natural language with clear emotion and action;
  bracketed camera commands in some versions (for example
  `[Push in]`) - check the current syntax for your surface.
- Watch: high energy can overshoot calm scenes; add pacing words
  ("gentle", "unhurried", "subtle") for quiet beats.
- Faces: close-ups are a strength, so dialogue-adjacent reaction shots
  are a good use; still verify lip-sync before relying on it.

### Grok (xAI)
- Strengths: fast iteration, playful and meme-adjacent content, image
  editing feeding directly into video.
- Prompt style: short, direct instructions; conversational refinement
  ("same scene, now at night") works well for exploration.
- Watch: treat it as a sketching and social-content tool unless your
  tests prove otherwise for cinematic work; verify resolution, duration,
  and rights terms for commercial delivery.
- Consistency: lean on starting from a generated still and describing
  only the motion.

## Translation Table

| Master element | Sentence-style models (Muse, Veo) | Concise models (Kling, Hailuo) | Parameter models (Wan) |
|---|---|---|---|
| Identity block | Full sentences, verbatim | Compressed noun phrases | Tags + reference image |
| Action | Beats with cause and effect | One strong verb chain | Verb chain + motion settings |
| Camera | Named move + framing | Named move, short | Named move + control input if any |
| Negatives | "No text, no extra people" in prose | Dedicated negative field | Long negative prompt |
| Dialogue | Quoted lines (Veo) or post | Post, or short native lines | Post |
| Duration | Setting | Setting | Frames/steps setting |

## Adaptation Workflow

1. Lock the master prompt and reference stills.
2. Pick the target model by shot type, not by habit: dialogue to the
   best native-audio model, identity-critical shots to the best
   reference model, spectacle to the best physics model. A finished
   film may legitimately mix models per shot if the style block holds.
3. Translate using the table; change phrasing, not content.
4. Generate a test pair (close-up + wide) and score against the
   continuity checklist in `reverse-prompt.md`.
5. Record the adapted prompt, model, version, and settings in the
   generation log next to the master. Future you will thank present you.
6. If a model fails the same shot three times for the same reason,
   redesign the shot for that model or move the shot to another model.
   Loyalty to a tool is not a production strategy.

## Consistency Across Models

- Same reference stills everywhere; do not re-generate character refs
  per model, or each model invents a slightly different person.
- Same style block wording; only grammar around it changes.
- Match aspect ratio, frame rate feel, and color grade in the edit;
  a unifying grade hides model seams better than prompt tweaks.
- Keep dialogue in one audio pipeline even if picture mixes models,
  so voices never change with the renderer.

## Rights and Delivery Notes

- Check each platform's commercial-use terms, watermark policy, and
  content rules before client work; they differ and they change.
- Record which model made which shot. If a platform's terms or a
  client's policy later questions a clip, the log is your evidence.
- Export masters at the highest quality each model offers; re-encoding
  a compressed clip for delivery loses detail you cannot recover.
