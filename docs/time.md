# Time Model

## `SimulationClock`

`SimulationClock` is the source of logical simulation time.

It is constructed with a fixed positive `Duration` called `timeStep`. That step is reused on every advance.

Current behavior:

- starts at tick index `0`
- starts with `elapsedTime = Duration.ZERO`
- advances in fixed increments
- returns a `SimulationTick` describing the current logical state

### Construction Rules

The current implementation validates its constructor input:

- `timeStep` must not be `null`
- `timeStep` must be positive
- zero and negative durations are rejected

If invalid input is provided, the implementation throws:

- `NullPointerException` for `null`
- `IllegalArgumentException` for zero or negative durations

### `advance()`

`advance()` moves the simulation clock forward by one step.

Behavior:

- increments the internal tick index by `1`
- adds `timeStep` to the accumulated elapsed time
- returns the current `SimulationTick`

The implementation also guards against overflow at `Long.MAX_VALUE` and throws `IllegalStateException` if no further step can be produced.

### `currentTick()`

`currentTick()` returns a snapshot of the current logical state as a `SimulationTick`.

Before any call to `advance()`, the current tick is:

- `index = 0`
- `elapsedTime = Duration.ZERO`
- `deltaTime = timeStep`

### `reset()`

`reset()` restores the clock to its initial state:

- index becomes `0`
- elapsed time becomes `Duration.ZERO`

The configured `timeStep` does not change.

## `SimulationTick`

`SimulationTick` is a Java record with three fields:

- `index`
- `elapsedTime`
- `deltaTime`

It represents one logical step in the simulation timeline.

### Tick Index

`index` is the current step number.

Observed semantics in the current implementation:

- the initial clock state is index `0`
- the first call to `advance()` produces index `1`
- each later step increments by one

### `elapsedTime`

`elapsedTime` is the total logical time elapsed since the start of the simulation.

Examples:

- after zero advances: `Duration.ZERO`
- after one 100 ms advance: `Duration.ofMillis(100)`
- after five 100 ms advances: `Duration.ofMillis(500)`

### `deltaTime`

`deltaTime` is the duration of the step itself.

In the current implementation it is always equal to the clock's configured fixed `timeStep`.

### `elapsedSeconds()`

`elapsedSeconds()` converts `elapsedTime` into a fractional `double` value in seconds.

This is useful when downstream code prefers scalar time instead of `Duration`.

### `deltaSeconds()`

`deltaSeconds()` converts `deltaTime` into a fractional `double` value in seconds.

For example, a 250 ms step is returned as `0.25`.

## `SimulationTick` Validation

The record constructor currently validates:

- `index` must not be negative
- `elapsedTime` must not be `null`
- `deltaTime` must not be `null`
- `elapsedTime` must not be negative
- `deltaTime` must be positive

If those constraints are violated, the implementation throws:

- `NullPointerException` for null durations
- `IllegalArgumentException` for invalid numeric or duration values
