# Architecture

## Current Architecture

`cpz-sim-foundation` currently provides a small execution core built around two implemented packages:

- `com.cpz.sim.foundation.time`
- `com.cpz.sim.foundation.engine`

The architecture is intentionally minimal. It focuses on deterministic simulation progression and avoids domain behavior, infrastructure frameworks, and UI concerns.

## Separation of Responsibilities

Foundation is the shared technical core.

Domain projects are responsible for:

- domain entities
- domain rules
- scenario configuration
- industrial semantics
- reporting and visualization

Foundation is responsible for:

- logical simulation time
- tick generation
- ordered execution of registered systems
- common simulation contracts

Foundation does not know anything about:

- datacenters
- BESS
- biomethane
- any other industrial domain
- UI or visualization

That separation keeps the core reusable across multiple simulation products.

## Execution Flow

The current runtime flow is straightforward:

1. A `SimulationClock` is created with a fixed positive `Duration` time step.
2. A `SimulationEngine` is created with that clock.
3. One or more `Simulatable` systems are registered manually.
4. `SimulationEngine.step()` advances the clock by one fixed step.
5. The engine obtains a `SimulationTick` from the clock.
6. The engine calls `update(tick)` on each registered system.
7. Every system receives the same `SimulationTick` instance for that step.

`SimulationEngine.step(int count)` repeats the same process multiple times and returns the last produced tick.

## Causality and Ordering

The current engine uses manual registration order as its causal ordering rule.

- Systems are executed sequentially.
- The first registered system runs first.
- The last registered system runs last.
- There is no scheduler, dependency graph, or parallel execution layer.

This means downstream projects can model simple causal chains by registering producer systems before consumer systems.

That behavior is visible in the test suite and is part of the effective behavior of `0.1.0-SNAPSHOT`.

## Reset Flow

`SimulationEngine.reset()` performs two operations in a fixed order:

1. reset the `SimulationClock`
2. reset registered systems in registration order

This preserves a predictable reset sequence and lets downstream systems rebuild internal state from a known zero-time baseline.

## Deliberate Non-Goals in This Alpha

The current architecture does not provide:

- domain modules
- plugin loading
- event dispatching
- metrics collection
- snapshot persistence
- validation pipelines
- concurrency control

Those areas may be explored later, but they are not implemented as part of the current release.
