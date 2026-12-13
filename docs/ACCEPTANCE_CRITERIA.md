# Acceptance Criteria

## Journey
- [ ] New learner understands product purpose quickly.
- [ ] Home starts Chapter 1; chapter overview shows outcomes/time.
- [ ] Lesson segments navigate and replay.
- [ ] Captions/transcript always available.
- [ ] Checkpoint gives explanatory feedback and retry.
- [ ] Session supports start, pause, resume, replay, previous, next and completion.
- [ ] Completion summarises learning and next action.

## Player
- [ ] Timer begins only when activity begins.
- [ ] Pause freezes timer; resume restores remaining time.
- [ ] No duplicate intervals on rerender.
- [ ] Refresh restores safe state.
- [ ] Navigation does not corrupt completed records.
- [ ] Exit preserves completed work.
- [ ] Audio failure does not block learning.

## Persistence
- [ ] Progress survives refresh/reopen.
- [ ] Last active segment restores safely.
- [ ] Content-version mismatch handled gracefully.
- [ ] Storage failure is communicated and app remains usable.
- [ ] No sensitive medical profile data collected.

## Accessibility/TV
- [ ] Keyboard reaches all actions; focus is visible.
- [ ] Controls have accessible names.
- [ ] Captions available; reduced motion respected.
- [ ] Colour is not sole status signal.
- [ ] Laptop and TV viewport layouts usable.
- [ ] TV flow needs no hover, mouse or drag.
- [ ] Large primary controls and readable type.

## Quality
- [ ] Unit tests cover timer, progress, content validation.
- [ ] E2E covers full vertical slice.
- [ ] Production build passes.
- [ ] No broken critical media or fake controls.
- [ ] No unsupported medical claims.
- [ ] New dependencies justified.
- [ ] Limitations documented.

## Milestone report evidence
Branch/commit; changed files; test commands and actual results; build result; screenshots/recording; laptop/TV evidence; accessibility checks; known issues/deferred work; confirmation no destructive or unapproved infrastructure changes.
