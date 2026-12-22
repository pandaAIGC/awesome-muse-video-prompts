<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Stage 6 — Voice-over Production

## Narration

Use one or two sentences near the start of each scene. Leave space for the visuals, sound effects, and music. Aim for narration across about 50–60% of the film. At an emotional peak, a brief opening line can give way to the scene itself, as when a character begins singing after ten years of silence.

## Step 1 — Write VO_SCRIPT.md

For each scene, include the timecode, the line in the selected language, and delivery notes. With equal-length scenes, scene N starts at (N−1) × scene duration. Start narration about one second into the scene and finish about two seconds before the end. An ellipsis calls for a pause of about half a second.

```markdown
## SCENE N — "<title>" (start–end)
*Start narration at X and finish before Y.*
**Narration:** <line>
*Direction: <delivery notes, such as lower the voice at the end>*
```

## Step 2 — Record the narration

### Option A — Text-to-speech

```bash
/opt/hatch/bin/tts speak --voice <voice-id> --language <language-code> \
  --output <project>/audio/vo_sceneN.mp3 --text-stdin <<< "<narration line>"
```

- Use the voice catalog at `/opt/hatch/skills/voice-selector/voice_source.json` to find a warm narrator suited to the selected language. Listen to a sample before generating all the lines.
- Pass the narration through `--text-stdin`.
- Use `ffprobe -show_entries format=duration` to verify that each recording fits within its scene.

### Option B — Record with a performer

- Share `VO_SCRIPT.md` and the recording specs. Use 48 kHz WAV, record without background music, and capture two or three takes per line.
- Provide a text-to-speech sample as a pacing reference if helpful.

## Checklist

- [ ] The script includes each timecode and delivery note.
- [ ] Each recording is shorter than its scene.
- [ ] Listen to every recording and confirm that each line ends cleanly.
