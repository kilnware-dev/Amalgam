# Amalgam

Native application and canvas composition framework for Cinnabar and Rutile.

Applications link Amalgam and supply `amalgam::entry`. Amalgam owns the native
main thread, desktop event processing and window lifecycle. Applications create
windows explicitly and own their update/render logic; each window owns one
root canvas. Canvases own children by value and share standard geometry and
desktop input types, with local-coordinate event routing and explicit consumption.

The example uses three roles: the native platform event thread, application
update thread, and application-owned rendering worker. The canvas guard covers
only geometry and input/draw traversal, never GPU completion or submission.

The example embeds an RTSL shader through Crucible's interface generator, uses
a real Rutile command buffer and swapchain, and records the custom scene through
a canvas callback. Click inside the scene to toggle the triangle. `--once` runs
one successful frame and exits. Frame reuse waits only for its own timepoint.

Build dependencies for this review revision:
- [Crucible application toolchain](https://github.com/kilnware-dev/Crucible/tree/aster/amalgam-toolchain) (library-owned main, static-target checks, generated interface linkage, standard desktop and CLI).
- [Rutile desktop and multilevel rendering](https://github.com/kilnware-dev/Rutile/tree/dot/vulkan-multi-submit) (core, optional desktop and swapchain, native backend).
- Current RTSL generator on the build tool path, and the matching rebuilt CBI and native libraries in the usual provider directory.
Use the normal Crucible build interface, explicitly trust project frontends,
then build and run `example`. Debug checks live in the framework target;
release omits the entire check module. The `release-tests` profile retains checks.

The native desktop implementation presently targets Windows. See the review
commit's verification evidence for the exact compiler and runtime checks.

## Verification

The framework's four same-target checks pass in Debug and optimized test
profiles using Windows-selected source compiled for a Linux host with test
adapters. Release archive inspection confirms the test functions and helpers are absent. A native
integration witness using the real application and checked desktop/backend
test adapters executes the framework entry and independent render worker,
creates and binds a window, consumes embedded shader bytes, records drawing, submits,
presents, waits for the precise completion, and shuts down. Its runtime
directory contains only the executable and test backend; the 1,308-byte
embedded shader matches direct RTSL compiler output byte-for-byte. An injected
render initialization failure also joins its worker, destroys the window, and
returns the typed application error.

These tests do not establish native Windows/GPU rendering or visible pixels.
