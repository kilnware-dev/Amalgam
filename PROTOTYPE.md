# Canvas prototype checkpoint (WIP)

This review branch is an experimental implementation, not a released Amalgam API. The Cinnabar static library and separate existing `example` executable both built natively on Linux. A root-only allocation/destruction probe exited 0; the full tree witness aborted with a double free. Ownership transfer/teardown still needs diagnosis before the prototype is considered runnable or merged. The checkpoint was reconstructed from the saved source after the workspace became unavailable; it must be rebuilt and retested at this exact revision.

The initial layout, explicit target routing, draw traversal, and child ownership are narrowly scoped proposals. No hit-test rule, general transform, threading, window lifecycle, Rutile context, or production renderer is implemented here. Custom drawing must remain application-defined; the geometry-only callback is an interim traversal witness, not the final graphics API. Main remains unchanged.
