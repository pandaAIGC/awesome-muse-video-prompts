<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Stage 5 — Generate Each Scene

## Purpose

Generate one video clip per mega prompt, from its opening frame to its closing frame. Review each clip before assembly.

## Command

```bash
/opt/hatch/bin/media-generation --media-subagent-output-type video \
  --orientation <landscape | vertical> \
  --image-file <character-sheet-1.webp> \
  --image-file <character-sheet-2.webp> \
  --image-file <K-first-frame.webp> \
  --last-frame-image <K-last-frame.webp> \
  --output-dir <project>/videos \
  --timeout-secs 600 \
  "<scene mega prompt>"
```

- Set `--orientation` explicitly to `landscape` for 16:9 or `vertical` for 9:16.
- Pass each character sheet with `--image-file` before the opening keyframe. All references must share the agreed aspect ratio.
- Pass the closing keyframe with `--last-frame-image`.
- Allow time for video generation. The example sets `--timeout-secs 600`.

## Review each clip

1. Run `ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,duration -of default=noprint_wrappers=1 <file>`. Check the agreed aspect ratio and target duration, about 10 seconds per clip in this example.
2. Check the opening, middle, and closing frames for character consistency. Regenerate with the same prompt or tighten the character lock if needed.
3. Compare the closing frame of clip N with the opening frame of clip N+1. Regenerate one of the clips if they differ enough to show a visible cut.
4. Run `ffprobe -show_streams` to check whether the clip carries audio. Record the result so you know which clips have background sound to keep and duck under narration during Stage 7.

## Practical tips

- Independent scenes can be generated in parallel with one command per scene.
- If a clip still drifts after two or three attempts, revise the mega prompt. Check for vague MOTION instructions or missing character details.
