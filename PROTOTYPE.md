# Amalgam value canvas checkpoint

This replaces the separately allocated/unique canvas prototype. The current design is documented in [AMALGAM-V2](https://github.com/kilnware-dev/kilnware2/blob/main/aster/AMALGAM-V2.md). This is a review checkpoint, not a released application or renderer.

## What is actually implemented

- Root and child canvases are values; direct vector storage owns children. No per-node `unique`, persistent parent pointer or `void*` callback state.
- Owned content strings and string-to-string attributes; existing `std::math::rect<f32>` for resolved bounds; mixed fractional and pixel requested lengths.
- Event callback takes a typed canvas reference and its local position. Explicit target path validation, descent and ascent with local coordinate conversion, stop when consumed and ordinary unconsumed result. Traversal/hit-test/structural editing and thread synchronization policy remain provisional.

## Validation and limitations

The canvas module and witness were built and executed as a separate Cinnabar static library/CBI consumer in Debug and optimized Release on the recovered native Linux compiler; all conditions returned exit 0. `tests/canvas_values.cb` contains the exact algorithmic witness. It can be invoked via a temporary compiler test driver; it is not an extra permanent executable target. The pure core test uses the standard provider alone. The real Amalgam source declares the Rutile dependency, which requires the normal Rutile/standard providers and is not verified by that headless witness (the recovered Linux std lacks std::lib).

The app example now defines only `entry` with a span of string views, not main. It is an API sketch, not a runnable application; the provisional entry result is not a settled ABI. The old compiler's actual separate static-library main/extern-entry witness is rejected with `executable target must define main`; this has been reported to the bootstrap owner. Engine event thread, static window registry/handle, native swapchain, custom draw and command submission have not been implemented. The example is not yet a build target. No global idle waits or fake rendering implementations are introduced here.
