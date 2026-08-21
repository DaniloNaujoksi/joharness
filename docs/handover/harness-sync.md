---
workstream: harness-sync
status: in-progress
branch: claude/harness-sync
pr: none
session: none yet — claim by putting your session URL here and pushing
updated: 2026-08-21
next: Write scripts/sync-to-consumer.sh: harness-owned path list + copy + diff summary; solve the AGENTS.md Part 2 problem first (see Blockers)
---

## Goal

joharness is canonical; consumer repos (redoct today, more later) carry
copies. Sync is manual cp right now. Build the minimal mechanism: a script or
checklist that brings a consumer current and shows what changed. Performing a
sync gets NO handover file (protocol: "When NOT to write one") — this
workstream builds the tool, syncs themselves are plain copy commits.

## Decisions

- Direction one-way: joharness to consumer. Consumer improvements land here
  first, then sync out.
- Harness-owned paths: `.claude/`, `scripts/devenv.sh`,
  `scripts/smoke-test.sh`, `docs/environment.md`, `docs/handover/README.md`,
  `docs/handover/TEMPLATE.md`, `docs/caveman.md`,
  `.github/workflows/ci.yml`. NOT `README.md` (per-repo), NOT
  `docs/handover/<workstream>.md` (live work).

## Rejected

- git submodule — `.claude/` and hooks must sit at repo root paths Claude
  Code loads from; submodule indirection breaks that.
- git subtree — works but adds merge machinery for what is a copy of ~10
  files; plain copy is inspectable in review.

## Blockers

`AGENTS.md` is half harness (Part 1 — sandbox) and half per-repo (Part 2 —
project). Blind copy clobbers a consumer's Part 2. Options: split into two
files (AGENTS.md includes both), or sync only above the `# Part 2` marker.
Decide before writing the script — this is the only real design question.

## Where to look

- `AGENTS.md` — the Part 1 / Part 2 split, marker line `# Part 2 — project`.
- `docs/handover/README.md` § "When NOT to write one" — the rule syncs rely on.
