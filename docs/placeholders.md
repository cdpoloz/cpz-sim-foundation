# Placeholders and Planned API Areas

## Current Repository Snapshot

In the current `0.1.0-SNAPSHOT` repository snapshot, the implemented code is limited to:

- `com.cpz.sim.foundation.engine`
- `com.cpz.sim.foundation.time`

No placeholder packages or placeholder types for areas such as config, events, metrics, state, or validation were detected in the current source tree.

That means they should not be treated as existing code in this release.

## Intentional Future API Areas

Project planning references several areas that may appear later as placeholders or implemented packages:

- config
- events
- metrics
- snapshots or state
- validation
- internal support code

These areas are reasonable candidates for future evolution, but no concrete behavior should be assumed from them yet.

## How To Read These Areas in This Alpha

If those names appear in planning notes, issue discussions, or future branches, interpret them as:

- planned API areas
- placeholders for future work
- non-functional surface until explicitly implemented and documented

They should not be treated as stable contracts, production-ready features, or complete abstractions in `0.1.0-SNAPSHOT`.

## Documentation Rule for Future Expansion

When those packages or classes are introduced, they should be documented conservatively:

- describe only what is implemented
- avoid promising behavior not enforced by code and tests
- keep speculative design separate from current API documentation
