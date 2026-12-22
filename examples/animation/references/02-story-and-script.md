<!-- Provenance: sonlovinbot-team/Muse-animated-short-film (MIT), translated with attribution -->

# Stage 2 — Story Bible

## Purpose

Turn the user's idea into one approved story bible before generating artwork. Use it as the source for every subsequent prompt.

## Decisions from Stage 0

- Confirm the scene count agreed at intake. The starting estimate is the running time in seconds divided by 10, rounded up.
- Use the languages selected at intake for discussion and narration.

## Discussion questions

Ask one short question at a time.

1. Who is the film about? Establish the lead character's age, personality, and appearance.
2. What is the story in one sentence? Identify the character, goal, obstacle, and stakes.
3. What world and visual style fit the story? Examples include 2D Disney/Pixar, anime, and 3D.
4. Confirm the number and length of the scenes. Eight 10-second scenes make an approximately 80-second film.
5. Confirm the voice-over language. Will the film use a narrator or character dialogue?
6. Is there a recurring musical theme, such as a lullaby that becomes a full orchestral arrangement at the climax?
7. How does the emotion change across each scene? Where does it peak?

## STORY.md template

Share the completed story bible with the user for approval.

```markdown
# <FILM TITLE> — Story Bible
*Visual style, scene count, and narration language*

## Logline
<one sentence>

## Characters (CANONICAL LOCK — copy verbatim into each prompt)
- **<NAME> (age, role):** <detailed appearance, personality, and arc>

## World & Style Lock
<world, visual style, 16:9 1280x720, sound, music, narration>

## Continuity Rule
**Last frame of Scene N = first frame of Scene N+1 (match cut).**

### Scene N — "<scene title>"
- Beat: <primary emotion>
- First frame: <description>
- Last frame: <description> (= first frame of Scene N+1)
- VO: "<narration line>"
- Music: <how the music develops>
```

## Approval checklist

- Write character descriptions in enough detail to paste into prompts verbatim.
- Describe the first and last frames of every scene so Stage 3 can use them as keyframe briefs.
- Keep narration to one or two short, easily translated sentences per scene.
- Get the user's approval before Stage 3. Later script changes can require regenerating affected artwork.
