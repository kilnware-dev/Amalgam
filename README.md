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
