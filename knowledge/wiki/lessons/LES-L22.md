# LES-L22 — PR Guardian override tokens must cite a lesson ID (LES-<n>); type-only contract-lag PRs need DOCS, ACCEPTANCE, and WEB_TESTS overrides with a lesson citation

## Aliases

- override-without-lesson-citation BLOCK on coherence PR
- type widening PR blocked by PR Guardian override format
- api.ts contract-lag fix needs Guardian override rationale

## Status

open

## Owner

Chief Architect / Orchestrator (laptop session)

## Evidence

- Nightly coherence run 2026-08-18: `tools/pr_guardian.py` BLOCKed with `override-without-lesson-citation` when override tokens were added without citing a LES-<n> per RFC-0004.
- The three blocked checks (`missing-docs`, `missing-acceptance-evidence`, `web-tests-not-enforced`) are routine for a type-only widening of `apps/web/src/api.ts` — no new behavior, no views, no tests needed.

## Linked Decisions / Projects

- `apps/web/src/api.ts` — the frontend contract boundary type file
- `tools/pr_guardian.py` — the PR Guardian tool
- `scripts/nightly/coherence_learn.prompt.md` — the coherence routine prompt
- RFC-0004 (`docs/rfc/RFC-0004-Learning-Feedback-Loop.md`)

## Content

- Event: the nightly coherence routine opened a PR widening `Repository`, `Job`, and `Connector` TypeScript types to match their backend Pydantic `*Read` schemas. PR Guardian BLOCKed on `missing-docs`, `missing-acceptance-evidence`, and `web-tests-not-enforced`. Adding override tokens without citing a lesson ID caused a second BLOCK (`override-without-lesson-citation`).
- Rules:
  1. **Every `PR_GUARDIAN_OVERRIDE_*` token must cite `LES-<n>`** per RFC-0004. Create the lesson first (same change set), then cite it.
  2. **Type-only contract-lag PRs are routine overrides for all three checks.** The pattern is: no docs needed (the coherence digest is the documentation), no Playwright tests needed (type shape is untestable at e2e level), and acceptance evidence lives in the `## Acceptance Evidence` section.
  3. **The coherence routine's commit-and-PR sequence must include the lesson file** in the same commit or a preceding commit on the branch, so the citation is resolvable at Guardian time.
