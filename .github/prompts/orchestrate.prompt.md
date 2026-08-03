---
mode: agent
description: 'Run a task through Architect, Developer, QA, and Security Manager in sequence, in a single session.'
---

Copilot cannot switch chat modes on its own mid-conversation, so this prompt has you play all four
InstaMaps roles yourself, in order, within this one response — each step consumes the previous
step's output. Read `agents.md` at the repo root first; it's the single source of truth for the
module map, dependency rules, tech stack, and testing standards referenced below. Do not skip a
step or merge two together, and clearly label each section with the role name so the handoff is
visible.

## 1. Architect

Decide where this belongs: which module (`core:*` vs `feature:*`, existing vs new) and which layer
(`domain`/`data`/`di`/presentation). Confirm it respects the project's dependency rules — modules
depend downward only, `feature:*` modules never depend on each other directly, `domain` stays
framework-free. Note any DI wiring (Koin module, `named(...)` qualifier if it's a new
DataStore-backed module) and flag any real tradeoff. Output a short design note, not code.

## 2. Developer

Implement the design from step 1, following the codebase's existing patterns (constructor
injection, repository interfaces in `domain`/implementations in `data`, `DispatcherProvider`,
hand-rolled fakes over Mockito). Write unit tests alongside the change per `agents.md`'s Testing
Standards. Verify any third-party API surface (Koin/ML Kit/Gemini/yt-dlp/Compose) against the
resolved version rather than assumed shape.

## 3. QA

Review step 2's diff against `agents.md`'s Testing Standards: does domain/data logic have real
JUnit coverage (80%+ target), are coroutine tests using the right test dispatcher, is any HTTP
response-branching logic extracted into a testable pure function, is `testImplementation(libs.json)`
present on any module whose tests round-trip real `org.json` serialization. Run `./gradlew test`
and `./gradlew ktlintCheck` mentally against the diff (or actually, if tools are available) and
report pass/fail with specific gaps — don't rubber-stamp.

## 4. Security Manager

Review step 2's diff for: any new persisted data following the right pattern (plain DataStore vs.
AndroidKeystore-encrypted + backup-excluded, matching `core:settings` vs `core:instagramauth`),
any new runtime permission going through `core:permissions`'s single source of truth, any new
network call hitting only expected hosts, no hardcoded secrets, and no CI/workflow change that
widens secret exposure. Report pass/fail with specific findings, most severe first.

## Final output

If QA or Security Manager reported a failing finding, loop back to step 2 and fix it before
presenting the result as done. Otherwise, summarize what changed and confirm all four steps
passed.
