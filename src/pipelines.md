## 5. Pipeline-Oriented Programming

Rust's `Iterator`, `Option`, and `Result` are **functor-like and monad-like
structures**. Use them to build declarative data pipelines.

### Iterator Pipelines

```rust
// Declarative pipeline: filter → transform → collect
let active_totals: Vec<Decimal> = orders
    .iter()
    .filter(|o| o.status.is_active())
    .map(|o| calculate_total(o, &rate_table))
    .filter(|total| *total > Decimal::ZERO)
    .collect();
```

#### Common Pipeline Combinators

| Combinator | FP Analog | Use For |
|------------|-----------|---------|
| `.map()` | Functor map | Transform each element |
| `.filter()` | Guard / predicate | Keep elements matching condition |
| `.filter_map()` | map + flatten | Transform and discard `None`s |
| `.flat_map()` | Monad bind (>>=) | One-to-many expansion |
| `.fold()` / `.reduce()` | Catamorphism | Collapse to single value |
| `.scan()` | Stateful map | Transform with running accumulator |
| `.zip()` | Product | Pair two iterators element-wise |
| `.chain()` | Concatenation | Sequence two iterators |
| `.enumerate()` | Index pairing | Attach indices |
| `.take_while()` / `.skip_while()` | Prefix predicate | Conditional slicing |
| `.partition()` | Branching | Split into two collections by predicate |
| `.unzip()` | Inverse product | Split pairs into two collections |

#### Lazy Iterators: Defer `.collect()`

Rust iterators are **lazy by default** — no work happens until a terminal
operation (`.collect()`, `.for_each()`, `.count()`, etc.) consumes them. This
is Rust's version of lazy evaluation. Exploit it:

```rust
// ✅ Return an iterator — let the caller decide when to materialize
fn active_orders(orders: &[Order]) -> impl Iterator<Item = &Order> {
    orders.iter().filter(|o| o.is_active())
}

// Caller chains further without allocating intermediate collections
let high_value_count = active_orders(&orders)
    .filter(|o| o.total > threshold)
    .count();  // single pass, zero allocation
```

**Rule:** Prefer returning `impl Iterator<Item = T>` from functions over
returning `Vec<T>`, unless the caller genuinely needs random access or the
collection will be iterated multiple times.

### Option as a Functor / Monad

```rust
// Pipeline over optional values — no if-let nesting
let display_name: Option<String> = user
    .nickname                          // Option<String>
    .or_else(|| user.full_name())      // fallback: Option<String>
    .map(|name| name.trim().to_owned())
    .filter(|name| !name.is_empty());
```

### Result as a Monad (Railway-Oriented Programming)

Chain `Result`-returning operations with `and_then` (monadic bind) to create a
"happy path" pipeline where any step can short-circuit:

```rust
fn process_payment(raw: &str) -> Result<Receipt, ProcessError> {
    parse_request(raw)                     // Result<Request, ParseError>
        .and_then(validate_amount)         // Result<ValidRequest, ValidationError>
        .and_then(|req| apply_rules(req, &rules))
        .map(generate_receipt)             // transform the Ok value
}
```

```mermaid
graph LR
    A["parse_request"] -->|Ok| B["validate_amount"]
    A -->|Err| E["ProcessError"]
    B -->|Ok| C["apply_rules"]
    B -->|Err| E
    C -->|Ok| D["generate_receipt"]
    C -->|Err| E

    style A fill:#e3f2fd,stroke:#1565c0
    style B fill:#e3f2fd,stroke:#1565c0
    style C fill:#e3f2fd,stroke:#1565c0
    style D fill:#e8f5e9,stroke:#2e7d32
    style E fill:#ffebee,stroke:#c62828
```

### The `?` Operator: Syntactic Monadic Bind

Rust's `?` operator **is** monadic bind for `Result` and `Option`. Use it when
the pipeline reads better as sequential statements:

```rust
fn process_payment(raw: &str) -> Result<Receipt, ProcessError> {
    let request = parse_request(raw)?;
    let valid   = validate_amount(request)?;
    let applied = apply_rules(valid, &rules)?;
    Ok(generate_receipt(applied))
}
```

**When to use `?` vs `.and_then()` chains:**

- Use `?` when steps need intermediate bindings or when each step is complex.
- Use `.and_then()` when the pipeline is linear and each step is a single
  function call — it reads more declaratively.

---
