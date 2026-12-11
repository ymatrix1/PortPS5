# PortPS5 Work Queue

> **Session handoff document.** If you are a fresh agent session: read this
> file first, then `beans prime`, then the plan doc for whichever item you
> pick up in `docs/plans/`. Beans are the source of truth; this file is the
> prioritized, session-ordered queue on top of them.

Last updated: 2026-12-11 (session: Q1 landed via desktop-worker review; PR open)
Branch: see `.pi/current-work` when set.

## Queue

| # | Bean | Title | Priority | PR policy | Status |
|---|------|-------|----------|-----------|--------|
| Q1 | `portps5-3maf` | CI: agc_recorder_tests segfault on lavapipe | critical | **OPEN 1 PR NOW** | 🔽 PR open |
| Q2 | `portps5-w1re` | M1: wire runtime telemetry call sites | high | ready, open after Q1 merges | ⬜ next |
| Q3 | `portps5-c06p` | M1: wire typed Config at startup | high | ready, open after Q2 | ⬜ |
| Q4 | `portps5-tiod` | M1: wire Recorder+HostImport into SubmitDcb | high | ready, unblocks M3 split | ⬜ |
| Q5 | `portps5-421p` | M1: GuestArena extent-tree port | normal | unblocks in-progress `pdc1` perf task | ⬜ |
| Q6 | `portps5-s1kj` lane | M0 wrap-up: `vtlf` (CMake 3.25), `sigm`, `z797` | normal | small, closeable as one PR | ⬜ |
| Q7 | `portps5-de24` | M2: input TOML bindings + XInput/DualSense matrix | high | unblocks TMNT gate 2 (`macl`) | ⬜ |
| Q8 | `portps5-8gdr` | M2: disk pipeline cache | high | unblocks TMNT gate 2 | ⬜ |

Notes on the queue:

- **PR policy for this run** (user instruction): exactly **one open PR at a
  time** (maintainer @yuriolive requires code-owner approval + linear
  history). Later queue items get finished, tested and **pushed to a branch**
  (parking lot), but `gh pr create` only for Q1 until Q1 merges or the user
  says otherwise.
- Q2–Q8 ordering is by (unblocks-how-many × priority); the beans graph was
  verified 2026-10-02: ~142 beans have no open blockers.
- `portps5-pdc1` (perf, in-progress) is blocked by Q5 (`421p`); it is not in
  this queue — someone else's WIP. Do not touch.

## Status legend

⬜ not started · 🔨 in progress · 📦 branch pushed (parked) · 🔽 PR open · ✅ merged/archived

## Handoff protocol

1. Before ending a session: update this table, the item's plan doc
   (`docs/plans/<bean>.md`, "Where we left off" section), the bean body,
   commit and push.
2. `beans prime` output + this file is enough to resume cold.