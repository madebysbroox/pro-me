# Pro-Me v2 Repo Blueprint

Pro-Me v2 should be structured as a cross-platform learning product first, and a game second. The main goal is to prove that users learn, retain, and return, without locking the architecture into Electron-only assumptions or overbuilding competitive systems before the core lesson loop works.

## v2 Direction

Build a shared learning engine and content system that powers:

- a desktop app first
- an iOS app later without rewriting business logic
- a curriculum pipeline that can be reviewed by subject matter experts
- a simulator that is clearly rule-based and educational, not a full electrical simulation

The product promise should be practical electrician training, reinforcement, and confidence-building. Avoid implying licensure, certification, or code-authority status.

## Revised Tech Strategy

Use a monorepo from day one.

```text
pro-me/
├── apps/
│   ├── desktop/
│   │   ├── src/
│   │   │   ├── main/
│   │   │   │   ├── index.ts
│   │   │   │   ├── window.ts
│   │   │   │   ├── ipc.ts
│   │   │   │   └── menu.ts
│   │   │   ├── preload/
│   │   │   │   └── index.ts
│   │   │   └── renderer/
│   │   │       ├── app/
│   │   │       │   ├── App.tsx
│   │   │       │   ├── routes.tsx
│   │   │       │   └── providers.tsx
│   │   │       ├── pages/
│   │   │       │   ├── DashboardPage.tsx
│   │   │       │   ├── LessonPage.tsx
│   │   │       │   ├── GateAssessmentPage.tsx
│   │   │       │   ├── ProgressPage.tsx
│   │   │       │   └── SettingsPage.tsx
│   │   │       ├── components/
│   │   │       │   ├── layout/
│   │   │       │   ├── lesson/
│   │   │       │   ├── simulator/
│   │   │       │   └── common/
│   │   │       ├── stores/
│   │   │       │   ├── useSessionStore.ts
│   │   │       │   └── useUiStore.ts
│   │   │       ├── hooks/
│   │   │       ├── adapters/
│   │   │       │   ├── persistence.ts
│   │   │       │   └── analytics.ts
│   │   │       ├── styles/
│   │   │       └── types/
│   │   ├── forge.config.ts
│   │   ├── vite.main.config.ts
│   │   ├── vite.renderer.config.ts
│   │   ├── vite.preload.config.ts
│   │   └── package.json
│   └── mobile/
│       ├── app/
│       ├── src/
│       └── package.json
├── packages/
│   ├── core/
│   │   ├── src/
│   │   │   ├── curriculum/
│   │   │   │   ├── progression.ts
│   │   │   │   ├── prerequisites.ts
│   │   │   │   └── selectors.ts
│   │   │   ├── lesson/
│   │   │   │   ├── engine.ts
│   │   │   │   ├── exercise-flow.ts
│   │   │   │   ├── scoring.ts
│   │   │   │   └── review-insertion.ts
│   │   │   ├── mastery/
│   │   │   │   ├── tracker.ts
│   │   │   │   ├── scheduler.ts
│   │   │   │   └── models.ts
│   │   │   ├── engagement/
│   │   │   │   ├── xp.ts
│   │   │   │   ├── streaks.ts
│   │   │   │   ├── achievements.ts
│   │   │   │   └── daily-goals.ts
│   │   │   ├── session/
│   │   │   │   ├── reducer.ts
│   │   │   │   └── events.ts
│   │   │   ├── persistence/
│   │   │   │   ├── types.ts
│   │   │   │   └── migrations.ts
│   │   │   ├── analytics/
│   │   │   │   └── events.ts
│   │   │   ├── certificates/
│   │   │   │   └── eligibility.ts
│   │   │   ├── index.ts
│   │   │   └── types.ts
│   │   ├── tests/
│   │   └── package.json
│   ├── content/
│   │   ├── src/
│   │   │   ├── schemas/
│   │   │   │   ├── zone.ts
│   │   │   │   ├── lesson.ts
│   │   │   │   ├── exercise.ts
│   │   │   │   ├── concept.ts
│   │   │   │   └── assessment.ts
│   │   │   ├── validation/
│   │   │   │   ├── validate-zone.ts
│   │   │   │   ├── validate-lesson.ts
│   │   │   │   └── lint-content.ts
│   │   │   ├── loaders/
│   │   │   │   ├── manifest.ts
│   │   │   │   └── load-curriculum.ts
│   │   │   ├── manifests/
│   │   │   │   └── curriculum-manifest.json
│   │   │   └── index.ts
│   │   ├── curriculum/
│   │   │   └── zone-1-safety-foundations/
│   │   │       ├── zone.json
│   │   │       ├── lessons/
│   │   │       ├── assessments/
│   │   │       └── assets/
│   │   ├── scripts/
│   │   │   └── validate-content.ts
│   │   └── package.json
│   ├── simulator/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── catalog.ts
│   │   │   │   └── terminals.ts
│   │   │   ├── topology/
│   │   │   │   ├── graph.ts
│   │   │   │   └── validation.ts
│   │   │   ├── scenarios/
│   │   │   │   ├── models.ts
│   │   │   │   ├── evaluator.ts
│   │   │   │   └── hints.ts
│   │   │   ├── diagnostics/
│   │   │   │   ├── tester.ts
│   │   │   │   └── fault-rules.ts
│   │   │   ├── index.ts
│   │   │   └── types.ts
│   │   ├── tests/
│   │   └── package.json
│   ├── ui/
│   │   ├── src/
│   │   │   ├── tokens/
│   │   │   ├── components/
│   │   │   └── index.ts
│   │   └── package.json
│   └── analytics/
│       ├── src/
│       │   ├── client.ts
│       │   ├── transport.ts
│       │   ├── noop.ts
│       │   └── index.ts
│       └── package.json
├── tooling/
│   ├── eslint/
│   ├── typescript/
│   └── vitest/
├── assets/
│   ├── audio/
│   ├── fonts/
│   └── images/
├── .github/
│   └── workflows/
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── README.md
```

