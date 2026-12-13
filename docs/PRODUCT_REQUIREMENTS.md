# Product Requirements

## MVP screens
1. Home/Continue: product promise, continue action, first chapter entry, concise progress.
2. Chapter overview: purpose, outcomes, estimated duration, activity sequence.
3. Lesson: narrated segment, visual region, captions/transcript, back/next/replay.
4. Knowledge checkpoint: one question at a time, explanatory feedback, retry.
5. Guided session player: demonstration, exercise name, spoken instruction/captions, timer/reps, cues, pause/resume/replay/previous/next/exit, rest and transition states.
6. Completion/progress: summary, completed activities, next action, retained progress.

## Required behaviours
- Start and resume the journey.
- Persist completed segments and last safe position locally.
- Timer pauses accurately and never restarts unexpectedly.
- Navigation never marks unfinished activities complete.
- Audio can be muted; captions remain available; app remains usable without sound.
- Keyboard navigation covers every control.
- TV layout has readable type, large targets and directional focus.
- Respect reduced motion.
- Exit safely without losing completed work.

## Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Start Chapter 1 from home | Must |
| FR-02 | Navigate lesson segments | Must |
| FR-03 | Captions/transcript for spoken content | Must |
| FR-04 | Checkpoint feedback and retry | Must |
| FR-05 | Start guided session | Must |
| FR-06 | Pause/resume/replay/skip/back | Must |
| FR-07 | Timer correct through pause/resume | Must |
| FR-08 | Progress persists after refresh | Must |
| FR-09 | Laptop and TV-browser layouts | Must |
| FR-10 | Keyboard-only journey | Must |
| FR-11 | Reduced-motion support | Must |
| FR-12 | Data-driven content manifests | Must |
| FR-13 | Complete journey without audio | Should |
| FR-14 | Safe session exit and recovery | Must |

## Non-functional
Fast initial load; minimal dependencies; no backend requirement; no sensitive health data; accessible contrast/focus/semantics/captions; responsive laptop-to-TV layout; storage fallback; clear errors and no silent data loss.

## Explicitly out of scope
Accounts/cloud sync, payments, social/messaging/live rooms, AI form assessment, diagnosis/treatment, native mobile/TV apps, auto-YouTube publishing, runtime AI media, real-time 3D engine, complex CMS.
