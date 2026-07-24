# LES-L22 — The conflict-digest harvester's rerere read is unbounded, so it re-reports the same resolved conflicts as "recurring" forever

## Aliases

- stale rerere cache looks like recurring conflict
- conflict digest false recurrence
- unbounded rr-cache harvest
- d9d1177e keeps showing up

## Status

validated

## Owner

Chief Architect / Orchestrator (laptop session)

## Evidence

- Five conflict digests (`.archetype/conflicts/2026-07-08.md`, `2026-07-10.md`, `2026-07-11.md`, `2026-07-12.md`, `2026-07-13.md`) all list the identical rerere conflict ids `07508cfb`, `133417e7` (from 07-10 on), `d9d1177e` under "Conflicts (git rerere)" — verbatim, same hunk previews, every single day.
- `.git/rr-cache/*/preimage` and `postimage` mtimes show none of the three entries has been touched since creation: `07508cfb5e2…` (2026-07-07 18:54-18:56), `d9d1177e7cf…` (2026-07-07 08:01-08:02), `133417e7de7…` (2026-07-09 16:26-16:28). No new conflict activity occurred on any of them after 2026-07-09, yet they appear as "recorded conflicts" through 2026-07-13 (5+ days later).
- `tools/conflict_digest.py`'s `harvest_rerere()` (`for entry in sorted(rr_cache_dir.iterdir())`) reads every entry under `.git/rr-cache/` unconditionally on every run — no mtime filter, no last-run high-water mark, no `git rerere gc`. Contrast with `parse_reflog()`/`_git_reflog()`, which IS windowed (`--since midnight` by default, wired from `scripts/nightly/conflict_learn.sh`). Only the friction (reflog) half of the digest is actually "today's"; the conflict (rerere) half is the full accumulated cache, every night.
- The `d9d1177e` entry is the `docs/CAPABILITY_MAP.md` Purpose-section conflict that [[LES-L07]] already diagnosed and fixed: `.gitattributes` got `docs/CAPABILITY_MAP.md merge=union` on 2026-07-08 (commit `15693b2`, "AOS-SELFHEAL-CAPMAP"), and the file was later fragment-split entirely (`AOS-DOCS-CAPMAP-SPLIT`, cited in LES-L07's own closing note). The real problem stopped recurring on 2026-07-08. The digest kept "recording" it anyway through 2026-07-13 solely because the rerere cache entry was never cleared and the harvester never checks whether it's stale.

## Linked Decisions / Projects

- [[index]] — lessons registry
- [[LES-L07]] — the CAPABILITY_MAP.md conflict this stale entry is a leftover of; already closed/fixed, but the digest's unbounded read makes it look like it's still happening
- [[LES-026]] — the union merge driver LES-L07 extended to CAPABILITY_MAP.md
- `tools/conflict_digest.py` — `harvest_rerere()` (unbounded), `parse_reflog()`/`_git_reflog()` (correctly windowed by `--since`)
- `scripts/nightly/conflict_learn.sh` — the nightly runner that invokes the harvester and then a distiller session against its output

## Content

- Event: the nightly conflict self-learn digest has reported the same three rerere conflict ids as "recorded conflicts" every day from 2026-07-08 through 2026-07-13, even though `.git/rr-cache` mtimes show none of them has had any activity since 2026-07-09. One of the three (`d9d1177e`, the CAPABILITY_MAP.md hunk) corresponds to an issue ([[LES-L07]]) that was diagnosed and mechanically fixed on 2026-07-08. The apparent 5-day "recurrence" is not real merge friction — it is the harvester re-listing its entire persistent rerere cache on every run.
- Source: this conflict self-learn session (2026-07-24), cross-referencing `.archetype/conflicts/*.md` (5 days), `.git/rr-cache/*` mtimes, and `git log --follow -- .gitattributes`.
- Category: self-found-defect.
- Lesson: **a "recurring across days" signal built on a persistent, never-cleared cache (git rerere, or anything similarly unbounded) is not evidence of real recurrence unless the harvester also windows or ages out that cache.** `harvest_rerere()` has no time filter and no `git rerere gc` call, so a conflict resolved once in the past reappears in every subsequent digest forever, manufacturing false "same file keeps conflicting" signal. A future distiller session must not trust day-over-day repetition in the "Conflicts (git rerere)" section at face value — check the actual `.git/rr-cache/<id>/preimage`+`postimage` mtimes (or `git log` for the underlying file) before treating a repeated id as a live pattern, or it risks re-opening a fix that already shipped.
- Loop feed: mechanical follow-up (NOT implemented in this lessons-only PR) — window `harvest_rerere()` the same way `parse_reflog()` already is (only report rr-cache entries whose `postimage`/`preimage` mtime falls inside the digest's `--since` window, or track a last-run high-water mark), and/or schedule a periodic `git rerere gc` so resolved entries age out per git's own `gc.rerereresolved`/`gc.rerereunresolved` defaults. Track as a follow-up ticket against `tools/conflict_digest.py`.
- Status: open — pending the `harvest_rerere()` windowing fix described above.
