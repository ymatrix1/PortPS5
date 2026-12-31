---
# portps5-3maf
title: 'CI: agc_recorder_tests segfault on lavapipe'
status: completed
type: bug
priority: critical
created_at: 2026-10-01T19:00:00Z
updated_at: 2026-12-31T03:51:28Z
parent: portps5-4ut1
---



## Context

The `driver_lavapipe` job fails on `main` at 1c65844a (run 36905103154): `RecorderTest.SubmitMakesDeviceWritesVisibleToTheHost` (agc_recorder_tests) dies with SEGFAULT after `[ RUN ]` and before `[ OK ]`; the run at 07b76f75 passed and the gdb rerun with `--gtest_repeat=150` passed. Run 36899104678 hit the same signature on three other tests of the same executable (`HostImportTest.UntrackedOrReadOnlyPagesFallBackToStaging`, `RecorderTest.SyncThroughIgnoresUnwrittenRanges`, `RecorderTest.SyncFromInsideACompletionDoesNotWaitForLaterBatches`), so the crash is not specific to one test body. Blocked by: none.

## Higher Goal

A deterministic driver_lavapipe job: a red lavapipe run means a real driver regression.

## Acceptance Criteria

- [ ] Crash dumps captured from CI (diagnostics landed in the first PR). Not met: the logs and artifacts of the failing runs expired. Replaced by a local reproduction with the same signature (see Root cause).
- [x] Root cause identified and documented
- [x] Fix in place, with a test that fails without it
- [ ] `ctest --preset lavapipe` passes locally on lavapipe, including under repeated parallel runs. Met for this bean's executable: the 50 Recorder/HostImport tests passed 40 repeats in parallel. The full preset is 58 of 59 on the machine used: `agc_driver_bda_device` hits its 5 s fence limit there with or without this change (bean `portps5-t5bd`).

## Out of Scope

Lavapipe performance; other driver suites.

## Investigation so far

- No Agc code changed between 07b76f75 (green) and 1c65844a: not a regression from #68/#88, a pre-existing flake.
- Local lavapipe (Mesa 24.3.4, same pin as CI): 1600 parallel runs of the failing test and 150 repeats of all Recorder/HostImport tests at -j12 (about 7350 processes), zero crashes.
- Lead (unconfirmed): fixture teardown (vkDestroyDevice/vkDestroyInstance/vulkan-1.dll unload with lavapipe threads alive); the crash is always after `[ RUN ]`, before `[ OK ]`, near the normal test duration.
- CI now writes WER LocalDumps minidumps for lavapipe crashes and uploads them with agc_recorder_tests.exe (`lavapipe-crashdumps` artifact) for offline symbolization.
- 2026-10-01, run 36928318025 (main@616bbd21): `RecorderTest.SyncThroughIgnoresUnwrittenRanges` segfaulted again, but the `lavapipe-crashdumps` artifact held only the exe: WER LocalDumps writes nothing on the hosted runner. GoogleTest has no SEH guard in this MinGW build (GTEST_HAS_SEH is MSVC/Borland-only), so the faulting thread is unknown: main or a driver worker. The reporter prints both ids.
- `tests/CrashReporter.cpp` (linked into agc_recorder_tests) installs a last-chance unhandled-exception filter: prints code, fault address and the faulting thread's stack as module+RVA to stderr (visible in the ctest log), and writes a full minidump to `$CRASHDUMP_DIR`, which the existing upload step collects. Death test `CrashReporterDeathTest.WorkerThreadFaultIsReportedAndStillFatal` covers it (fails with the filter not installed).

## Root cause

`Recorder` signals a fence and a timeline semaphore in the same `vkQueueSubmit`. `Sync()` waits on the fence only, and `~Recorder` then destroyed the timeline at once. Mesa lavapipe emulates timelines and submits on its own thread: `vk_queue_submit_final` (Mesa 24.3.4, `src/vulkan/runtime/vk_queue.c:717-728`) signals the fence inside `driver_submit` and only afterwards calls `vk_sync_timeline_point_install`, which locks the timeline's mutex. If the submit thread is preempted in between, it locks a mutex that `vkDestroySemaphore` already deleted and freed. Any test that ends right after a sync can hit it, which is why the failing test changed from run to run and why it needed a loaded runner.

How it was shown (local, Mesa 24.3.4, same pin as CI):

- Random short sleeps around `vulkan_lvp.dll`'s synchronization imports (a legal preemption, no semantic change) crashed the unmodified tests in 13 of 14 runs (the other one hit a 40 s limit without crashing), always on a driver worker thread, with every stack in `vk_sync_timeline_point_install` (identified by disassembly against the struct layout in the Mesa source).
- With the fix, all 50 Recorder/HostImport tests pass under the same noise, with and without a guard-page heap in the driver.
- That these are the CI crashes is inferred from the matching signature; no CI dump exists.

Ruled out: the driver DLL being unmapped under live rasterizer threads (the CRT holds a module reference until each thread exits; delaying the threads does not crash).

## Summary of Changes

- `core/libs/prx/libSceAgcDriver/Graphics/src/Recorder.cpp`: `~Recorder` waits on the timeline for the last submitted serial before destroying it.
- `core/libs/prx/libSceAgcDriver/tests/RecorderTests.cpp`: `RecorderTest.TeardownWaitsForTheTimelineBeforeDestroyingIt` checks that call order (fails without the fix on any device, no timing involved).
- `docs/spec/gpu-driver.md` (Failure modes), `docs/spec/verification.md` (status), `Recorder.hpp` and `tests/CrashReporter.cpp` comments.
