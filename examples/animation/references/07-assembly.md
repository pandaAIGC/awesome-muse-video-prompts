<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Stage 7 — Assemble With FFmpeg

## Purpose
Join the clips into one film, mix the narration at the agreed timecodes, and verify the exported file.

## Step 1 — Inspect the source audio
```bash
ffprobe -v error -show_entries stream=index,codec_type -of csv <clip.mp4>
```
- Keep existing background audio such as wind or music and duck it under the narration.
- For silent clips, add the narration directly.

## Step 2 — Normalize the clips
Use the aspect ratio from Stage 0. Export 16:9 clips at 1280×720 or 9:16 clips at 720×1280.
```bash
# 16:9:
ffmpeg -i <clip>.mp4 -vf "scale=1280:720,fps=24" \
  -c:v libx264 -pix_fmt yuv420p -c:a aac -ar 48000 <clip>_norm.mp4
# 9:16:
ffmpeg -i <clip>.mp4 -vf "scale=720:1280,fps=24" \
  -c:v libx264 -pix_fmt yuv420p -c:a aac -ar 48000 <clip>_norm.mp4
```
Before concatenation, use the same resolution, 24 fps, and AAC audio at 48 kHz for every clip.

## Step 3 — Join the scenes
```bash
# list.txt: one file '<clip>_norm.mp4' entry per line, in scene order (1 through N)
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4
```
The shared closing and opening keyframe makes the cut nearly invisible. If matching frames linger at the cut, trim with `-ss` or `-t` before concatenation.

## Step 4 — Mix narration at the scene timecodes
For scenes of equal duration D, start the narration for scene N at (N−1) × D + 1 seconds. This example uses 10-second scenes and a joined file with an audio stream.
```bash
ffmpeg -i joined.mp4 -i vo_scene1.mp3 -i vo_scene2.mp3 \
 -filter_complex "[1:a]adelay=1000|1000[a1];[2:a]adelay=11000|11000[a2]; \
 [0:a][a1][a2]amix=inputs=3:duration=first:normalize=0[a]" \
 -map 0:v -map "[a]" -c:v copy -c:a aac final.mp4
```
`adelay` takes milliseconds. Narration for scene 2 starts at 11 seconds, so use a delay of 11000.

## Step 5 — Verify the final file
```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate -of default=noprint_wrappers=1 final.mp4
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1 final.mp4
```
Verify the agreed resolution, 24 fps, both audio and video streams, and the planned total duration. Watch the entire export before delivery.
