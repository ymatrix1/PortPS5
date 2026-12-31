---
# portps5-t5bd
title: 'agc_driver_bda_device hits its 5 s fence limit on local lavapipe'
status: todo
type: bug
priority: normal
created_at: 2026-12-31T04:04:45Z
updated_at: 2026-12-31T04:04:45Z
parent: portps5-4ut1
---

## Context

Found while verifying `portps5-3maf`. On a local 16-thread machine with lavapipe (Mesa 24.3.4, the CI pin), `agc_driver_bda_device` fails intermittently with `AGC graphics: vkWaitForFences graphics: Vulkan result 2 (BDA case: address=0x7fff12340002 bits=32 count=2 groups=1 offset=0)`. Result 2 is `VK_TIMEOUT`: the 5 s limit at `core/libs/prx/libSceAgcDriver/Graphics/src/Resources.cpp:207` expires on the first case. Alone it failed 2 of 3 runs; alone with `LP_NUM_THREADS=4` it passed 3 of 3 (10 to 11 s for the whole test); with the preset's 4 parallel jobs it failed even with `LP_NUM_THREADS=4`. The cause of the slow first case is not known (shader JIT time is a guess). Blocked by: none.

## Higher Goal

A red `ctest --preset lavapipe` means a driver regression on any machine, not a slow first dispatch.

## Acceptance Criteria

- [ ] Time of the first case split into pipeline compile and execution
- [ ] Root cause identified and documented
- [ ] `ctest --preset lavapipe` passes locally under repeated parallel runs

## Out of Scope

Lavapipe performance in general.