Recommended stack:

- Desktop: Electron Forge + Vite + React + TypeScript
- Mobile later: Expo/React Native
- Styling: Tailwind on desktop, native styling on mobile
- Routing: desktop app router as needed, but avoid coupling core logic to router behavior
- State: Zustand is fine, but keep domain boundaries clean
- Persistence:
  - local-first in MVP
  - desktop can use `electron-store`
  - mobile can use platform storage later
  - wrap persistence behind a shared interface in `packages/core`
- Validation: `zod` for content schemas
- Testing: Vitest for logic, Playwright for desktop flows

## Core Product Model

Separate these concerns explicitly:

- `Curriculum`
  - zones, lessons, exercises, objectives, prerequisites, concepts
- `Mastery`
  - concept proficiency, recall strength, assessment outcomes
- `Engagement`
  - XP, streaks, badges, quests
- `Session`
  - current lesson, hints used, errors, review inserts
- `Simulation`
  - rule-based validation for circuits and diagnosis tasks

Do not let hearts or streaks determine whether a user is allowed to keep learning safety-critical content.

## Content Governance

Every content item should have:

- stable ID
- objective IDs
- concept tags
- difficulty
- source or reference metadata
- review status: `draft`, `sme_reviewed`, `published`
- version

Add a content pipeline:

1. author lesson content
2. validate schema
3. review by SME
4. publish to app bundle

For code-related material:

- avoid relying on shipping large NEC excerpts unless licensing is resolved
- emphasize concept application and citation training over reproducing copyrighted code text

## Curriculum v2

Keep the 9-zone vision, but build MVP around 1 zone only.

Initial MVP curriculum:

- Zone 1: Safety Foundations
- 4 lessons total
- 3-4 exercise types only
- 1 gate assessment
- 1 simulator workflow

Recommended first lesson set:

1. Shock hazards and exposure recognition
2. PPE and safe tool selection
3. Lockout/tagout sequence
4. Voltage tester basics and safe verification workflow

This is more coherent and easier to validate than trying to launch two zones plus arenas.

## Exercise Types for MVP

Start with only these:

- visual multiple choice
- sequence ordering
- numeric or basic short answer
- guided simulator interaction

Delay:

- match-pairs
- true or false
- image violation spotting
- open arena modes

That keeps the lesson engine tight and easier to polish.

## Mastery and Review Model

Replace the hard hearts block model with a softer system:

- wrong answers reduce lesson score and combo
- repeated misses trigger hints and extra review
- low-mastery concepts get reintroduced in later lessons and practice sessions
- hearts can remain as an engagement mechanic, but should gate bonus modes, not core learning

Track per concept:

- times seen
- times correct
- hint count
- confidence level
- last reviewed
- next review due

A lightweight spaced repetition model is enough for MVP. You do not need a sophisticated half-life regression model immediately.

## Simulator Scope

Define the simulator as:

- educational
- rule-based
- constrained
- not physically exhaustive

For MVP, support:

- placing simple components
- connecting valid terminals
- validating expected topology
- basic tester interaction
- pre-authored diagnostic scenarios

Do not attempt realistic electrical behavior across advanced systems in MVP.

## Competition and Gamification v2

Keep:

- XP
- levels
- streaks
- achievements
- daily goal

Delay:

