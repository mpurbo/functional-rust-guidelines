## Appendix C: FP-Enhancing Libraries — When and Whether to Use Them

This appendix evaluates third-party crates that can enhance the FP-ness of Rust
programs. Each library is assessed on four axes: **robustness** (maturity, test
coverage), **stability** (API churn, maintenance), **readability** (does it make
code clearer or more obscure?), and **practical FP value** (does it enable
patterns that are hard to express otherwise?).

The overarching principle: **Rust's standard library already covers 80% of FP
needs** through `Iterator`, `Option`, `Result`, pattern matching, and closures.
Add a library only when it fills a genuine gap — not to chase categorical purity.

---

### C.1 rxRust — Reactive Extensions

**Crate:** `rxrust` (v1.0.0-rc.0, requires nightly)
**Downloads:** ~215/month | **Dependents:** ~3 crates
**Status:** Active rewrite to v1.0 with context-driven architecture (Local/Shared)

#### What It Offers

rxRust brings the Observable pattern — declarative stream composition with
operators like `merge`, `combine_latest`, `debounce`, `switch_map`, `retry`,
and `backpressure` — things that raw `Iterator` or `tokio::Stream` don't provide
out of the box.

```rust
use rxrust::prelude::*;

Shared::from_iter(0..10)
    .filter(|v| v % 2 == 0)
    .map(|v| v * 3)
    .subscribe(|v| println!("Result: {}", v));
```

#### Honest Assessment

| Axis | Verdict |
|------|---------|
| Robustness | ⚠️ Still RC; missing operators documented on their own repo |
| Stability | ⚠️ v1.0 was a full rewrite with massive breaking changes from beta |
| Readability | ✅ Familiar to anyone with RxJava/RxJS experience |
| FP Value | ✅ Genuine value for multi-stream composition, temporal operators |

#### When rxRust Makes Sense

- **Real-time event stream merging** — combining UI events, WebSocket messages,
  and timers with temporal operators (`debounce`, `throttle`, `sample`,
  `combine_latest`). This is where Rx genuinely shines over plain
  `tokio::Stream`, because `Stream` has no built-in temporal combinators.
- **Complex error recovery in streams** — `retry`, `on_error_resume_next`,
  `catch` patterns that would be manual and error-prone with raw async.
- **Fan-out / fan-in patterns** — `merge`, `zip`, `switch_map` over multiple
  async sources with backpressure.

#### When rxRust Does NOT Make Sense

- **Simple request-response services** — standard `async`/`await` with
  `tokio::Stream` is simpler and better supported.
- **Batch data pipelines** — `Iterator` chains (or `rayon` for parallelism) are
  more idiomatic and zero-cost.
- **Any project requiring stable Rust** — rxRust currently requires nightly.

#### Recommendation

> **Wait-and-watch for production use.** The nightly requirement and RC status
> make it risky for production fintech code. For prototyping reactive UIs or
> real-time event composition, it's worth experimenting with. Monitor for a
> stable 1.0 release on stable Rust.
>
> **Alternative:** For async stream composition without the full Rx model,
> `tokio-stream` + `futures::StreamExt` covers `map`, `filter`, `merge`,
> `zip`, `take_while`, etc. on stable Rust with full ecosystem support.

---

### C.2 itertools — Extended Iterator Pipelines ⭐ Recommended

**Crate:** `itertools`
**Downloads:** ~50M+ total | **Dependents:** Thousands
**Status:** Mature, actively maintained, stable API

#### What It Offers

Extends `Iterator` with combinators inspired by Haskell and Python — things the
standard library doesn't provide:

```rust
use itertools::Itertools;

// Cartesian product
let pairs: Vec<_> = (0..3).cartesian_product(0..3).collect();

// Group consecutive elements
let groups: Vec<_> = vec![1, 1, 2, 2, 3]
    .into_iter()
    .group_by(|&x| x)
    .into_iter()
    .map(|(key, group)| (key, group.collect::<Vec<_>>()))
    .collect();

// Unique elements without hashing the whole collection
let unique: Vec<_> = vec![1, 2, 1, 3, 2].into_iter().unique().collect();

// Multi-unzip
let (names, ages): (Vec<_>, Vec<_>) = users.iter()
    .map(|u| (&u.name, u.age))
    .unzip();
```

#### Key Combinators for FP Pipelines

