# Amalgam

Native application and canvas composition framework for Cinnabar and Rutile.

Applications link Amalgam and supply `amalgam::entry`. Amalgam owns the native
main thread, desktop event processing and window lifecycle. Applications create
windows explicitly and own their update/render logic; each window owns one
root canvas. Canvases own children by value and share standard geometry and
desktop input types, with local-coordinate event routing and explicit consumption.

The example embeds an RTSL shader through Crucible's interface generator, uses
a real Rutile command buffer and swapchain, and records the custom scene through
a canvas callback. Click inside the scene to toggle the triangle. `--once` runs
one successful frame and exits. Frame reuse waits only for its own timepoint.

Build dependencies: current Crucible with library-owned main and static-target
checks, current standard desktop/CLI interfaces, RTSL generator, Rutile core
and optional desktop/swapchain extensions, and a supported native backend.
Use the normal Crucible build interface, explicitly trust project frontends,
then build and run `example`. Debug checks live in the framework target;
release omits the entire check module. The `release-tests` profile retains checks.

The native desktop implementation presently targets Windows. See the review
commit's verification evidence for the exact compiler and runtime checks.

## Verification

The framework's four same-target checks pass in Debug and optimized test
profiles in a Linux-hosted Windows-ABI test environment. Release archive
inspection confirms the test functions and helpers are absent. A native
integration witness using the real application and checked desktop/backend
test adapters executes the framework entry on a separate thread, creates and
binds a window, consumes embedded shader bytes, records drawing, submits,
presents, waits for the precise completion, and shuts down. Its runtime
directory contains only the executable and test backend; the 1,308-byte
embedded shader matches direct RTSL compiler output byte-for-byte.

These tests do not establish native Windows/GPU rendering or visible pixels.
