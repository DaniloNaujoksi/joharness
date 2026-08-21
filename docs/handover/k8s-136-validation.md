---
workstream: k8s-136-validation
status: in-progress
branch: claude/k8s-136-validation
pr: none
session: none yet — claim by putting your session URL here and pushing
updated: 2026-08-21
next: K3S_IMAGE=rancher/k3s:v1.36.3-k3s1 scripts/devenv.sh cluster-up, then full scripts/smoke-test.sh; record verdict in docs/environment.md constraint 2
---

## Goal

Pin is v1.35.7 (cgroup v1 maintenance mode there). v1.36.3-k3s1 was measured
(2026-08-21) to start and go Ready on this cgroup v1 host with the
failCgroupV1 drop-in — but only node Ready was checked, not pod creation, not
the full smoke suite. Decide: bump to v1.36 or document staying, with
evidence either way.

## Decisions

- v1.35 pinned meanwhile: last minor where cgroup v1 is maintenance mode, not
  merely tolerated.
- Bump needs matching kubectl (skew ±1 minor) — check dl.k8s.io stable-1.36.txt.

## Rejected

- `--kubelet-arg=fail-cgroup-v1=false` — flag does not exist, kubelet dies
  "unknown flag". failCgroupV1 is config-file only; the drop-in in
  render_kubelet_dropin is the working mechanism.
- v1.35+ without the drop-in — kubelet exits at startup; k3d shows it as an
  opaque 4-minute timeout then rolls the cluster back. Real error only in
  `docker logs` of the server node while it is still up.

## Blockers

None. (If v1.36 smoke fails: that IS the result — record it, keep v1.35.)

## Where to look

- `scripts/devenv.sh` — K3S_IMAGE/KUBECTL_VERSION pins, render_kubelet_dropin.
- `docs/environment.md` — constraint 2 has the current measured state; update
  it, do not append a second story.
