## 1. Architecture: Functional Core, Imperative Shell

Structure every program as a **pure functional core** surrounded by a **thin
imperative shell** that handles all side effects.

```mermaid
flowchart TB

    classDef spacer fill:transparent,stroke:transparent,color:transparent;

    subgraph core ["Functional Core — pure domain logic"]
        direction LR
        SPACER[.]:::spacer
        D["Domain types (ADTs)"]
        T["Transformations (pure fns)"]
        V["Validation & rules"]
    end

    subgraph shell ["Imperative Shell"]
        M["main() — orchestrator"]
        IO["IO adapters<br>network, fs, clock, logging"]
        DB["Persistence adapters"]
    end

    IO -- "① read" --> M
    DB -- "② hydrate" --> M
    M -- "③ pure data in" --> core
    core -- "④ decisions as values" --> M
    M -- "⑤ execute effects" --> IO
    M -- "⑥ persist" --> DB

    style core fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style shell fill:#fff3e0,stroke:#e65100,stroke-width:2px
```

### Principles

- The **core** never performs IO, never reads the clock, never logs. It receives
  data and returns data (or `Result`/`Option` values representing decisions).
- The **shell** is deliberately dumb — it reads, writes, logs, and calls the
  core's pure functions. It interprets the core's *decisions* into *effects*.
- Test the core with pure unit tests (no mocks needed). Test the shell with
  integration tests.

### Directory Layout Convention

```
src/
├── main.rs              # Shell: wiring, IO, entry point
├── shell/               # Adapters: HTTP, DB, FS, CLI
│   ├── http_adapter.rs
│   ├── db_adapter.rs
│   └── cli.rs
├── core/                # Pure domain logic — no `use std::fs`, no `use tokio`
│   ├── mod.rs
│   ├── types.rs         # ADTs, newtypes, domain models
│   ├── transform.rs     # Pure transformations
│   └── validate.rs      # Validation combinators
└── lib.rs               # Re-exports core (makes it testable as a library)
```

**Rule of thumb:** If a file in `core/` has `use std::io` or `use tokio` — it
belongs in `shell/` instead.

> **On `tracing` in core:** The default is that core does not log. However,
> `tracing` instrumentation is tolerated as a pragmatic concession (see §12)
> when: (a) it's purely diagnostic, (b) tests never depend on log output, and
> (c) correctness doesn't change if logging is disabled. If you need
> *observable* events as part of the domain logic, return them as data
> (`Vec<Command>` / `Vec<DomainEvent>`) and let the shell emit them.

---
