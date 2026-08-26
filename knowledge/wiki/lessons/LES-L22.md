# LES-L22 — type-only widening PRs need `evidence:` bullet syntax in Acceptance Evidence and a LES citation in every override token

## Aliases

- guardian blocks on empty-acceptance-evidence even with a prose evidence section
- override-without-lesson-citation blocks when no LES-Lnn pattern appears in body
- coherence nightly PR blocked by guardian formatting rules
- acceptance evidence section without evidence: bullet

## Status

validated

## Owner

AOS-SELFHEAL-005 / nightly coherence routine (laptop session)

## Evidence

- 2026-07-13 nightly coherence run: PR body had a well-reasoned `## Acceptance Evidence`
  section but no bullet line containing `evidence:` — Guardian flagged `empty-acceptance-evidence`.
  The check (`pr_guardian.py:303`) requires a list item starting with `-` or `*` that contains
  the literal string `evidence:` (case-insensitive), not just prose paragraphs.
- Same run: override tokens `PR_GUARDIAN_OVERRIDE_WEB_TESTS` and `PR_GUARDIAN_OVERRIDE_DOCS`
  were present with rationale text but no `LES-L?\d+` pattern in the body → Guardian flagged
  `override-without-lesson-citation`. The check (`pr_guardian.py:516`) only requires the pattern
  to appear anywhere in the body once any active override exists.

## Linked Decisions / Projects

- `tools/pr_guardian.py` — `check_acceptance_evidence` (line 275), `check_override_lesson_citation` (line 514)
- RFC-0004 (knowledge/wiki/rfcs/RFC-0004.md) — lesson-citation requirement for overrides
- AOS-SELFHEAL-005 — nightly coherence self-heal routine

## Content

- Event: a purely type-widening PR (no behavior change, pre-existing build failure on baseline)
  generated two Guardian BLOCKs from formatting issues, not substantive gaps.
- Rules:
  1. **`## Acceptance Evidence` must contain at least one bullet (`-` or `*`) with `evidence:` verbatim.**
     Prose paragraphs, numbered lists, or code blocks are not scanned. Write at least one line like
     `- Criterion: <thing> evidence: <command or test>` even for purely declarative checks.
  2. **Any active `PR_GUARDIAN_OVERRIDE_*` token requires a `LES-Lnn` or `LES-nnn` citation
     anywhere in the body.** The override doesn't need to be on the same line — one citation in
     the body satisfies all override tokens in that PR body.
  3. **For type-only PRs with a pre-existing build failure:** open as draft per the
     `coherence_learn.prompt.md` abort condition. Use `PR_GUARDIAN_OVERRIDE_WEB_TESTS` (type
     declarations, not behavior) and `PR_GUARDIAN_OVERRIDE_DOCS` (backend schemas are the
     source-of-truth docs). Both tokens require the lesson citation above.
