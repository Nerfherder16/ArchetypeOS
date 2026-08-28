# LES-L22 — PR Guardian override tokens require a lesson citation; pre-existing build failures must be documented separately from the change under review

## Aliases

- PR_GUARDIAN_OVERRIDE without LES citation → BLOCK
- contract-coherence PR blocked by pre-existing TS deprecation, not by the type widening
- ignoreDeprecations tsconfig change surfaced latent react-types failures
- automated coherence PR format: accept-evidence + override tokens + lesson cite

## Status

validated

## Owner

Nightly coherence probe (AOS-SELFHEAL-005)

## Evidence

- 2026-08-28 nightly coherence run: probe found signal=true for three types (Repository, Job, Connector). Type widening in apps/web/src/api.ts was correct. PR Guardian BLOCKed on: (1) missing-verification-metadata (markdown headers vs plain Field: value lines), (2) missing-acceptance-evidence, (3) override tokens without LES citation.
- Pre-existing `TS5107` deprecation (`moduleResolution=node10`) in `apps/web/tsconfig.json` blocked `npm run build` on both main and the PR branch identically. Attempting to silence it with `"ignoreDeprecations": "6.0"` surfaced latent react-types failures, making the build much worse. The correct resolution is to NOT touch the tsconfig in a contract-coherence PR — document the pre-existing failure and open the PR as-is.

## Linked Decisions / Projects

- `apps/web/src/api.ts` — widened Repository, Job, Connector types (2026-08-28 coherence PR)
- `apps/web/tsconfig.json` — pre-existing TS5107 (do not change in coherence PRs)
- `tools/pr_guardian.py` — enforces lesson citations on override tokens (RFC-0004)

## Content

- Rule 1: **PR Guardian override tokens (`PR_GUARDIAN_OVERRIDE_*`) MUST cite a lesson ID (`LES-<n>`) per RFC-0004.** A naked override with rationale-only is insufficient — Guardian will BLOCK. Always write or find a relevant lesson first, then cite its ID inline with the override token.
- Rule 2: **Verification metadata must be plain `Field: value` lines, not markdown headers (`###`) or bold/bullet wrappers.** Guardian's parser is line-oriented and strict.
- Rule 3: **A pre-existing build failure that is identical on both main and the PR branch is NOT caused by the PR.** Document it in the PR body's "Build note" section; do NOT attempt to fix it inline (tsconfig changes in a contract-coherence PR can unlock cascading latent failures). Open the coherence PR as a draft if the pre-existing failure blocks the `npm run build` gate.
- Rule 4: **Automated coherence PRs must include an `## Acceptance Evidence` section** even when the only meaningful test is the compiler. Map each acceptance criterion to the coherence probe or TS compiler output.
