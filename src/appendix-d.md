## Appendix D: Cross-Reference with Apollo GraphQL Rust Best Practices

> **Source:** [apollographql/rust-best-practices](https://github.com/apollographql/rust-best-practices)
> — a 9-chapter handbook from a production Rust shop. This appendix maps each
> Apollo chapter to our guidelines, noting where we align, what we incorporate,
> and where FP principles lead us to a *reasoned divergence*.

---

### Chapter 1 → Coding Style and Idioms

| Apollo Topic | Our Section | Status |
|-------------|-------------|--------|
| **§1.1 Borrowing Over Cloning** | §2 Immutability | ✅ Incorporated — see "Borrow > Clone > Mutate" hierarchy |
| **§1.2 Pass by Value (Copy)** | §2 Immutability | ✅ Incorporated — "When to Pass by Value" subsection |
| **§1.3 Handling Option/Result** | §5 Pipeline, §6 Errors | ✅ Aligned — we use `.map()`, `.and_then()`, `?` extensively |
| **§1.4 Prevent Early Allocation** | §2 Immutability, §5 Pipeline | ✅ Incorporated — "Prevent Early Allocation" and "Defer .collect()" |
| **§1.5 Iterator vs `for`** | §5 Pipeline, §12 Concessions | ⚖️ Nuanced — see below |
| **§1.6 Comments** | Appendix D.1 below | ✅ Adopted |
| **§1.7 Use Declarations** | Appendix D.1 below | ✅ Adopted |

#### ⚖️ Iterator vs `for`: FP-Nuanced Position

Apollo recommends choosing between `.iter()` chains and `for` loops based on
readability. We agree in principle but add an FP ordering preference:

```text
  Prefer (most FP)                              Accept (least FP)
  ─────────────────────────────────────────────────────────────────
  .iter().map().filter().collect()   >   for + match (no mutation)
                                     >   for + let mut accumulator
```

- **Default to iterator pipelines** — they are declarative, composable, and
  naturally produce new values (no `mut`).
- **Use `for` loops when** the body has complex control flow (early returns,
  `continue` with conditions, multi-step side effects) that would require
  deeply nested closures in a pipeline. This is already covered in §12
  Practical Concessions.
- **Never use `for` loops to push into a `mut Vec`** when a simple
  `.map().collect()` would do — this is the most common anti-pattern.

> **Reasoning:** Apollo's position is pragmatic and correct for general Rust.
> Our FP tilt simply adds a *default preference* toward iterator chains, with
> `for` as an explicit fallback. The produced code is the same when `for` is
> chosen — we just want the developer to reach for pipelines first.

---

### Chapter 2 → Clippy and Linting Discipline

Apollo dedicates an entire chapter to Clippy. Our guidelines did not cover this.
**Adopted in full** — linting is orthogonal to FP principles and reinforces them.

#### Clippy Configuration for FP-Oriented Rust

Add to your workspace `Cargo.toml`:

```toml
[workspace.lints.clippy]
# ── Correctness (deny) ──
correctness = { level = "deny", priority = -1 }

# ── Suspicious patterns (warn → fix) ──
suspicious = { level = "warn", priority = -1 }

# ── FP-aligned style lints ──
needless_pass_by_value = "warn"       # prefer &T over T when possible
cloned_instead_of_copied = "warn"     # use .copied() for Copy types
redundant_clone = "warn"              # remove unnecessary .clone()
manual_map = "warn"                   # use .map() instead of match-and-wrap
manual_filter_map = "warn"            # use .filter_map() instead of filter+map
unnecessary_wraps = "warn"            # don't wrap in Some/Ok unnecessarily
needless_collect = "warn"             # don't .collect() just to iterate again
flat_map_option = "warn"              # use .flatten() over .flat_map(|x| x)
iter_on_single_items = "warn"         # prefer once() or direct use
map_unwrap_or = "warn"               # prefer .map().unwrap_or()

# ── General quality ──
pedantic = { level = "warn", priority = -1 }
nursery = { level = "warn", priority = -1 }

# ── Pedantic overrides (too noisy) ──
module_name_repetitions = "allow"
must_use_candidate = "allow"
missing_errors_doc = "allow"
```

Then in each crate's `Cargo.toml`:

```toml
[lints]
workspace = true
```

#### Linting Discipline Rules

1. **Always run `cargo clippy` before committing.** Integrate in CI.
2. **Fix warnings; don't silence them.** `#[allow(clippy::...)]` requires a
   comment explaining *why* the lint is wrong for this specific case.
3. **Treat `cargo clippy --fix` as a learning tool** — its auto-fixes often
   show more idiomatic patterns you weren't aware of.

> **Ref:** Aligned with Apollo Ch.2. The FP addition is the specific set of
> Clippy lints that reinforce pipeline style and discourage unnecessary mutation.

---

### Chapter 3 → Performance Mindset

| Apollo Topic | Our Section | Status |
|-------------|-------------|--------|
| **§3.1 Flamegraph** | (new) | ✅ Adopted — see note below |
| **§3.2 Avoid Redundant Cloning** | §2 "When Cloning Is Justified" | ✅ Aligned |
| **§3.3 Stack vs Heap** | (new) | ✅ Adopted — see note below |
| **§3.4 Iterators / Zero-Cost** | §5 Pipeline, §5 "Defer .collect()" | ✅ Aligned |

#### Flamegraph: Profile Before Optimizing

Before converting an FP-style pipeline to a mutable loop for "performance,"
prove it matters:

```bash
cargo install flamegraph
cargo flamegraph --bin my_app
```

> **FP alignment:** This reinforces our §12 Practical Concessions litmus test.
> The concession "use `mut` for performance" requires profiling evidence.
> Flamegraph is the tool that provides it.

#### Stack vs Heap: Be Size-Smart

- **Prefer stack-allocated types** for small, fixed-size data (primitives,
  small structs, small enums).
- **Use `Box<T>`** for large types (>100 bytes on the stack), recursive types,
  or trait objects.
- **Prefer `&str` over `String`, `&[T]` over `Vec<T>`** in function parameters
  when ownership isn't needed.

> **FP note:** This is purely a performance consideration and doesn't conflict
> with FP principles. A pure function `fn f(s: &str) -> Result<T, E>` is
> exactly as pure as `fn f(s: String) -> Result<T, E>` — the former is just
> more efficient.

---

### Chapter 4 → Errors and Results

| Apollo Topic | Our Section | Status |
|-------------|-------------|--------|
| **§4.1 Prefer Result, avoid panic** | §6 Error Handling | ✅ Fully aligned |
| **§4.2 Avoid unwrap/expect in production** | §6 Guidelines | ✅ Fully aligned |
| **§4.3 thiserror for crate-level errors** | §6 Domain Error Enums | ✅ Fully aligned |
| **§4.4 Reserve anyhow for binaries** | §6 Guidelines, §1 Architecture | ✅ Fully aligned |
| **§4.5 Use ? to bubble errors** | §5 "The ? Operator" | ✅ Fully aligned |
| **§4.6 Unit tests should exercise errors** | (new) | ✅ Adopted — see below |

#### Test the Error Paths

Every `Result`-returning function in the core should have tests for both the
`Ok` and `Err` paths:

```rust
#[test]
fn transfer_rejects_insufficient_balance() {
    let result = process_transfer(
        &Account { balance: dec!(50) },
        Amount::new(dec!(100)).unwrap(),
    );
    assert!(matches!(
        result,
        Err(TransferError::InsufficientBalance { .. })
    ));
}
```

> **FP alignment:** Pure functions are trivially testable — including their
> error paths. This is one of the biggest payoffs of functional core architecture.

---

### Chapter 5 → Automated Testing

| Apollo Topic | Our Section | Status |
|-------------|-------------|--------|
| **§5.1 Tests as living documentation** | (new) | ✅ Adopted |
| **§5.2 Doc test examples** | (new) | ✅ Adopted |
| **§5.3 Unit vs Integration vs Doc tests** | §1 Architecture | ✅ Aligned — our architecture implies it |
| **§5.4 How to assert** | (new) | ✅ Adopted |
| **§5.5–5.6 Snapshot testing (cargo-insta)** | (new) | ✅ Adopted |

#### Testing Strategy Aligned with Functional Core

Our architecture naturally produces a testing pyramid:

```text
  ┌────────────────────────────────────┐
  │  Integration Tests (shell)         │  Few, test IO wiring
  │  ┌────────────────────────────────┐│
  │  │  Unit Tests (core)             ││  Many, pure, fast
  │  │  • property tests (proptest)   ││
  │  │  • snapshot tests (insta)      ││
  │  │  • doc tests (examples)        ││
  │  └────────────────────────────────┘│
  └────────────────────────────────────┘
```

- **Core functions → unit tests + property tests.** No mocks, no setup, no
  IO — just inputs and expected outputs.
- **Shell functions → integration tests.** Test actual HTTP/DB/FS behavior.
- **Public API → doc tests.** Serve as both documentation and regression tests.
- **Complex outputs → snapshot tests.** Use `cargo-insta` for JSON responses,
  error messages, serialized structures.

```rust
/// Calculate the fee for a given amount and rate.
///
/// # Examples
///
/// ```
/// use my_crate::core::calculate_fee;
/// use rust_decimal_macros::dec;
///
/// let fee = calculate_fee(dec!(1000), Rate::standard());
/// assert_eq!(fee, dec!(25));
/// ```
pub fn calculate_fee(amount: Decimal, rate: Rate) -> Decimal {
    amount * rate.value()
}
```

---

### Chapter 6 → Generics and Dispatch

| Apollo Topic | Our Section | Status |
|-------------|-------------|--------|
| **§6.1–6.2 Static dispatch** | §8 Side-Effects, §9 HOFs | ✅ Aligned — we prefer generics |
| **§6.3–6.5 Dynamic dispatch** | §8 "When Trait Abstraction Is Justified" | ⚖️ Nuanced — see below |
| **§6.6 Trait object ergonomics** | (new) | ✅ Adopted |

#### ⚖️ Static vs Dynamic Dispatch: FP-Nuanced Position

Apollo provides balanced guidance on when to use `impl Trait` (static) vs
`dyn Trait` (dynamic). Our FP guidelines add a preference ordering:

```text
  Prefer (most FP)                              Accept (least FP)
  ─────────────────────────────────────────────────────────────────
  Dependency rejection    >   Generic (impl Trait / <T: Trait>)
  (pass data, not traits)     (static dispatch, zero-cost)
                          >   dyn Trait (dynamic dispatch)
                              (only when truly polymorphic at runtime)
```

- **Dependency rejection first** (§8): If you can pass data in and get data
  out, you don't need traits *at all*. This is the most testable and the most
  FP approach.
- **Static dispatch** when you genuinely need to abstract over types but the
  concrete type is known at compile time.
- **Dynamic dispatch** (`Box<dyn Trait>`) only when the concrete type is
  determined at runtime (plugin systems, heterogeneous collections, truly
  swappable backends).

> **Reasoning:** In FP, functions operate on *data*, not *capabilities*. Every
> trait parameter is a capability handle — a potential hidden channel for side
> effects. Dependency rejection eliminates this entirely. Apollo's guidance is
> correct for general Rust; our FP overlay adds a default preference for data
> over abstraction.

---

### Chapter 7 → Type State Pattern

**Fully aligned.** Our §10 "Typestate Pattern" section covers the same ground.
Apollo's chapter provides additional examples that complement ours.

---

### Chapter 8 → Comments vs Documentation

Apollo dedicates a full chapter to this. We adopt their guidance:

#### Comment Rules

1. **Comments explain *why*, not *what*.** If you need to explain what the code
   does, the code should be clearer.
2. **Don't write "living comments"** that restate the code in English — they
   rot immediately.
3. **Replace comments with code:** Extract a well-named function instead of
   commenting a block.
4. **`TODO` comments should become issues.** They are temporary markers, not
   permanent documentation.

#### Documentation Rules (doc comments `///`)

1. **Every public item** in a library crate gets a doc comment.
2. **Include `# Examples` sections** with runnable doc tests.
3. **Document panics and errors** — what conditions produce `Err` or `panic!`.
4. **Document safety invariants** for any `unsafe` blocks.

#### Documentation Checklist

```text
  □ All public types have /// doc comments
  □ All public functions document their purpose, inputs, outputs
  □ Error conditions are documented
  □ Complex logic has # Examples with doc tests
  □ Unsafe blocks explain their safety invariants
  □ Module-level //! docs explain the module's role
```

---

### Chapter 9 → Understanding Pointers

| Apollo Topic | Our Section | Status |
|-------------|-------------|--------|
| **§9.1 Thread safety** | §11 Concurrency | ✅ Aligned — prefer `Arc<T>` over `Arc<Mutex<T>>` |
| **§9.2 When to use pointers** | §11 Concurrency | ✅ Aligned |

#### Pointer Selection Guide (with FP Preference)

| Type | Use Case | FP Preference |
|------|----------|---------------|
| `&T` / `&mut T` | Borrowing | ✅ Default choice |
| `Box<T>` | Heap allocation, recursive types | ✅ Fine — just ownership on heap |
| `Rc<T>` | Shared ownership (single thread) | ⚠️ Prefer owned values or `&T` when possible; `Rc::clone` is cheap (refcount bump) but signals shared ownership — ensure it's intentional |
| `Arc<T>` | Shared ownership (multi-thread) | ✅ Good for immutable shared config |
| `Arc<Mutex<T>>` | Shared mutable state (multi-thread) | ❌ Avoid — use channels or immutable snapshots |
| `Cell<T>` / `RefCell<T>` | Interior mutability | ⚠️ Only for memoization / caching (§12 concession) |

> **FP note:** `Arc<Mutex<T>>` is the Rust equivalent of shared mutable state —
> the antithesis of FP. Prefer message passing (channels) or immutable shared
> snapshots (`Arc<T>` where `T` is rebuilt and swapped atomically).

---

### Summary: What Apollo Adds to Our Guidelines

| Area | Impact | Where |
|------|--------|-------|
| Borrow > Clone > Mutate hierarchy | Tightened §2 | Inline |
| Prevent early allocation | Added to §2 | Inline |
| Defer `.collect()` | Added to §5 | Inline |
| Clippy configuration | New subsection | Appendix D |
| Testing strategy | New subsection | Appendix D |
| Documentation discipline | New subsection | Appendix D |
| Flamegraph before optimizing | New subsection | Appendix D |
| Pointer selection with FP lens | New subsection | Appendix D |

### Summary: Where FP Diverges (with Reasoning)

| Apollo Says | We Say | Reasoning |
|-------------|--------|-----------|
| `.iter()` and `for` are equally valid | Default to `.iter()` chains; `for` is a fallback | Iterator chains are declarative and produce no mutation |
| Use `dyn Trait` when types vary at runtime | Use dependency rejection first, then generics, then `dyn` | Data over capabilities; traits are hidden effect channels |
| `&mut self` is normal Rust | Acceptable but minimize; prefer `self -> Self` transforms | FP prefers creating new values over mutating existing ones |
| `Arc<Mutex<T>>` for shared mutable state | Prefer channels or `Arc<T>` immutable snapshots | Shared mutable state is the antithesis of FP |
| `.clone()` is sometimes necessary | Agree, but distinguish intentional transforms from escape hatches | Cloning for transformation is FP; cloning to dodge the borrow checker is a smell |

---

> *"The purpose is not to write Haskell in Rust. The purpose is to let
> Rust's ownership system and type system amplify FP principles — immutability
> is the default, effects are visible in types, and composition is natural
> through iterators and Result chains. Rust already wants to be functional;
> we simply stop fighting it."*
