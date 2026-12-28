# Amalgam value canvas implementation

This review revision follows [AMALGAM-V2](https://github.com/kilnware-dev/kilnware2/blob/main/aster/AMALGAM-V2.md), replacing the discarded unique-pointer canvas prototype. Main is not modified yet.

## Implemented canvas core

- Root and child canvases are values; direct vector storage owns children. No per-node unique allocation, persistent parent pointer or erased callback/user-data pointer.
- Owned content strings and string-to-string attributes; existing `std::math::rect`, `pos2`, and `dim2` default geometry; mixed fractional and pixel requested lengths.
- Typed event callback receives canvas and local position; explicit path validation, descent/ascent, stop on consumption, discard unconsumed events. Typed drawing callback receives actual Rutile `rt::command_buffer` and target rectangle, with no acquire/present or GPU queue-idle behavior inserted by canvas traversal. Each callback can issue arbitrary Rutile work. Drawing and event traversal use resolved geometry.
- Checks are in `src/canvas/checks.cb`, included in the *same* Amalgam target behind `std::build::Tests`; native void success / typed raised failure entry. No permanent regression executable. Optimized test-enabled profile is distinct from release exclusion.

## Verification

The exact value tree, mixed layout, attribute contents, child relocation/ownership, local coordinates/consume ordering, invalid target and typed drawing traversal test body built and ran as a separate CBI consumer in Debug and optimized Release with the recovered native Linux compiler, exit 0. For the graphics handle type, the test provider is built from Rutile's actual `api/constants.cb` and `src/handles.cb`; the callback traversal fixture does not claim GPU output. The recovered compiler does not yet support static-library same-target test launching or library-supplied main; the strict test function was invoked through a disposable internal verification driver only. That driver is not committed. These compiler prerequisites are being implemented separately, and real same-target test execution will be the next acceptance gate.

Window lifecycle and the actual interactive example are being integrated in separate coordinated changes. The example source defines `entry`, not application main, and remains outside the active manifest target until paired engine startup is wired. No normal-path global wait is permitted. Real Windows rendering validation is not yet demonstrated.
