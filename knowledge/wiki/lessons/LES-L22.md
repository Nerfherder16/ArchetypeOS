# LES-L22 — nightly coherence probe surfaced frontend types thinner than backend schemas; pure type-widening PRs need override tokens for docs/web-tests but no new tests

## Aliases

- coherence probe contract-lag
- frontend type missing backend fields
- api.ts thinner than Pydantic Read schema
- AOS-SELFHEAL-005 override pattern
- PR_GUARDIAN_OVERRIDE_DOCS for type-only widening
- PR_GUARDIAN_OVERRIDE_WEB_TESTS for type-only widening

## Status

open

## Owner

Chief Architect / Orchestrator (laptop session)

## Evidence

- AOS-COHERENCE-2026-07-13: `tools/coherence_probe.py` reported `signal=true` with
  contract-lag in three types — `Repository` (1 field), `Job` (7 fields), `Connector`
  (2 fields) — all confirmed genuine domain fields (not intentional omissions).
  Backend comments explicitly label the fields as surfaced for the Control Tower audit
  (AOS-NODE-EXECUTION-001, AOS-CONNECTOR-RUNTIME-001).
- PR Guardian blocked for `missing-docs`, `web-tests-not-enforced`, and
  `empty-acceptance-evidence` on the first pass; adding override tokens with rationale
  plus a properly formatted acceptance evidence bullet (containing "evidence:") resolved
  the blocks to PASS_WITH_WARNINGS.
- The `empty-acceptance-evidence` block is triggered when the `## Acceptance Evidence`
  section exists but no bullet line contains the literal word "evidence:". The guardian
  looks for lines starting with `-` or `*` that contain "evidence:" (case-insensitive).
- Override tokens require a LES-<n> citation in the body (`LESSON_ID_PATTERN`), or
  the `override-without-lesson-citation` block fires.
- `npm run build` was already broken on `main` before these changes (TS6.0 deprecation of
  `moduleResolution=node10` in tsconfig.json). A stash-and-compare confirms zero new errors
  from the type-only additions; PR must be opened as draft with build output noted.

## Lesson

For a pure type-widening PR that closes contract-lag:
1. Acceptance Evidence bullets must contain "evidence:" literally (e.g. `- Criterion — evidence: <pointer>`).
2. Use `PR_GUARDIAN_OVERRIDE_DOCS` + `PR_GUARDIAN_OVERRIDE_WEB_TESTS` with rationale; cite this lesson.
3. If `npm run build` is broken on main before the change, open as draft; verify no new errors via stash-and-compare.
4. All override tokens must have a `LES-<n>` citation anywhere in the PR body.
