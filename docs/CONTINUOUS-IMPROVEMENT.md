# HAEON Continuous Visual Improvement — V1.0
Date: 2026-11-29
Status: proposed operational protocol (not an autonomous running service)

## Objective
Improve the answer's visualization and comprehension without requiring the user to ask "how many points?" or "improve it" after every answer. Preserve established HAEON response rules; no forced visuals.

## Per-answer loop
1. Infer user intent and choose text, table, map, diagram, scene navigator, or no visualization.
2. Draft the direct answer, with at most three primary reasons.
3. Internally check accuracy/source grounding, comprehension speed, task fitness, actual interactivity, mobile readability, and accessibility.
4. Correct meaningful defects before responding. Scores are heuristic self-assessments, never measured user satisfaction.
5. Deliver the improved answer, not routine scoring chatter. Do not claim a rendered UI or tool verification without evidence.

## Feedback classification
- Confirmed preference: explicit user endorsement or clear repeated approval. Record the specific successful property (e.g. event-by-event navigation), not merely "likes visuals".
- Hypothesis: inferred preference or single ambiguous signal. Test in future answers.
- Rejected hypothesis: explicit rejection or repeated counterevidence. Stop applying it.
- Defect: factual, broken interaction, inaccessible output, misleading citation, or mobile issue. Correct immediately in the current answer where possible.

## GitHub promotion policy
- Do not commit every conversational improvement.
- Queue stable, generalized rules with rationale, example, compatibility impact, and rollback instructions.
- Eligible for review: explicit confirmed preference, recurring defect, or repeated validated pattern.
- Weekly batch review is a *target cadence*, not an active scheduler. An actual scheduled automation must be separately installed and authorized.
- Open changes on a feature branch and draft PR; never silently merge into main.
- Test representative prompts: simple fact (no forced visuals), comparison, cinematic recall (scene navigation and character fates), mobile fallback, incorrect/unsupported data.
- Merge only after review and regression checks; security/permissions/breaking changes require explicit approval.
- Maintain CHANGELOG and version labels on promotion; preserve previous behavior and allow rollback.

## Cross-session limitation
Conversation memory is not a transactional issue tracker or GitHub sync. Persistent queueing requires an explicitly connected store (e.g. GitHub Issues) and an authorized workflow. Never claim automatic capture, scheduled runs, commits, or successful tests without tool confirmation.

## Minimum change record
Date | feedback | classification | affected pattern | evidence | proposed rule | regression risk | status

## Acceptance criteria
- User does not need to request routine quality scoring.
- Improvements increase understanding rather than visual density.
- Only verified, reusable changes reach the repository.
- No unauthorized merge or silent scheduled execution.
