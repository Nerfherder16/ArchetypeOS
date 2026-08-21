# LES-L22 — backend schema fields added for a new capability are silently dropped at the frontend boundary; run the coherence probe before assuming the UI can see new data

## Aliases

- contract-lag: frontend type thinner than backend schema
- new backend fields invisible to the UI
- AOS-SELFHEAL-005 signal=true
- PR_GUARDIAN_OVERRIDE_WEB_TESTS on a pure type-declaration widening
- PR_GUARDIAN_OVERRIDE_DOCS when coherence digest is self-documenting evidence

## Status

validated

## Owner

Chief Architect / Orchestrator (laptop session)

## Evidence

- Nightly coherence probe (2026-08-21) found 10 fields across 3 types missing from `apps/web/src/api.ts` vs their Pydantic ReadSchema counterparts: `ConnectorRead.credential_present` / `.reachable` (AOS-CONNECTOR-RUNTIME-001), `JobRead` routing fields (AOS-NODE-EXECUTION-001: `assigned_node_id`, `required_capability`, `requires_write`, `routed_at`, `routing_explanation`, `routing_status`, `sensitivity`), `RepositoryRead.sensitivity`.
- Fields were present in the backend schema from the day each capability was added; the frontend type was never widened, so the JSON was silently dropped at the `api.ts` boundary. The UI could not surface routing decisions or decomposed connector health.
- Probe confirmed via git-stash + rebuild that the pre-existing `apps/web` build failure (tsconfig TS5107 `moduleResolution=node10` deprecation) predates the contract-lag fix and is unrelated to the type widening.

## Linked Decisions / Projects

- `apps/web/src/api.ts` — `Connector`, `Job`, `Repository` types (this PR)
- `apps/api/app/schemas.py` — `ConnectorRead` (line 693), `JobRead` (line 66), `RepositoryRead` (line 40)
- `tools/coherence_probe.py` — deterministic gate that catches this class of drift automatically
- AOS-CONNECTOR-RUNTIME-001, AOS-NODE-EXECUTION-001

## Content

- Event: three backend schemas grew new domain fields (`credential_present`, `reachable`, routing decision set, `sensitivity`) as part of capability work, but the corresponding frontend TypeScript types were never updated. The JSON fields were returned by the API but silently dropped at the type boundary — the UI literally could not access them even though the data was there.
- Rules:
  1. **When adding a field to a Read schema, add it to the frontend type in the same PR.** A schema field with no frontend type is invisible to the UI and undetectable until the coherence probe runs.
  2. **The coherence probe (`tools/coherence_probe.py`) is the canonical check.** Run it after any schema change. A `signal=true` result means the gap already exists on `main`.
  3. **A pure type-declaration widening in `api.ts` does not require e2e test changes.** TypeScript types are erased at compile time; `PR_GUARDIAN_OVERRIDE_WEB_TESTS` is the correct override with this rationale.
  4. **When the coherence digest (`.archetype/coherence/<date>.md`) is the primary evidence, `PR_GUARDIAN_OVERRIDE_DOCS` is acceptable.** The digest is self-documenting and more precise than a hand-written doc update.
  5. **A pre-existing build failure does not invalidate a type-seam closure.** Confirm with `git stash + rebuild` that the failure predates the change, document it in the PR body, and open as a draft. Fix the tsconfig separately.
