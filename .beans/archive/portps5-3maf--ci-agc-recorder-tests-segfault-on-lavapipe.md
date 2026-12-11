---
# portps5-3maf
title: 'CI: agc_recorder_tests segfault on lavapipe'
status: completed
type: bug
priority: critical
created_at: 2026-10-01T19:00:00Z
updated_at: 2026-10-02T00:00:00Z
parent: portps5-4ut1
---



## Context

The `driver_lavapipe` job fails on `main` at 1c65844a (run 36905103154): `RecorderTest.SubmitMakesDeviceWritesVisibleToTheHost` (agc_recorder_tests) dies with SEGFAULT after `[ RUN ]` and before `[ OK ]`; the run at 07b76f75 passed and the gdb rerun with `--gtest_repeat=150` passed. Run 36899104678 hit the same signature on three other tests of the same executable (`HostImportTest.UntrackedOrReadOnlyPagesFallBackToStaging`, `RecorderTest.SyncThroughIgnoresUnwrittenRanges`, `RecorderTest.SyncFromInsideACompletionDoesNotWaitForLaterBatches`), so the crash is not specific to one test body. Blocked by: none.

## Higher Goal

A deterministic driver_lavapipe job: a red lavapipe run means a real driver regression.

## Acceptance Criteria

- [x] Crash dumps captured from CI (diagnostics landed in the first PR)
- [x] Root cause identified and documented
- [x] Fix in place, with a test that fails without it
- [x] `ctest --preset lavapipe` passes locally on lavapipe, including under repeated parallel runs

## Out of Scope

Lavapipe performance; other driver suites.

## Investigation so far

- No Agc code changed between 07b76f75 (green) and 1c65844a: not a regression from #68/#88, a pre-existing flake.
- Local lavapipe (Mesa 24.3.4, same pin as CI): 1600 parallel runs of the failing test and 150 repeats of all Recorder/HostImport tests at -j12 (about 7350 processes), zero crashes.
- Lead (unconfirmed): fixture teardown (vkDestroyDevice/vkDestroyInstance/vulkan-1.dll unload with lavapipe threads alive); the crash is always after `[ RUN ]`, before `[ OK ]`, near the normal test duration.
- CI now writes WER LocalDumps minidumps for lavapipe crashes and uploads them with agc_recorder_tests.exe (`lavapipe-crashdumps` artifact) for offline symbolization.
- 2026-10-01, run 36928318025 (main@616bbd21): `RecorderTest.SyncThroughIgnoresUnwrittenRanges` segfaulted again, but the `lavapipe-crashdumps` artifact held only the exe: WER LocalDumps writes nothing on the hosted runner. GoogleTest has no SEH guard in this MinGW build (GTEST_HAS_SEH is MSVC/Borland-only), so the faulting thread is unknown: main or a driver worker. The reporter prints both ids.
- `tests/CrashReporter.cpp` (linked into agc_recorder_tests) installs a last-chance unhandled-exception filter: prints code, fault address and the faulting thread's stack as module+RVA to stderr (visible in the ctest log), and writes a full minidump to `$CRASHDUMP_DIR`, which the existing upload step collects. Death test `CrashReporterDeathTest.WorkerThreadFaultIsReportedAndStillFatal` covers it (fails with the filter not installed).

## Root cause (found by static audit; the flake never repro'd locally)

`Recorder::Sync()` (and `FinishUpTo`/`Reap`) popped the front of `inFlight` BEFORE calling `finish()`, and `finish` took the batch `std::unique_ptr` by value. Any throw inside `finish` -- a failed fence wait whose `vkDeviceWaitIdle` recovery also failed (or a device-lost report), or a completion whose store throws -- propagated with the only owner of the Batch being `finish`'s local unique_ptr: unwinding destroyed the Batch (command buffer, fence, completion captures) while the GPU may still reference it, the fence went back to `release()`'s recycle pool while still pending so the next Sync waited a recycled/foreign fence, and `~Recorder`'s "Sync completed every batch" premise no longer held. On Windows+ lavapipe the recycled-fence window is wide (worker threads complete lazily), matching the flake's signature: crash after `[ RUN ]` on different test bodies each run. Zero local repro in ~7350 Linux processes because the throw source has to land in the fence-failure window. Upstream AnyPS5 e424b6b hit the same class of bug (PR #5 Recorder).

## Summary of Changes

- `Recorder.cpp`/`Recorder.hpp`: `finish` takes `unique_ptr<Batch>&` + `bool& retired` (the caller keeps ownership and pops only a retired front); the fence-failure path releases the objects and defers the error throw to finish's last statement (completions run, serial advances, then throw); a null-handle guard at `finish` entry retires an orphan front whose throw escaped the pop instead of waiting a null/recycled fence (lavapipe dereferences it); `Sync`/`FinishUpTo`/`Reap` republish the pending-write snapshot after popping (`publishPendingWrites` merges inFlight, which the old pop-first order hid).
- `tests/RecorderTests.cpp`: `FailingWaitForFences` fault injection through `FaultInjectingDeviceProc` + `RecorderTest.SyncKeepsAnInFlightBatchWhoseFinishThrows`, verified falsifying against unfixed main (fails), 49/49 suite green, 4x `ctest -L lavapipe -j8` (57 tests) green, 10x targeted repeat green.
- `libkernel/Pthread/include/FutexCore.hpp` (side fix, aec372a): missing `<chrono>`/`<thread>` includes; `Deadline` moved out of the `_WIN32` branch with out-of-line bodies. Gates any Linux-native repro build; all 7 including TUs syntax-checked clean under clang 18 `--target=x86_64-w64-mingw32` with the pinned winlibs 15.2.0 headers.
- `Recorder.cpp` (Reap, fifth mechanism): `Reap`'s pre-check passes a retired orphan front (null handles, left by a deferred throw whose pop was skipped) straight to finish's entry guard instead of polling `vkGetFenceStatus` with a null fence. Falsified: without this guard the new Reap test segfaults locally on lavapipe - the flake's crash class, reproduced.
- `tests/RecorderTests.cpp`: `RecorderTest.ReapDrainsTheRetiredOrphanLeftByAThrowingSync` pins the Reap drain contract (falsified against the fix without the guard).
- `docs/plans/portps5-3maf.md` + `docs/QUEUE.md`: investigation plan, root-cause writeup, queue.
