---
workstream: smoke-helm-coverage
status: in-progress
branch: claude/smoke-helm-coverage
pr: none
session: none yet — claim by putting your session URL here and pushing
updated: 2026-08-21
next: Add helm check to scripts/smoke-test.sh, then update every "7 passed, 0 failed" reference (grep first — AGENTS.md has two)
---

## Goal

Smoke test asserts 7 checks; none exercise helm. Environment ships helm
v3.21.4 but only manual checks ever validated it (helm create + install
--dry-run against live apiserver, 2026-08-21). Close the gap: smoke test
covers every tool the environment installs.

## Decisions

- Check must stay local: `helm create` scratch chart + install into cluster
  (or --dry-run against apiserver). No remote chart repos.

## Rejected

- Pulling a public chart (bitnami etc.) — egress proxy allowlist does not
  include chart repos, and adds network flake to a suite that is otherwise
  deterministic.

## Blockers

None.

## Where to look

- `scripts/smoke-test.sh` — PASS/FAIL counters, summary line at bottom.
- `AGENTS.md` — "7 passed, 0 failed" appears in Loop step 5 AND in the
  environment-scripts section; both must move to the new count.
