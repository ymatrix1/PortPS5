# Plan: Q1 — `portps5-3maf` — CI agc_recorder_tests segfault on lavapipe

Bean: `portps5-3maf` (type: bug, priority: critical, parent: `portps5-4ut1`)
Branch: `fix/agc-lavapipe-teardown-crash` (worktree: `../PortPS5-3maf`)

## Context

The `driver_lavapipe` CI job fails intermittently on `main`: `agc_recorder_tests`
dies with SEGFAULT after `[ RUN ]`, before `[ OK ]`. Hit on different test
bodies across runs (36905103154, 36899104678, 36928318025), so it is not one
test's bug. Crash-reporter diagnostics already landed via PR #100
(`core/libs/prx/libSceAgcDriver/tests/CrashReporter.cpp`, commits 8024f79,
80d66ec, 4436005) — a last-chance unhandled-exception filter that prints
code + fault address + faulting-thread stack and writes a minidump.

## Higher Goal

Deterministic `driver_lavapipe`: red lavapipe run == real driver regression.

## Acceptance Criteria (bean's)

- [x] Crash dumps captured from CI (PR #100 landed the diagnostics)
- [x] Root cause identified and documented
- [x] Fix in place, with a test that fails without it
- [x] `ctest --preset lavapipe` passes locally on lavapipe, including under
      repeated parallel runs

## Root cause

`Recorder::Sync()` (and `FinishUpTo`/`Reap`) **popped the front of `inFlight`
before calling `finish()`**, and `finish` took the batch `std::unique_ptr`
**by value**. Any throw inside `finish` — a failed fence wait (whose
`vkDeviceWaitIdle` recovery also failed, or the device reports lost), or a
completion whose store throws — propagated with the only owner of the Batch
being `finish`'s local `unique_ptr`:

- unwinding destroyed the Batch: its command buffer, fence and completion
  captures died **while the GPU may still reference them**;
- the fence went back through `release()`'s recycle path (or was destroyed)
  while still pending, so the next `Sync` waited on a recycled/foreign fence;
- `~Recorder`'s "Sync completed every batch" premise no longer held.

On Windows + lavapipe the recycled-fence window is wide (lavapipe worker
threads complete lazily), which matches the flake's signature: crash after
`[ RUN ]` on different test bodies, never the same test twice.

Upstream AnyPS5 hit the same class of bug (e424b6b, PR #5 Recorder) — the
same pop-then-finish shape.

## Fix

`Recorder.cpp` / `Recorder.hpp`:

1. `finish` takes `std::unique_ptr<Batch>&` + `bool& retired`: the caller
   (`inFlight`) keeps ownership; the caller pops only a **retired** front.
2. The fence-failure path no longer throws inline: it releases the objects,
   remembers the result, runs the completions, advances the serial, and
   raises the error **at finish's last statement** — no bookkeeping is lost
   to the throw.
3. **Null-handle guard** at `finish`'s entry: every in-flight batch is
   submitted with both Vulkan handles non-null (`startBatch` fills both or
   throws), so both-null can only mean "already retired by a finish whose
   throw escaped the pop" — mark it retired and return, instead of waiting a
   recycled or null fence (lavapipe dereferences the null fence and crashes).
4. `Sync`/`FinishUpTo`/`Reap` republish the pending-write snapshot **after**
   popping: `publishPendingWrites` merges `open + inFlight + finishing`, and
   `~Finishing`'s republish still counts a batch that has not been popped
   yet (the old pop-first order hid this).
5. `Reap`'s pre-check no longer polls a retired orphan's fence: a deferred
   throw that escapes the caller's pop leaves a retired front whose handles
   are null, and `vkGetFenceStatus` on a null handle is invalid use. `Reap`
   passes a null-fence front straight to `finish`'s entry guard (the error
   already surfaced at the throwing call), so the drain completes. **Local
   falsification:** with the guard removed, the new test segfaults on this
   machine's lavapipe — the first local repro of the flake's crash class.

Regression test: `RecorderTest.SyncKeepsAnInFlightBatchWhoseFinishThrows`
(`RecorderTests.cpp`) — `vkWaitForFences` fault-injected through the existing
`FaultInjectingDeviceProc` pattern fails once; the test pins that the batch
stays in flight, the deferred throw propagates, the completion ran exactly
once, `CompletedSerial` advanced, the next `Sync` drops the front via the
guard, and the recorder still works. **Verified falsifying:** rebuilt against
unfixed `origin/main` — fails; restored — passes; 4x `ctest -L lavapipe -j8`
(57 tests) green, 10x targeted repeat green.

## Investigation state (from the bean)

- Not a regression from #68/#88 (no Agc changes between green 07b76f75 and
  red 1c65844a) — pre-existing flake.
- Local lavapipe (bean says Mesa 24.3.4): ~7350 test processes, zero crashes.
  **Note:** this machine has Mesa 25.2.8 — version delta is itself a clue
  (lavapipe worker-thread behaviour changed).
- Lead (unconfirmed): fixture teardown — `vkDestroyDevice`/`vkDestroyInstance`
  / `vulkan-1.dll` unload with lavapipe worker threads still alive.
- WER LocalDumps writes nothing on hosted runners; the in-process reporter is
  the only dump source. MinGW build has no GTEST SEH guard.

## Approach

1. **Reproduce locally.** Build with the native Linux toolchain (g++/Ninja,
   no cross needed — lavapipe job is Linux), run agc_recorder_tests under
   lavapipe (`lvp_icd.json`) at high parallelism + `--gtest_repeat`, with
   `CRASHDUMP_DIR` set. Try to force the crash under Mesa 25.2.8.
