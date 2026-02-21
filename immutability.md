## 2. Immutability by Default

Rust bindings are immutable by default (`let`). Lean into this.

### The Hierarchy: Borrow > Clone > Mutate

This is the fundamental priority order. Prefer the highest level you can:

```text
  ┌─────────────────────────────────────────────────────────────────┐
  │ 1. BORROW (&T)      — Zero cost. Pure functions take &T input.  │
  │ 2. CLONE / COPY      — Create new value. Functional transforms. │
  │ 3. MUTATE (&mut T)   — Last resort. Encapsulate if needed.      │
  └─────────────────────────────────────────────────────────────────┘
```

> **Reconciling FP and performance:** Pure FP naturally creates new values
> (level 2), but Rust's borrow system lets pure functions *read* shared data
> without copying. A function `fn calculate(&Order, &RateTable) -> Decimal`
> is both pure *and* zero-copy. **Borrow for reads, create-new for writes.**
> This is where FP and Rust's performance story align perfectly.

### Guidelines

| Prefer | Avoid | Why |
|--------|-------|-----|
| `let x = ...` | `let mut x = ...` | Immutable by default |
| `fn foo(s: &str)` | `fn foo(s: String)` | Borrow when you don't need ownership |
| `fn foo(s: &[T])` | `fn foo(s: Vec<T>)` | Accept slices, not owned collections |
| Create new values via transformation | Mutate in place | Referential transparency |
| `Iterator` chains returning new collections | `for` loops pushing into a `mut Vec` | Declarative over imperative |
| `struct` with all private fields + constructor | Public `mut` fields | Controlled construction, invariants upheld |

### When to Pass by Value (Copy types)

Small `Copy` types should be passed by value — references add indirection for
no benefit:

```rust
// ✅ Pass Copy types by value — cheaper than a reference
fn is_eligible(age: u32, threshold: u32) -> bool {
    age >= threshold
}

// ❌ Unnecessary indirection for small Copy types
fn is_eligible(age: &u32, threshold: &u32) -> bool {
    *age >= *threshold
}
```

**Copy types to pass by value:** `i32`, `u64`, `f64`, `bool`, `char`,
`Duration`, `Decimal` (if Copy), small enums without heap data, `Option<i32>`.

### When Cloning Is Justified

Cloning is not inherently bad — it's the FP "create a new value" operation. But
it should be *intentional*, not a borrow-checker escape hatch:

```rust
// ✅ Intentional clone: we need a new owned value for a transformation
let updated = Order { total: new_total, ..original.clone() };

// ❌ Escape-hatch clone: fighting the borrow checker
let data = shared_ref.clone();  // "I don't understand lifetimes"
process(&data);
```

> **Ref:** Aligned with Apollo Rust Best Practices Ch.1 §1.1 (Borrowing Over
> Cloning) and Ch.3 §3.2 (Avoid Redundant Cloning). The FP addition: cloning
> is acceptable when it serves a *transformation* — creating a new value from
> an old one — but never as a lazy workaround for ownership issues.

### Prevent Early Allocation

Defer `.to_string()`, `.to_owned()`, and `.collect()` until the last possible
moment. Keep data as references and iterators as long as possible:

```rust
// ✅ Defer allocation: filter first, then collect
let active_names: Vec<String> = users
    .iter()
    .filter(|u| u.is_active())      // still borrowing, no allocation
    .map(|u| u.name.to_owned())     // allocate only for survivors
    .collect();                      // single allocation for final Vec

// ❌ Eager allocation: .to_string() before filtering wastes memory
let all_names: Vec<String> = users
    .iter()
    .map(|u| u.name.to_string())    // allocates for ALL users
    .collect();
let active_names: Vec<String> = all_names
    .into_iter()
    .filter(|name| is_active(name))
    .collect();
```

This aligns both FP (lazy evaluation) and performance (fewer allocations).

### When `mut` Is Acceptable

- **Performance-critical hot paths** where allocation cost matters and profiling confirms it.
- **Builder patterns** internal to a constructor — the mutability is *encapsulated*
  and the produced value is immutable.
- **Accumulator variables in `fold`-style loops** where the iterator version would
  be less readable (see [§12 Practical Concessions](#12-practical-concessions)).

```rust
// ✅ Best: take ownership, transform, return — no clone needed
// From the caller's perspective this is a pure value → value function.
// The `mut` is internal to the function and invisible to the caller.
fn with_discount(mut order: Order, pct: f64) -> Order {
    order.total *= 1.0 - pct;
    order
}

// ✅ Also fine: borrow + struct update when the struct is small/cheap to clone
fn with_discount_from_ref(order: &Order, pct: f64) -> Order {
    Order {
        total: order.total * (1.0 - pct),
        ..order.clone()  // ⚠️ clones ALL fields — acceptable only for small structs
    }
}

// ❌ Avoid: mutating through a shared mutable reference
fn apply_discount(order: &mut Order, pct: f64) {
    order.total *= 1.0 - pct;
}
```

> **Key insight:** `fn(mut self) -> Self` is **not** impure mutation — it's a
> value-to-value transform where Rust lets you reuse the memory. The caller
> passes ownership in and gets a new value out. This is the sweet spot where
> FP purity and Rust performance align perfectly. Don't clone the world just
> to "look functional."

### Struct Update Syntax as "Functional Record Update"

Use `..source` to derive new structs — Rust's equivalent of Haskell's record update
or Kotlin's `copy()`:

```rust
let updated = Config {
    timeout: Duration::from_secs(30),
    ..current_config
};
```

> **Ownership note:** This *moves* fields out of `current_config` (or clones if
> you use `current_config.clone()`). This is fine — the type system ensures you
> never use stale state.

---
