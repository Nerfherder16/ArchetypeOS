# LES-L22 — PR Guardian override tokens require a lesson citation; pure type-declaration widening needs docs/acceptance/web-tests overrides with explicit rationale; pre-existing build failures must be confirmed pre-existing before opening a draft PR

## Aliases

- override-without-lesson-citation in coherence self-heal PR
- PR_GUARDIAN_OVERRIDE_WEB_TESTS / OVERRIDE_DOCS / OVERRIDE_ACCEPTANCE for api.ts type-only change
- pre-existing tsconfig TS5107 deprecation blocks npm run build
- contract-lag: frontend type thinner than backend Pydantic Read schema

## Status

open

## Owner

Laptop session / AOS-SELFHEAL-005 coherence routine

## Evidence

- AOS-SELFHEAL-005 nightly run 2026-08-08: `coherence_probe.py` reported `signal=true` with 10 missing fields across 3 types (ConnectorRead: `credential_present`/`reachable`; JobRead: 7 routing fields; RepositoryRead: `sensitivity`).
- PR Guardian BLOCKed on `web-tests-not-enforced`, `missing-docs`, `missing-acceptance-evidence` on a pure type-widening diff (api.ts only).
- Adding `PR_GUARDIAN_OVERRIDE_*` tokens without citing `LES-<n>` triggered a second BLOCK (`override-without-lesson-citation`).
- `npm run build` exited with code 2 (TS5107 `moduleResolution=node10` deprecation) pre-existing on `main` before any change — confirmed by stash+build test.

## Linked Decisions / Projects

- `apps/web/src/api.ts` — the widened frontend types
- `apps/api/app/schemas.py` — the backend Pydantic Read schemas
- `tools/pr_guardian.py` — the override-without-lesson-citation check
- AOS-CONNECTOR-RUNTIME-001, AOS-NODE-EXECUTION-001
- [[LES-L08]] — naming the literal `PR_GUARDIAN_OVERRIDE_` prefix in a body trips Guardian even in prose; keep the literal in committed skills/docs, not PR bodies of PRs that lack the lesson

## Content

- Event: the nightly coherence routine opened a PR for a pure api.ts type-widening (no logic, no component, no route change) and encountered three Guardian gates it needed to override (web-tests, docs, acceptance) plus a second gate when those overrides lacked a lesson citation.
- Rules:
  1. **Always write the lesson first, before the PR body.** The `override-without-lesson-citation` gate fires on any `PR_GUARDIAN_OVERRIDE_` token not co-located with a `LES-` id; the lesson + index row must be committed in the same change set as the override tokens.
  2. **For a pure type-declaration PR (api.ts `export type` additions only):** the three standard overrides are expected and appropriate — web-tests (no runtime behavior to exercise), docs (the coherence digest IS the doc), acceptance (the probe re-running `signal=false` post-merge is the gate). Pre-stage their rationale in the PR body before the first Guardian run to avoid the two-round BLOCK cycle.
  3. **Confirm a build failure is pre-existing before opening a draft PR.** Use `git stash && npm run build && git stash pop` — if the stashed build also fails, the failure predates the change and the PR should note it explicitly (not open as draft for a bug the PR did not cause). If the build WAS clean before your change, that is a real regression → draft.
  4. **Contract-lag classification rule:** a missing field is real contract-lag if it carries domain state the UI could legitimately consume (health decomposition, routing audit, sensitivity classification). It is an intentional omission if it is a pure FK the UI already has from context, or a field with no view and no foreseeable consumer. The AuditMixin envelope is excluded by the probe.