- leagues
- fake bot leaderboards
- head-to-head
- matchmaking
- gems economy
- timed multiplayer arenas

Reason: these systems are expensive, and they do not validate whether the lesson loop actually teaches effectively.

## Revised Phases

### Phase 1: Learning Core MVP

Goal: prove the lesson loop is engaging and educational.

Build:

- desktop shell
- shared `core` and `content` packages
- app shell with dashboard and settings
- lesson engine
- 4 exercise types
- Zone 1 content only
- gate assessment
- XP, level, streak
- local persistence
- analytics events
- basic accessibility and sound settings

Success metrics:

- lesson completion rate
- retry rate
- first-session duration
- day-2 return rate
- gate pass rate
- review effectiveness

### Phase 2: Mastery and Simulator Depth

Goal: prove retention and practical reasoning.

Build:

- concept mastery tracking
- review queue or practice mode
- improved simulator workflow
- first diagnostic challenge inside curriculum
- achievements page
- progress insights for learner

Add Zone 2 only after Zone 1 performs well.

### Phase 3: Broader Content and First Challenge Mode

Goal: expand safely without exploding scope.

Build:

- Zones 2-3
- first standalone challenge mode: `Fault Finder Lite`
- certificate of completion wording for completed in-app pathways
- roadmap or progression screen refinement

Keep the certificate framed as course completion only.

### Phase 4: Platform Expansion

Goal: reuse shared logic on iOS.

Build:

- mobile shell
- shared lesson engine integration
- shared content and mastery logic
- mobile-appropriate UI and interaction model

### Phase 5: Social and Competitive Systems

Only add if retention and learning outcomes justify it.

Possible additions:

- leaderboard events
- asynchronous challenge comparisons
- leagues
- friends
- online sync

## Desktop and iOS Readiness Rules

To avoid future rewrite:

- no lesson logic inside Electron IPC handlers
- no content parsing coupled to renderer components
- no persistence assumptions in domain code
- all scoring, mastery, and review logic lives in `packages/core`
- all content typed and validated before runtime
- all analytics events defined centrally

## Suggested Package Responsibilities

`packages/core`

- lesson progression
- scoring
- mastery tracking
- review scheduling
- streak logic
- achievement triggers

`packages/content`

- schemas
- content validators
- curriculum manifests
- asset references
- content loader utilities

`packages/simulator`

- component definitions
- terminal rules
- scenario validation
- diagnostic task logic

`apps/desktop`

- Electron shell
- desktop persistence adapter
- desktop UI screens

## MVP Screens

Keep MVP to:

- Dashboard
- LessonView
- GateAssessment
- Progress or Stats
- Settings

Skip for now:

- league leaderboard
- arena lobby
- certificate page
- employment path page

## Analytics You Should Instrument Immediately

Track:

- lesson started or completed
- question answered correctly or incorrectly
- hint used
- lesson abandoned
- gate assessment pass or fail
- simulator validation failure reasons
- concept mastery changes
- streak earned or broken

Without this, you will not know what to improve.

## Concrete Package Boundaries

`apps/desktop`

- Electron shell only
- desktop persistence adapter
- desktop analytics adapter
- React screens and interaction layer
- no scoring, mastery, or curriculum logic

`packages/core`

- lesson progression
- review insertion
- mastery tracking
- XP and streak logic
- achievement triggers
- persistence contracts and migrations

`packages/content`

- schemas and validation
- curriculum manifests
- typed content loading
- authoring constraints

`packages/simulator`

- rule-based wiring and diagnostic validation
- scenario evaluation
- tester logic
- no React rendering

`packages/ui`

- optional shared tokens and primitive components only
- do not over-share platform-specific UI

`packages/analytics`

- typed event contracts
- transport abstraction
- local or no-op transport for MVP

## MVP Content Shape

Keep curriculum content file-based and typed.

```text
packages/content/curriculum/zone-1-safety-foundations/
├── zone.json
├── lessons/
│   ├── safety-hazards.json
│   ├── ppe-basics.json
│   ├── loto-sequence.json
│   └── voltage-tester-basics.json
├── assessments/
│   └── zone-1-gate.json
└── assets/
    ├── ppe-gloves.png
    └── non-contact-tester.png
```

## Suggested Core Types

In `packages/content`:

```ts
export type ReviewStatus = "draft" | "sme_reviewed" | "published";

export interface ConceptRef {
  id: string;
  weight: number;
}

export interface Lesson {
  id: string;
  zoneId: string;
  title: string;
  objectiveIds: string[];
  conceptRefs: ConceptRef[];
  difficulty: 1 | 2 | 3 | 4 | 5;
  estimatedMinutes: number;
  exerciseIds: string[];
  reviewStatus: ReviewStatus;
  version: number;
}
```

