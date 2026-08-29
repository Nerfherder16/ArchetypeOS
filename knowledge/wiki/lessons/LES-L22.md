# LES-L22 — Guardian requires `evidence:` inline in each acceptance criterion line, and lesson IDs in override tokens

## Aliases

- acceptance evidence pointer format
- override token lesson citation
- nightly coherence PR guardian format

## Status

validated

## Owner

AOS-SELFHEAL-005 / Nightly Coherence Routine

## Evidence

- Guardian BLOCK `empty-acceptance-evidence` + `override-without-lesson-citation` during AOS-COHERENCE-2026-07-13 PR preparation.
- Resolved by adding `evidence:` text to each criterion bullet and citing this lesson ID (LES-L22) in override tokens.

## Linked Decisions / Projects

- `tools/coherence_probe.py` — the probe that triggered this PR
- `.archetype/coherence/2026-07-13.md` — today's coherence digest
- `scripts/nightly/coherence_learn.prompt.md` — the learn prompt

## Content

- Event: Nightly coherence routine opened a contract-lag PR and the PR body passed Guardian's docs/acceptance overrides but was BLOCKed because (1) the `## Acceptance Evidence` bullet lines did not contain an `evidence:` substring, and (2) `PR_GUARDIAN_OVERRIDE_*` tokens must include a `LES-<n>` citation.
- Source: AOS-COHERENCE-2026-07-13 local guardian run.
- Category: guardian-catch
- Lesson: Every bullet in `## Acceptance Evidence` must contain the literal text `evidence:` (e.g. `- Criterion: X evidence: <pointer>`). Every `PR_GUARDIAN_OVERRIDE_*` line must cite a `LES-<n>` ID on the same line. The nightly coherence learn prompt should be updated to include these requirements.
