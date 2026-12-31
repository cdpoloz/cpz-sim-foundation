# CPZ SIM Foundation

![Java](https://img.shields.io/badge/Java-26+-orange)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-Apache--2.0-lightgrey)
[![GitHub](https://img.shields.io/badge/GitHub-cdpoloz-181717?logo=github)](https://github.com/cdpoloz)

`cpz-sim-foundation` is a Java 26 Maven library intended to provide a small common core for industrial simulation engines.

It exists to centralize time progression, tick representation, execution ordering, and minimal simulation contracts so that domain-specific simulators can build on a shared base instead of duplicating infrastructure.

---

## What Problem It Solves

Simulation projects usually need the same low-level mechanics:

- A logical simulation clock.
- A consistent tick object passed to systems.
- A deterministic execution loop.
- A minimal contract for systems that participate in the simulation.

`cpz-sim-foundation` packages those mechanics into a framework-free library that can be reused by projects such as:

- `cpz-sim-datacenter`
- future BESS simulation cores
- future biomethane simulation cores
- other industrial simulators

---

## What It Is Not

This project is intentionally narrow in scope.

It is not:

- a UI toolkit
- a Processing-based runtime
- a framework container
- an event bus, metrics platform, validation framework, or state persistence layer in its current alpha state

Specific domain behavior must live in downstream projects that consume this library.

---

## Current Status: `0.1.0-SNAPSHOT`

This release is preliminary. The API is expected to evolve before a stable `0.1.0` release.

Only the following areas are implemented today:

- `com.cpz.sim.foundation.engine`
- `com.cpz.sim.foundation.time`

The current functional surface is:

- `SimulationClock`
- `SimulationTick`
- `Simulatable`
- `SimulationEngine`

Important note:

- Only `engine` and `time` are implemented in this alpha.
- Other API areas mentioned in project planning should be treated as future work, not as functional features in this release.

---

## Design Principles

- Pure Java
- No Processing
- No UI
- No framework dependencies
- Library-first consumption from domain projects
- Domain-specific logic lives outside foundation
- Foundation coordinates time, ticks, execution, and common contracts
- Avoid premature abstraction

---

## Requirements

- Java 26
- Maven

---

## Coordinates

```xml
<groupId>io.github.cdpoloz</groupId>
<artifactId>cpz-sim-foundation</artifactId>
<version>0.1.0-SNAPSHOT</version>
```

`0.1.0-SNAPSHOT` is a work-in-progress version. It is not published to Maven Central, so it
cannot be resolved from a remote repository. Build and install it locally, as described below,
before any project can consume it.

---

## Local Build

Run the test suite:

```bash
mvn clean test
```

Install the artifact into the local Maven repository:

```bash
mvn clean install
```

---

## Consume From Another Maven Project

After installing locally, add the dependency to the consuming project:

```xml
<dependency>
    <groupId>io.github.cdpoloz</groupId>
    <artifactId>cpz-sim-foundation</artifactId>
    <version>0.1.0-SNAPSHOT</version>
</dependency>
```

---

## Minimal Usage Example

```java
import com.cpz.sim.foundation.engine.Simulatable;
import com.cpz.sim.foundation.engine.SimulationEngine;
import com.cpz.sim.foundation.time.SimulationClock;
import com.cpz.sim.foundation.time.SimulationTick;

import java.time.Duration;

public class Example {

    public static void main(String[] args) {
        SimulationClock clock = new SimulationClock(Duration.ofSeconds(1));
        SimulationEngine engine = new SimulationEngine(clock);

        engine.register(new Simulatable() {
            @Override
            public void update(SimulationTick tick) {
                System.out.println("System A tick=" + tick.index());
            }
        });

        engine.register(new Simulatable() {
            @Override
            public void update(SimulationTick tick) {
                System.out.println("System B elapsed=" + tick.elapsedSeconds());
            }
        });

        SimulationTick tick = engine.step();
        System.out.println("Current tick index: " + engine.currentTick().index());
        System.out.println("Returned tick index: " + tick.index());
    }
}
```

Behavior to expect from the current engine:

- Systems run sequentially in registration order.
- All systems receive the same `SimulationTick` object during one `step()`.
- `reset()` resets the clock first and then resets registered systems in registration order.

---

## Documentation

- [Architecture](docs/architecture.md)
- [Engine](docs/engine.md)
- [Time](docs/time.md)
- [Placeholders and planned areas](docs/placeholders.md)

---

## Roadmap

Short-term direction for the project:

- stabilize the `engine` and `time` APIs
- keep the foundation core minimal and domain-agnostic
- define future API areas only when real use cases justify them
- expand documentation before broadening the public surface

---

## License

`cpz-sim-foundation` is released under the Apache License, Version 2.0. See [LICENSE](LICENSE).

---

## Author

**Carlos Polo Zamora**  
GitHub: https://github.com/cdpoloz  
Alias: CPZ / cepezeta / cdpoloz