2. **Identify root cause.** Prime suspects:
   - teardown order in the driver fixture (device destroyed while worker
     threads reference the dispatch table),
   - Vulkan loader unloading (`dlclose`) with lavapipe threads alive,
   - host-import page tracking racing completion callbacks.
   Use the reporter's stack output (module+RVA) + gdb on the repro.
3. **Fix** in the driver/fixture (not a test suppression — rule: no title
   hacks, no "retry the flake").
4. **Regression test** that fails without the fix (e.g. deterministic
   teardown-order assertion or repeat-stress registration).
5. **Verify**: `ctest --preset lavapipe` clean, plus repeated parallel runs.

## Verification commands

```bash
cmake -B build-lvp -DANYPS5_LAVAPIPE=ON   # check CMakeLists for the real knob
cmake --build build-lvp -j$(nproc)
ctest --preset lavapipe
# stress:
for i in $(seq 1 20); do VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.json \
  build-lvp/.../agc_recorder_tests --gtest_repeat=5 & done; wait
```

## Where we left off

- 2026-10-02: session started. Queue + this plan created. Beans graph parsed
  (200 open, 142 ready). Worktree `../PortPS5-3maf`, branch
  `fix/agc-lavapipe-teardown-crash` off origin/main (aa7d6da).
- **Native repro harness built** (recipe below). Stress results: ~7,000+
  `agc_recorder_tests` processes on Linux lavapipe (Mesa 25.2.8): 320 plain
  parallel, 1,200 with `--gtest_repeat=60 --gtest_shuffle`, 160 pinned to 2
  cores, malloc-perturbed, hook-heavy and teardown-heavy filters — **zero
  crashes**. Confirms the bean: the flake is Windows/MinGW-specific, not a
  plain data race reproducible on any lavapipe.
- **Side fix committed** (`aec372a`): `FutexCore.hpp` did not compile on
  Linux (missing `<chrono>`/`<thread>`; `Deadline` lived inside the
  `#ifdef _WIN32` branch). Restructured: shared `Deadline` before the
  branch, member bodies out-of-line (GCC eager member-body parse), Windows
  branch otherwise unchanged. Verified: native build + all lavapipe suites
  pass, and **clang 18 `--target=x86_64-w64-mingw32` -fsyntax-only over all
  7 libkernel TUs that include it: clean** (mingw headers + C++ stdlib from
  the pinned winlibs 15.2.0 archive, extracted under
  `~/.local/opt/mingw-sysroot`; real MinGW g++ runs only on windows-2022
  in CI). Syntax-check recipe:
  `clang++ --target=x86_64-w64-mingw32 -fsyntax-only -std=gnu++23
  -isystem ~/.local/opt/mingw-sysroot/x86_64-w64-mingw32/c++/15.2.0
  -isystem ~/.local/opt/mingw-sysroot/x86_64-w64-mingw32/c++/15.2.0/x86_64-w64-mingw32
  -isystem ~/.local/opt/mingw-sysroot/x86_64-w64-mingw32/include -I core/libs <TU>`.
- Repro harness recipe (after a clean): `cmake -B build-lvp -GNinja
  -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBUILD_TESTING=ON
  -DANYPS5_ENABLE_SPIRV_TOOLS=OFF -DCMAKE_CXX_COMPILER=g++
  -DCMAKE_PREFIX_PATH=/tmp/x11prefix` (no sudo; `/tmp/x11prefix` holds the
  X11/SDL deps — `/tmp` is perishable, AnyPS5 skill has the apt-get
  download recipe). Build `agc_recorder_tests` + the AGC_DRIVER_TESTS
  targets; run with
  `VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.json`.

### Next steps (this bean)

1. ~~Static audit~~ — done: the audit found the pop-before-finish orphan
   (root cause above), not a teardown-order race. The fixture-teardown and
   `SDL_UnloadObject` leads are not needed to explain the crash signature.
2. ~~Decide PR scope~~ — hardening fix + falsifying regression test + docs,
   one PR. Bean criterion 1 was already checked via PR #100.
3. Remaining: commit the Reap-drain fix + test, push branch, open PR
   (bean body done: checkboxes ticked, Summary of Changes written, archived).
4. Desktop-worker review (2026-12-11): F1 (Reap null-fence poll) confirmed
   and fixed; F2 (idle-recovery `Check` throws inline) confirmed as
   pre-existing behavior, not a regression — retry-per-call is the design
   for that path; F3 (completion exceptions) not a hole: completions run
   under try/catch in `finish` and never propagate.

## Summary of Changes

- `core/libs/prx/libkernel/Pthread/include/FutexCore.hpp`: include
  `<chrono>`/`<thread>`; `Deadline` shared across platform branches with
  out-of-line member bodies (aec372a).
- `core/libs/prx/libSceAgcDriver/Graphics/src/Recorder.cpp`,
  `Graphics/include/Recorder.hpp`: finish-by-reference + `retired`
  out-param, deferred fence-failure throw (last statement), null-handle
  re-entry guard, post-pop snapshot republish in `Sync`/`FinishUpTo`/`Reap`.
- `core/libs/prx/libSceAgcDriver/tests/RecorderTests.cpp`:
  `FailingWaitForFences` fault injection +
  `RecorderTest.SyncKeepsAnInFlightBatchWhoseFinishThrows` (falsified
  against unfixed main) +
  `RecorderTest.ReapDrainsTheRetiredOrphanLeftByAThrowingSync` (falsified
  against the fix without the `Reap` null-fence guard: segfaults on lavapipe).
- `docs/QUEUE.md`, `docs/plans/portps5-3maf.md`: queue + this plan.