| Combinator | FP Analog | Use Case |
|------------|-----------|----------|
| `.cartesian_product()` | List comprehension / product | Generate all combinations |
| `.group_by()` | `groupBy` | Group consecutive elements by key |
| `.chunk_by()` | Windowed grouping | Group into fixed-size chunks |
| `.unique()` / `.unique_by()` | `nub` / `nubBy` | Deduplicate in a pipeline |
| `.intersperse()` | `intersperse` | Insert separator between elements |
| `.sorted()` / `.sorted_by()` | `sortBy` | Sort within a pipeline |
| `.tuple_windows()` | Sliding window | Pairwise / n-wise iteration |
| `.multi_cartesian_product()` | n-ary product | Cartesian product of n iterators |
| `.fold_ok()` | Monadic fold on Result | Fold that short-circuits on Err |
| `.process_results()` | Traverse Result | Apply iterator operations inside Result |

#### Recommendation

> **Always include.** Zero controversy — this is the single most useful FP
> crate for Rust. It makes pipeline-oriented programming significantly more
> expressive without any readability cost. It's effectively an extension of the
> standard library.

---

### C.3 tap — Pipe and Tap Operators ⭐ Recommended

**Crate:** `tap`
**Downloads:** ~80M+ total | **Dependents:** Thousands (notably used by `bitvec`)
**Status:** Mature, stable, tiny footprint

#### What It Offers

Two core FP operations that Rust lacks natively:

