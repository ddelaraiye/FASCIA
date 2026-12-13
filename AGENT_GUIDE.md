# Agent Guide — FASCIA

This repository is the source of truth for the product handoff. The execution prompt will be supplied separately.

## Authority
Follow this precedence: product/safety principles → product requirements and acceptance criteria → UX and architecture → curriculum/content manifests → reversible implementation judgement. Record material conflicts in docs/DECISIONS.md; do not silently weaken requirements.

## Operating protocol
1. Inspect repository, branch, working tree, runtime, package manager, current app and deployment setup before changes.
2. Preserve all existing work. Never overwrite uncommitted changes.
3. Work autonomously through the approved roadmap. Do not stop for routine implementation choices where a safe, reversible choice exists.
4. Prefer existing dependencies and browser-native capabilities. Explain every material new dependency.
5. Keep content separate from UI components.
6. Build complete vertical slices, not disconnected mock screens.
7. Run tests/build and report actual evidence. Never claim checks passed without running them.
8. Keep captions/transcripts available, keyboard navigation functional, reduced-motion respected and TV focus obvious.
9. Keep scientific claims appropriately qualified and linked to research.
10. No paid APIs, backend, accounts, analytics SDK, Kubernetes, microservices or runtime AI unless a concrete requirement makes one unavoidable and the trade-off is documented.

## Safety and change boundaries
Never run destructive commands, force-push, rewrite history, delete user data, change machine-wide settings, expose secrets or install system-wide dependencies. Do not migrate data or introduce paid services without explicit approval. If blocked by a material conflict, continue independent non-destructive work and ask one precise decision question.

## Git discipline
Use a feature branch, coherent commits, and a PR when supported by the workflow. Do not merge without explicit authorisation. Keep secrets and generated build output out of source control.

## Definition of done
Acceptance criteria met; relevant unit and end-to-end checks run; production build succeeds; keyboard/responsive behaviour checked; no fake controls in completed flows; docs/content updated; report includes branch/commit, changed files, commands/results, screenshots or recording, limitations and next task.

## Non-negotiables
FASCIA is education and general movement practice, not diagnosis or treatment. Do not claim foam rolling breaks adhesions or permanently releases fascia. Label myofascial meridian chains as proposed models, not settled universal anatomy. Distinguish mobility, flexibility, strength, motor control, conditioning and tissue adaptation. Never encourage pushing through sharp pain, numbness, dizziness or unusual symptoms. Voice guidance must have captions. TV use must not require a mouse or tiny targets.
