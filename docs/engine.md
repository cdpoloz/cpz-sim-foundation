# Engine

## `Simulatable`

`Simulatable` is the minimal contract implemented by systems that participate in the engine loop.

Current API:

```java
void update(SimulationTick tick);
default void reset() { }
```

`update(SimulationTick tick)` is required.

`reset()` is optional because the interface provides a default no-op implementation.

## `SimulationEngine`

`SimulationEngine` coordinates registered `Simulatable` systems using a `SimulationClock`.

The constructor requires a non-null `SimulationClock`.

## Register

`register(Simulatable system)` appends a system to the execution list.

Current behavior:

- rejects `null`
- preserves registration order
- adds the system to the end of the execution sequence

That ordering is the engine's current causal model.

## `step()`

`step()` performs one simulation step.

Sequence:

1. advance the clock
2. obtain the resulting `SimulationTick`
3. call `update(tick)` on each registered system in registration order
4. return that same tick

Important property:

- every registered system receives the same `SimulationTick` instance during one step

## `step(int count)`

`step(int count)` repeats `step()` `count` times and returns the final tick.

Current behavior:

- `count` must be positive
- zero and negative values are rejected with `IllegalArgumentException`

## `reset()`

`reset()` restores the engine and registered systems to the initial state.

Current order:

1. reset the clock
2. reset systems in registration order

## `currentTick()`

`currentTick()` returns the clock's current tick state.

It can be queried before or after stepping.

## `systemCount()`

`systemCount()` returns the number of registered systems.

## Execution Order

Execution is deterministic and sequential.

- first registered system runs first
- later systems observe effects of earlier systems if they share mutable state outside foundation
- there is no built-in parallelism or dependency scheduler in this alpha

## Minimal Example

```java
import com.cpz.sim.foundation.engine.Simulatable;
import com.cpz.sim.foundation.engine.SimulationEngine;
import com.cpz.sim.foundation.time.SimulationClock;
import com.cpz.sim.foundation.time.SimulationTick;

import java.time.Duration;

public class EngineExample {

    public static void main(String[] args) {
        SimulationEngine engine = new SimulationEngine(
                new SimulationClock(Duration.ofMillis(100))
        );

        engine.register(new Simulatable() {
            @Override
            public void update(SimulationTick tick) {
                System.out.println("Producer tick " + tick.index());
            }
        });

        engine.register(new Simulatable() {
            @Override
            public void update(SimulationTick tick) {
                System.out.println("Consumer elapsed " + tick.elapsedTime());
            }
        });

        engine.step();
        engine.step(4);

        System.out.println(engine.currentTick().index());
        System.out.println(engine.systemCount());
    }
}
```
