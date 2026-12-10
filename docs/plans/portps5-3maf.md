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
- [ ] Root cause identified and documented
- [ ] Fix in place, with a test that fails without it
- [ ] `ctest --preset lavapipe` passes locally on lavapipe, including under
      repeated parallel runs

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

1. Static audit of the teardown/unlock paths the CI lead suspects:
   - `RecorderTestSupport.hpp` `VulkanTestDevice::release()` — device/pool/
     instance teardown order vs `Recorder`'s deferred batches and the
     timeline waiters (fixture destroys Recorder before the device; check
     `syncThroughUnlocked`, where `~Recorder` waits on `unlockedWaiters`
     while waiters hold copied handles).
   - `Recorder::finish`/`release` spare-pool fencing vs lavapipe worker
     threads (Windows: `SDL_UnloadObject` of vulkan-1.dll while lavapipe
     threads alive — the CrashReporter comment's hypothesis).
   - `HostImport` eviction racing a completion's guest-memory store.
2. Decide PR scope. Candidate shape if no repro lands: hardening fix with
   a deterministic regression test (forced interleaving via the existing
   fault-injection deviceProc pattern) + documented lead + native repro
   harness note. Bean criterion 1 (CI dumps) is already checked via PR #100.
3. If a root cause lands: fix + falsified test + repeated-parallel
   `ctest --preset lavapipe` verification (Windows leg = CI).

## Summary of Changes (fill at PR time)

- `core/libs/prx/libkernel/Pthread/include/FutexCore.hpp`: include
  `<chrono>`/`<thread>`; `Deadline` shared across platform branches with
  out-of-line member bodies (aec372a).
- TBD: the 3maf fix itself.