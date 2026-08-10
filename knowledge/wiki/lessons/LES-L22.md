# LES-L22 — the nightly coherence-probe PR (type-only api.ts repair) trips missing-docs + web-tests-not-enforced; override both with a lesson citation, use evidence: bullets in Acceptance Evidence

## Aliases

- coherence probe PR guardian BLOCK
- type-only api.ts repair missing-docs
- AOS-SELFHEAL-005 guardian pattern
- frontend type widening has no doc surface
- web-tests-not-enforced on a type declaration change

## Status

closed

## Owner

Chief Architect / Orchestrator (laptop session — AOS-SELFHEAL-005)

## Evidence

- AOS-COHERENCE-2026-07-13: `tools/coherence_probe.py` detected contract-lag in three frontend
  types (Connector, Job, Repository) vs their backend Pydantic schemas. The fix was a type-only
  edit to `apps/web/src/api.ts` (13 lines: 10 new field declarations, 3 inline comments).
- PR Guardian BLOCKed twice on the first body attempt: `empty-acceptance-evidence` (heading
  present but no bullet lines carrying `evidence:`) and `override-without-lesson-citation`
  (override tokens present but no `LES-<n>` id in the body).
- Root cause: a coherence probe PR changes only `apps/web/src/api.ts` (a TypeScript type
  file — no view logic, no behavior), so:
  1. `missing-docs` fires (code changed, no docs changed) because the coherence digest
     (`.archetype/coherence/<date>.md`) is gitignored and never in the diff.
  2. `web-tests-not-enforced` fires (web source changed, no e2e changed) because adding
     a field to an `export type` block has no exercisable behavior path for Playwright.

## Linked Decisions / Projects

- [[index]] — lessons registry
- [[LES-041]] — `missing-docs` / `missing-acceptance-evidence` on code-only PRs; reserve
  DOCS/ACCEPTANCE override for changes with no documentable surface
- [[LES-043]] — separate `## Acceptance Evidence` (bullets + `evidence:`) vs plain
  `Field: value` verification-metadata block; both required
- `tools/coherence_probe.py` — the AOS-SELFHEAL-005 deterministic probe
- `scripts/nightly/coherence_learn.prompt.md` — the self-heal routine
- `.archetype/coherence/2026-07-13.md` — the gitignored coherence digest (the evidence)

## Content

- Event: AOS-SELFHEAL-005's nightly coherence PR (type-only api.ts widening) tripped Guardian
  on first push: `empty-acceptance-evidence` (correct — bullets lacked the `evidence:` pointer)
  and `override-without-lesson-citation` (override tokens present, but no lesson ID in body).
  `missing-docs` and `web-tests-not-enforced` also fired on the first body (resolved by override).
- Category: guardian-catch.
- Rules for coherence-probe PRs (cite this lesson in override tokens):
  1. **`PR_GUARDIAN_OVERRIDE_DOCS LES-L22:`** — a type-only repair of an existing export type is
     a seam repair, not a new capability. The coherence digest (`.archetype/coherence/<date>.md`)
     IS the record; it is gitignored by design, so it is never in the diff. There is genuinely no
     documentable surface to add; DOCS override is the correct path (LES-041).
  2. **`PR_GUARDIAN_OVERRIDE_WEB_TESTS LES-L22:`** — adding a field to a TypeScript `export type`
     block has no exercisable code path (no component renders it, no handler fires differently).
     Playwright specs cover VIEW behavior; a type boundary cannot be tested by an e2e spec until
     a view CONSUMES the new field (that is follow-up work). WEB_TESTS override is the correct path.
  3. **`## Acceptance Evidence` needs bullet lines with the literal `evidence:` token** (LES-041,
     LES-043). A description paragraph does not satisfy the check. Use the format:
     `- <criterion description> — evidence: <command or artifact>`.
  4. **The six plain `Field: value` verification lines** (LES-043) must ALSO be in the body,
     separate from the acceptance bullets.
  5. Cite `LES-L22` in both override tokens — this is enough to satisfy
     `override-without-lesson-citation` per `tools/pr_guardian.py` `LESSON_ID_PATTERN`.
- Loop feed: consumed in AOS-COHERENCE-2026-07-13 (this change set). Future coherence-probe
  PRs should cite LES-L22 in their override tokens from the first open.
- Status: closed.
