# Content Model

## Principles
Content independent of UI; stable IDs; versioned manifests; narration always has transcript/captions; each exercise has purpose, setup, instructions, dose, cues, regression/alternative and stop criteria; important claims link to evidence register.

## Entities
- Course: id, title, description, version, chapterIds.
- Chapter: id, title, summary, outcomes, estimatedMinutes, activityIds, evidenceRefs.
- Lesson: id, title, objective, segments, checkpointIds.
- Lesson segment: id, kind, narrationText, captionText, visualAsset, durationSeconds, interaction.
- Exercise: id, name, purpose, setup, instructions, dose, cues, regression, stopCriteria, equipment, evidenceRefs.
- Session: id, title, objective, estimatedMinutes, segments.
- Session segment: id, kind, exerciseId, instructionText, durationSeconds, repetitions, restSeconds, completionRule.
- Checkpoint: id, question, answers, correctAnswerId, explanation, retryAllowed.

## Validation
Unique IDs; referenced exercises/assets resolve or have fallback; transcripts/captions exist; durations positive and sensible; checkpoints have >=2 answers and valid correct ID; physical exercises include stop criteria; evidence references resolve.
