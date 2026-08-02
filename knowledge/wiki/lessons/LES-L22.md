# LES-L22 — Nightly coherence routine: Acceptance Evidence must use `evidence:` bullet format; override tokens must cite a LES-<n> id

## Aliases

- coherence-routine guardian format
- acceptance evidence bullet pointer missing
- override-without-lesson-citation in automated PR
- empty-acceptance-evidence
- AOS-SELFHEAL-005 guardian block

## Status

closed

## Owner

AOS-SELFHEAL-005

## Evidence

- PR Guardian blocked on first pass: `empty-acceptance-evidence` (evidence bullet missing) + `override-without-lesson-citation` (LES id absent from override token line)
- Self-found during the 2026-07-13 nightly coherence run

## Root Cause

The nightly routine's PR body template had prose in the Acceptance Evidence section but no bullet beginning with `- … evidence: …`; and the override tokens had rationale text but no `LES-<n>` citation pattern anywhere in the body. The guardian checks for both mechanically (see `check_acceptance_evidence` and `check_override_lesson_citation` in `tools/pr_guardian.py`).

## Fix

In the PR body:
1. `## Acceptance Evidence` must contain at least one bullet with `evidence:` in the line (e.g. `- Coherence probe reruns with signal=false — evidence: \`python3 tools/coherence_probe.py --json /tmp/coherence.json\` on the PR head`).
2. Every `PR_GUARDIAN_OVERRIDE_*` line-start directive must be accompanied somewhere in the body by a `LES-<n>` citation (e.g. `(LES-L22)`).

## Consumed by

Incorporated into the AOS-SELFHEAL-005 coherence-routine PR body template.