```ts
export type ExerciseType =
  | "visual_mcq"
  | "sequence_order"
  | "short_numeric"
  | "guided_simulator";
```

In `packages/core`:

```ts
export interface ConceptMastery {
  conceptId: string;
  timesSeen: number;
  timesCorrect: number;
  hintUses: number;
  confidence: number;
  lastReviewedAt: string | null;
  nextReviewAt: string | null;
}
```

```ts
export interface UserProgress {
  completedLessonIds: string[];
  unlockedZoneIds: string[];
  masteryByConcept: Record<string, ConceptMastery>;
  xp: number;
  level: number;
  streakDays: number;
  lastActiveOn: string | null;
}
```

```ts
export interface PersistenceAdapter {
  load(): Promise<UserProgress | null>;
  save(progress: UserProgress): Promise<void>;
}
```

## Renderer State Plan

Keep app state thin in the desktop renderer.

`useSessionStore.ts`

- active lesson
- current exercise index
- transient answer feedback
- simulator interaction session

`useUiStore.ts`

- modal state
- sound enabled
- reduced motion
- selected page filters

Do not mirror full domain logic into Zustand. Compute outcomes through `packages/core`.

## First Routing Map

For desktop MVP:

- `/` -> `DashboardPage`
- `/lesson/:lessonId` -> `LessonPage`
- `/assessment/:assessmentId` -> `GateAssessmentPage`
- `/progress` -> `ProgressPage`
- `/settings` -> `SettingsPage`

That is enough for MVP.

## Desktop App Responsibilities

Main process:

- create window
- register IPC handlers for persistence and app metadata
- expose safe preload bridge

Preload:

- `loadProgress()`
- `saveProgress()`
- `trackEvent()`
- `getAppVersion()`

Renderer:

- load curriculum
- render lessons
- call core engine
- save resulting progress snapshots

## Content Authoring Rules

Every lesson should include:

- `id`
- `title`
- `estimatedMinutes`
- `objectiveIds`
- `conceptRefs`
- `exerciseIds`
- `reviewStatus`
- `version`

Every exercise should include:

- `id`
- `type`
- `prompt`
- correct answer definition
- `explanation`
- `conceptRefs`
- `hint`
- optional asset refs

Every gate assessment should include:

- pass threshold
- lesson prerequisites
- concept coverage
- remediation lesson IDs

Add schema validation in CI so malformed content never ships.

## Testing Layout

`packages/core/tests`

- lesson engine flow
- scoring
- review insertion
- mastery updates
- streak calculations
- persistence migrations

`packages/content`

- schema validation
- curriculum manifest integrity
- no missing asset references

`packages/simulator/tests`

- valid or invalid topology rules
- scenario completion checks
- tester response rules

`apps/desktop`

- Playwright smoke test:
  - app launches
  - lesson starts
  - answer submission works
  - progress persists after reload

## Analytics Event Contract

Start with a small stable event set.

```ts
type AnalyticsEvent =
  | { type: "lesson_started"; lessonId: string }
  | { type: "exercise_answered"; lessonId: string; exerciseId: string; correct: boolean }
  | { type: "hint_used"; lessonId: string; exerciseId: string }
  | { type: "lesson_completed"; lessonId: string; score: number }
  | { type: "assessment_completed"; assessmentId: string; passed: boolean }
  | { type: "progress_saved" }
  | { type: "simulator_validation_failed"; scenarioId: string; reason: string };
```

This is enough to learn where users struggle.

## Initial Sprint Backlog

### Sprint 1

- create monorepo
- wire `apps/desktop`, `packages/core`, `packages/content`, `packages/simulator`
- set up TypeScript, linting, Vitest
- implement persistence adapter contract
- build dashboard and settings shell

### Sprint 2

- implement content schemas and manifest loader
- implement lesson engine and scoring
- build `LessonPage`
- support `visual_mcq` and `sequence_order`

### Sprint 3

- implement mastery tracker and review insertion
- add `short_numeric`
- create Zone 1 first two lessons
- instrument analytics events

### Sprint 4

- implement guided simulator MVP
- create voltage tester lesson
- create gate assessment
- add progress screen and persistence verification

### Sprint 5

- refine UX, sounds, accessibility settings
- add unit and smoke tests
- validate first-session end-to-end experience

## Definition of MVP Done

MVP is done when:

- a learner can complete Zone 1 on desktop
- progress persists across restarts
- concept mastery updates after each lesson
- review items are inserted for weak concepts
- one guided simulator lesson works reliably
- gate assessment unlocks zone completion
- analytics events are emitted for major flows
- content passes schema validation in CI
