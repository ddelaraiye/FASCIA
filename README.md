# FASCIA — The Human Movement Lab

**Understand your body. Develop its capacity. Move better.**

FASCIA is a visual-first, voice-led interactive learning environment for connective tissue, movement, mobility, strength, recovery and physical capacity. This repository is the product and engineering source of truth for the first build.

## Agent entry point

Read in this order:

1. [Agent operating guide](AGENT_GUIDE.md)
2. [Product brief](docs/PRODUCT_BRIEF.md)
3. [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
4. [UX flows](docs/UX_FLOWS.md)
5. [Design system](docs/DESIGN_SYSTEM.md)
6. [Technical architecture](docs/TECHNICAL_ARCHITECTURE.md)
7. [Scientific and safety standard](docs/SCIENTIFIC_AND_SAFETY_STANDARD.md)
8. [Curriculum](docs/CURRICULUM.md)
9. [First vertical slice](docs/FIRST_VERTICAL_SLICE.md)
10. [Acceptance criteria](docs/ACCEPTANCE_CRITERIA.md)
11. [Delivery roadmap](docs/DELIVERY_ROADMAP.md)
12. [Decision log](docs/DECISIONS.md)

## Structured content

- `content/course.json` — course registry and learning loop
- `content/chapters/chapter-01.json` — first chapter
- `content/lessons/lesson-connected-system.json` — narrated first lesson and visual cues
- `content/checkpoints/chapter-01.json` — knowledge checks and explanations
- `content/sessions/first-connected-movement-session.json` — starter guided session
- `schemas/lesson.schema.json` — lesson manifest schema
- `research/EVIDENCE_REGISTER.md` — research leads and verification requirements
- `design/references/ASSET_BRIEF.md` — visual asset direction

## Product and engineering constraints

The first build is intentionally lightweight: responsive web, local-first progress, structured content manifests and browser media. No mandatory backend, paid API, account system, runtime AI or heavy 3D engine.

Scientific integrity and physical safety are product requirements. See the dedicated standard before creating or editing educational or exercise content.

## Execution prompts

Execution prompts are intentionally **not stored in this repository**. They will be supplied separately. This repository contains the product context, implementation constraints, content, milestones and acceptance criteria the agent needs to interpret those prompts.

## Current status

**Handoff package committed; implementation has not started.** Begin with repository inspection and M0 in [the delivery roadmap](docs/DELIVERY_ROADMAP.md). Continue through approved milestones autonomously when acceptance criteria pass; stop only for the material blockers defined in `AGENT_GUIDE.md`.
