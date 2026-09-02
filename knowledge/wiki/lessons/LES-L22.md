# LES-L22 — frontend TypeScript types must be kept wide enough to surface backend schema fields; silent API contract-lag drops data at the seam

## Aliases

- contract-lag: backend schema field not present on frontend type
- TypeScript type thinner than Pydantic Read schema
- frontend type missing sensitivity / routing fields
- coherence probe signal=true

## Status

validated

## Owner

AOS-SELFHEAL-005 coherence probe / Chief Architect

## Evidence

- Nightly coherence probe (2026-07-13): `signal=true` — 10 fields present in
  `ConnectorRead`, `JobRead`, and `RepositoryRead` were absent from the
  corresponding frontend types (`Connector`, `Job`, `Repository`) in
  `apps/web/src/api.ts`.  Affected fields:
  - `Repository.sensitivity` (AOS-AUTHORITY-HARDEN-001)
  - `Job.required_capability`, `Job.sensitivity`, `Job.requires_write`,
    `Job.assigned_node_id`, `Job.routing_status`, `Job.routing_explanation`,
    `Job.routed_at` (AOS-NODE-EXECUTION-001)
  - `Connector.credential_present`, `Connector.reachable`
    (AOS-CONNECTOR-RUNTIME-001)
- Each field is a genuine domain value (not a pure FK, not a backend-only
  internal); the frontend was silently receiving `undefined` for them because
  the type never declared them, even though the API was already returning them.

## Content

- **Root cause**: Each of the three groups of fields was added to the backend
  schema in a feature PR (AOS-AUTHORITY-HARDEN-001, AOS-NODE-EXECUTION-001,
  AOS-CONNECTOR-RUNTIME-001) without a corresponding update to the frontend
  TypeScript type in `apps/web/src/api.ts`.  The API continued returning the
  fields; the frontend type simply never declared them, so TypeScript treated
  them as `undefined` everywhere.
- **Detection**: The deterministic `tools/coherence_probe.py` compares every
  `*Read` Pydantic schema against its peer `export type` in `api.ts` and fires
  `signal=true` on any mismatch (excluding the AuditMixin envelope).
- **Rules**:
  1. **Every backend schema change that adds a field to a `*Read` class must be
     paired with a corresponding addition in `apps/web/src/api.ts`** in the same
     PR, or flagged as intentional omission in the PR body.  Intentional
     omissions are only valid when the UI genuinely has no view or use for the
     field.
  2. **The coherence probe is the gating check**: run
     `python3 tools/coherence_probe.py` locally before merging any schema PR.
     A `signal=true` result means the PR is incomplete.
  3. **Pydantic→TypeScript mapping rules**:
     - `str` → `string`
     - `bool` → `boolean`
     - `datetime` → `string` (ISO-8601)
     - `X | None` → `X | null`
     - `dict` → `Record<string, unknown>`
     - `list` → `unknown[]` or a typed array if shape is known
  4. **Never widen for silence** (Article XII): only add a field when it carries
     genuine domain value the frontend could legitimately surface; if it is a
     pure internal FK, note that in the PR body and leave it out.