- **`.tap()`** — inspect a value without consuming it (like Kotlin's `also`)
- **`.pipe()`** — feed a value into a free function in suffix position (like
  F#'s `|>` or Elixir's `|>`)

```rust
use tap::prelude::*;

// Tap: transparent inspection in a pipeline
let result = compute_value()
    .tap(|v| tracing::debug!("Computed: {:?}", v))
    .pipe(validate)
    .tap(|v| tracing::debug!("Validated: {:?}", v))
    .pipe(|v| transform(v, &config));

// Pipe: suffix-position calls for free functions
let contents = get_base_path()
    .tap_mut(|p| p.push("logs"))
    .tap_mut(|p| p.push(&format!("{}.log", today())))
    .pipe(fs::read)?;

// Conv: type conversion in mid-expression
let bytes = "hello".conv::<String>().into_bytes();
```

#### Why It Matters for FP

Without `tap`, inserting debug logging or intermediate side effects into a
pipeline requires breaking it apart with `let` bindings. Without `pipe`, calling
free functions forces inside-out nesting:

```rust
// ❌ Without pipe: read inside-out
let result = last(third(second(first(value), arg), arg2));

// ✅ With pipe: read top-to-bottom
let result = value
    .pipe(first)
    .pipe(|v| second(v, arg))
    .pipe(third)
    .pipe(|v| last(v, arg2));
```

#### Recommendation

> **Include liberally.** Near-zero cost, tiny API surface, dramatically improves
> pipeline readability. Especially valuable when composing free functions that
> aren't methods. The `.tap()` method is also the idiomatic way to insert
> logging into chains without breaking the flow (a natural fit for our "benign
> side effect" concession for tracing).

---

### C.4 imbl — Immutable Collections

**Crate:** `imbl` (maintained fork of `im`)
**Downloads:** Growing steadily | **Dependents:** Used by notable projects
**Status:** Actively maintained fork; `im` (original) is unmaintained

#### What It Offers

Persistent (structurally shared) immutable collections — `Vector`, `HashMap`,
`OrdMap`, `OrdSet` — where "modification" returns a new version that shares
structure with the old, making clones O(log n) instead of O(n):

```rust
use imbl::Vector;

let v1 = Vector::from(vec![1, 2, 3]);
let v2 = v1.push_back(4);    // v1 is unchanged, v2 shares structure
let v3 = v2.update(0, 99);   // O(log n) structural sharing

assert_eq!(v1, Vector::from(vec![1, 2, 3]));  // original preserved
assert_eq!(v3, Vector::from(vec![99, 2, 3, 4]));
```

#### When imbl Makes Sense

- **Undo/redo or versioned state** — keep previous versions cheaply.
- **Concurrent readers** — share immutable snapshots across threads via `Arc`
  without cloning entire collections.
- **Functional state machines** — where each transition produces a new state and
  you want to avoid `clone()`-ing large `Vec`s or `HashMap`s.
- **Event sourcing replay** — efficient state accumulation where intermediate
  states need to be retained.

#### When Standard Collections Are Better

- **Write-heavy hot paths** — `Vec` and `HashMap` are faster for single-owner
  mutation (no structural sharing overhead).
- **Small collections** — the overhead of persistent data structure nodes isn't
  worth it for collections under ~100 elements.
- **Simple pipelines** — if you're just `.iter().map().collect()`, you don't
  need persistent collections.

#### Recommendation

> **Use when you need cheap versioning or concurrent snapshots of large
> collections.** Don't adopt as a blanket replacement for `Vec`/`HashMap` —
> Rust's ownership model already prevents aliased mutation, so standard
> collections are safe and faster for single-owner use. Use `imbl` (not `im`,
> which is unmaintained).

---

### C.5 frunk — FP Typeclasses (Semigroup, Monoid, Validated, HList)

**Crate:** `frunk`
**Downloads:** ~2M total | **Dependents:** Moderate
**Status:** Maintained, stable API, latest release uses derive macros

#### What It Offers

The closest thing Rust has to Scala's Cats or Haskell's base typeclasses:

- **Semigroup / Monoid** — `combine()` and `combine_all()` for composable aggregation
- **Validated** — accumulate *all* errors instead of short-circuiting at the first
  (like Cats' `Validated` or Haskell's `Validation`)
- **HList / Coproduct** — heterogeneous lists and sum types for generic programming
- **Generic / LabelledGeneric** — type-safe struct conversion

```rust
use frunk::prelude::*;
use frunk::monoid::combine_all;

// Monoid: combine tuples element-wise
let t1 = (1, 2.5f32, String::from("hello"));
let t2 = (2, 3.5f32, String::from(" world"));
assert_eq!(t1.combine(&t2), (3, 6.0, String::from("hello world")));

// Validated: accumulate ALL errors
use frunk::prelude::IntoValidated;

let result = parse_name(input).into_validated()
    + parse_email(input).into_validated()
    + parse_age(input).into_validated();

match result.into_result() {
    Ok(hlist_pat!(name, email, age)) => create_user(name, email, age),
    Err(errors) => report_all(errors),  // ALL errors, not just the first
}
```

#### The Validated Pattern — High FP Value

This is frunk's killer feature. Standard `Result` with `?` short-circuits at the
first error. `Validated` collects them all — essential for form validation, API
request parsing, and configuration loading:

```mermaid
graph LR
    subgraph "Result (short-circuit)"
        R1["parse_name"] -->|Err| STOP["First error only"]
        R1 -->|Ok| R2["parse_email"]
        R2 -->|Err| STOP
    end

    subgraph "Validated (accumulate)"
        V1["parse_name"] -->|Err| COLLECT["All errors collected"]
        V2["parse_email"] -->|Err| COLLECT
        V3["parse_age"] -->|Err| COLLECT
        V1 -->|Ok| OK["HList of all Ok values"]
        V2 -->|Ok| OK
        V3 -->|Ok| OK
    end

    style STOP fill:#ffebee,stroke:#c62828
    style COLLECT fill:#fff3e0,stroke:#e65100
    style OK fill:#e8f5e9,stroke:#2e7d32
```

#### Recommendation

> **Use `Validated` selectively for validation-heavy boundaries** (API handlers,
> config parsing, form processing). This is a genuine gap in Rust's stdlib.
>
> **Semigroup/Monoid** — useful when you have domain types that need composable
> aggregation (e.g., combining partial configs, merging audit logs).
>
> **HList/Generic** — powerful but adds type complexity; use only for
> advanced generic programming, not for everyday code. The type signatures
> become hard to read and AI tools may struggle with them.

---

### C.6 derive_more — Newtype Ergonomics ⭐ Recommended

**Crate:** `derive_more`
**Downloads:** ~70M+ total | **Dependents:** Thousands
**Status:** Mature, actively maintained

#### What It Offers

Eliminates the boilerplate tax of the newtype pattern (§4 in the guidelines) by
deriving common traits:

```rust
use derive_more::{Display, From, Into, Deref, Add, Constructor};

#[derive(Debug, Clone, Display, From, Into, Deref, Add, Constructor)]
struct Amount(Decimal);

#[derive(Debug, Clone, Display, From, Into)]
struct UserId(Uuid);

// Now you can:
let a = Amount::new(Decimal::from(100));
let b = Amount::from(Decimal::from(50));
let c = a + b;                          // Add derived
let inner: Decimal = c.into();          // Into derived
println!("Total: {}", c);              // Display derived
```

#### Why It Matters for FP

Newtypes are fundamental to type-driven design, but Rust's lack of newtype
deriving makes them verbose. Without `derive_more`, each newtype requires manual
`impl From`, `impl Display`, `impl Add`, etc. — which discourages their use.
This crate removes that friction.

#### Recommendation

> **Always include when using newtypes extensively.** It makes the "Parse, Don't
> Validate" and "Semantic Precision" patterns from §4 and §10 practical at
> scale. Nearly zero-cost, purely compile-time.

---

### C.7 Other Notable Crates

| Crate | Purpose | FP Value | When to Use |
|-------|---------|----------|-------------|
| `either` | `Either<L, R>` sum type | Moderate — useful for heterogeneous pipelines | When `Result` semantics don't fit (neither side is an "error") |
| `once_cell` / `std::sync::LazyLock` | Lazy initialization | Supports memoization (a valid FP concession) | Global config, expensive computed constants |
| `futures` / `tokio-stream` | Async stream combinators | High — `StreamExt` provides `map`, `filter`, `merge`, `zip` on async streams | Async pipelines in the shell layer |
| `proptest` | Property-based testing | High — tests pure functions with generated inputs | Testing core pure functions (see Appendix A) |
| `rpds` | Persistent data structures (alternative to `imbl`) | Same as `imbl` | If you prefer `rpds`'s API; `imbl` generally has more momentum |
| `typed-builder` | Type-safe builders | Moderate — enforces required fields at compile time | Complex struct construction where builder pattern is needed |

---

### C.8 Libraries to Avoid or Use with Extreme Caution

| Crate | Concern |
|-------|---------|
| `fp-core.rs` | Abandoned, proof-of-concept only. HKT emulation via workarounds adds complexity without ecosystem support. |
| `rust-effects` | Experimental HKT/monad emulation. Interesting academically, but the type signatures become impenetrable and compile times suffer. |
| `fp-library` | Very new, limited adoption. Uses brand-pattern HKT encoding that fights Rust's type system. |
| `do_notation` | Macro-based monad do-notation. Cute, but the macro errors are cryptic and it doesn't compose with Rust's `?` operator. |

**General rule:** If a crate's primary purpose is to emulate Haskell's typeclass
hierarchy in Rust via HKT workarounds, it will **hurt** readability and
maintainability more than it helps. Rust's `Option`/`Result`/`Iterator` already
*are* functors and monads — they just don't need to be called that to work.

---

### C.9 Decision Matrix: Which Libraries to Add

```text
┌─ DO I NEED THIS LIBRARY? ────────────────────────────────────────────────┐
│                                                                          │
│  itertools ............... YES, always. Pipeline vocabulary.             │
│  tap .................... YES, always. Pipe + tap for readability.       │
│  derive_more ............ YES, if using newtypes (you should be).       │
│  thiserror + anyhow ..... YES, always. (Already in Appendix A.)         │
│                                                                          │
│  frunk (Validated) ...... IF you have validation-heavy boundaries.       │
│  frunk (Semigroup) ...... IF you need composable domain aggregation.     │
│  imbl ................... IF you need cheap collection versioning.        │
│  futures/StreamExt ...... IF you have async stream pipelines in shell.   │
│  proptest ............... IF you're serious about testing pure core.     │
│                                                                          │
│  rxRust ................. WAIT for stable 1.0 on stable Rust.            │
│  fp-core / HKT crates .. AVOID. Fights the language for little gain.    │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

### C.10 Minimal Cargo.toml for FP-Idiomatic Rust

```toml
[dependencies]
# ── Always ──
itertools = "0.14"
tap = "1"
derive_more = { version = "1", features = ["full"] }
thiserror = "2"
serde = { version = "1", features = ["derive"] }
rust_decimal = "1"

# ── Shell layer ──
anyhow = "1"
tokio = { version = "1", features = ["full"] }
tracing = "0.1"
futures = "0.3"         # for StreamExt in async pipelines

# ── When needed ──
# frunk = "0.4"         # Validated, Semigroup, Monoid
# imbl = "4"            # Persistent immutable collections
# rayon = "1"           # Parallel iterators
# proptest = "1"        # Property-based testing (dev-dependency)

# ── Watch list (not yet recommended for production) ──
# rxrust = { version = "1.0.0-rc.0", features = ["nightly"] }
```

---
