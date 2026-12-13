# Technical Architecture — Lightweight First Build

## Objective
Prove the learning experience with the smallest maintainable web app. Reuse an existing suitable stack if present.

## Recommended stack
React + TypeScript + Vite; plain CSS/design tokens; JSON or typed TS content manifests; browser-native audio/video/image; IndexedDB for structured progress (localStorage for small preferences); Vitest; Playwright; GitHub; static frontend deployment such as Vercel if needed.

## Avoid in MVP
Backend/hosted DB, authentication, Kubernetes, microservices, GraphQL, state framework without demonstrated need, Three.js/real-time 3D, runtime AI APIs, analytics SDKs, heavy animation packages, paid APIs.

## Suggested modules
```
src/
  app/
  components/{layout,learning,media,player,progress}/
  features/{home,chapter,lesson,checkpoint,session}/
  content/{registry,chapters,sessions}/
  services/{audio,persistence,progress}/
  styles/
  types/
```
Keep actual structure proportionate; no empty abstractions just to match diagram.

## Content-driven rendering
Lesson and session content must be versioned manifests separate from screen components. See CONTENT_MODEL.md and content files.

## Session state machine
Explicit states: intro, instruction, active, rest, transition, paused, completed. Persist session ID, content version, segment ID, state, elapsed/remaining time where relevant, completed segment IDs and timestamp.
Timer uses timestamp/elapsed-time calculations, not a naive decrementing counter. Pause freezes; resume continues; rerenders never create duplicate timers; reload does not silently restart; completion is explicit.

## Persistence interface
Provide small methods such as loadProgress, saveProgress, loadSessionState, saveSessionState. Reset requires confirmation. Fallback gracefully if browser storage is unavailable. Do not store diagnoses, symptoms, body measurements or sensitive health information.

## Media
Asset URLs and transcripts/captions live in manifests. Missing audio must not block transcript or visual. Compress and lazy-load. No autoplay with sound. Keep narration provider-independent; no runtime generation.

## Testing
Unit: content validation, progress transitions, checkpoint feedback, timer pause/resume, persistence recovery.
E2E: first visit → course → lesson → checkpoint → session pause/resume → completion → refresh verifies progress.
Accessibility: keyboard-only, visible focus, captions, reduced motion, laptop and large-screen viewport checks.

## Deployment
Static frontend is sufficient. No server functions unless a concrete feature needs them. Never commit secrets.
