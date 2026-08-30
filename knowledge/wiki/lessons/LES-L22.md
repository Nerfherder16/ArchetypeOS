# LES-L22 — PR Guardian override tokens require a `LES-<n>` citation; Acceptance Evidence lines require `evidence:` pointers

## Aliases

- override-without-lesson-citation block
- empty-acceptance-evidence block
- coherence PR guardian requirements
- PR_GUARDIAN_OVERRIDE needs lesson id

## Status

open

## Owner

Chief Architect / Orchestrator (laptop session)

## Evidence

- AOS-SELFHEAL-005 nightly coherence run (2026-08-30): first Guardian pass on a pure type-widening PR returned two BLOCKs:
  1. `override-without-lesson-citation` — `PR_GUARDIAN_OVERRIDE_*` tokens are only valid if the override token text includes a `LES-<n>` citation (per RFC-0004).
  2. `empty-acceptance-evidence` — the `## Acceptance Evidence` section existed but criterion lines lacked an `evidence:` pointer to a test, command, or CI job.
- Both are Guardian rules designed to prevent rote overrides and to tie acceptance criteria to verifiable artifacts.

## Linked Decisions / Projects

- `tools/pr_guardian.py` — enforces both rules
- RFC-0004 — lesson recording and override citation contract
- `knowledge/wiki/lessons/index.md`

## Content

- Event: a contract-coherence PR (type widening only) was BLOCKED by Guardian for missing lesson citations on override tokens and missing `evidence:` pointers in the Acceptance Evidence section.
- Rules for all future coherence/self-learn PRs:
  1. **Override tokens must cite a lesson ID.** Write `PR_GUARDIAN_OVERRIDE_<RULE>: <rationale> (LES-L<n>)` — the citation can be to a lesson that documents why the rule legitimately doesn't apply to this change class.
  2. **Acceptance Evidence lines must include `evidence:` pointers.** Each criterion must follow the format: `- <criterion> — evidence: <command/test/job/artifact>`. A prose description without a verifiable pointer is rejected.
  3. **Record this lesson in the same change set.** RFC-0004 requires the lesson be written before the PR that triggered the block is pushed, so the override citation is valid at Guardian time.
- Status: open — cite `LES-L22` in coherence PR overrides going forward.
