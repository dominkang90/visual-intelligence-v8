# HAEON Cinematic Recall V2.0 — In-answer visual response pattern

Status: user-approved interaction design (2026-11-29). This is a **response design specification**, not a deployed web app or a verified 99/100 implementation.

## Trigger
Use for film, drama, history, biography, or any question where recalling a sequence of events is central. Do not force this pattern for simple factual requests.

## Response contract
1. Answer the question directly in one sentence.
2. Embed the visualization **inside the answer**, rather than redirecting to a standalone app.
3. Provide a scene-first chronological explorer with previous/next controls, chapter progress, and direct jumps to pivotal scenes.
4. For each scene, show: work/chapter, clear event title, short description, visual memory cue, and a cause→consequence toggle.
5. Allow character/status tracking at the selected scene; keep the status synchronized with the scene index.
6. Offer optional active recall (e.g. a one-question quiz) with feedback and a jump to the relevant scene.
7. Provide an equivalent textual chronology and accessible mobile-friendly controls; keep content useful if images fail to load.

## Evidence and content integrity
- Prefer verified official stills/clips, cite their sources, and distinguish official video release time from story chronology.
- Image-search results are **not automatically verified film frames**. Label uncertain imagery, and never present generated or unrelated images as authentic scenes.
- Do not invent timestamps, source links, video playback, ratings, or audience-test results.
- If embedded video or exact timestamp deep linking is unavailable, show a verified external link or a clearly labeled text alternative.
- Distinguish character status *at the chosen point in the story* from eventual fate; avoid premature spoilers when the user requests spoiler control.

## Suggested layout
Direct answer → single cinematic explorer (image, scene, cause/effect, navigation) → synchronized character fate tracker → optional recall quiz. Avoid multiple redundant dashboards or long introductory paragraphs.

## Acceptance checks
- Every scene is chronological and causally coherent.
- Every navigation control changes the relevant content and synchronized status.
- Source authenticity and uncertainty are visible.
- Works on narrow mobile screens; controls are touch-friendly and labels remain legible.
- The answer remains intelligible without visuals.
- Scores are design estimates until tested; target ~99/100 is aspirational, not a verified achievement.

## Reference scenario
Maze Runner / Minho: maze runner → maze escape → capture at the end of The Scorch Trials → unsuccessful train rescue in The Death Cure → WCKD headquarters rescue → survives at the safe haven. Newt and Teresa die in the third film.

## Future enhancement
Validate official stills and clips scene-by-scene; attach verified links and chapter markers; test recall accuracy, task completion, and mobile accessibility with actual users.
