## 9. Higher-Order Functions & Closures

### Functions as First-Class Values

```rust
// Passing functions as parameters
fn apply_pricing(items: &[Item], strategy: fn(&Item) -> Decimal) -> Vec<Decimal> {
    items.iter().map(strategy).collect()
}

// Using closures to capture context
fn apply_tiered_pricing(items: &[Item], tier: &Tier) -> Vec<Decimal> {
    items
        .iter()
        .map(|item| item.price * tier.discount_rate())
        .collect()
}
```

### Function Composition

Rust doesn't have a built-in compose operator, but you can create one or chain
via closures:

```rust
// Manual composition
fn compose<A, B, C>(f: impl Fn(A) -> B, g: impl Fn(B) -> C) -> impl Fn(A) -> C {
    move |x| g(f(x))
}

let process = compose(parse_amount, validate_range);
let result = process(raw_input);
```

In practice, **iterator chains and `?`-pipelines are Rust's natural composition
mechanism** — prefer those over custom `compose` functions.

### Returning Closures

```rust
fn multiplier(factor: Decimal) -> impl Fn(Decimal) -> Decimal {
    move |x| x * factor
}

let double = multiplier(Decimal::from(2));
let prices: Vec<_> = amounts.iter().map(|a| double(*a)).collect();
```

### Combinators as Domain-Specific Vocabulary

Build small composable predicate/transform functions for your domain:

```rust
// Predicate combinators
fn and<T>(f: impl Fn(&T) -> bool, g: impl Fn(&T) -> bool) -> impl Fn(&T) -> bool {
    move |x| f(x) && g(x)
}

fn or<T>(f: impl Fn(&T) -> bool, g: impl Fn(&T) -> bool) -> impl Fn(&T) -> bool {
    move |x| f(x) || g(x)
}

// Domain-specific predicates
fn is_active(order: &Order) -> bool { order.status == Status::Active }
fn above_threshold(order: &Order) -> bool { order.total > MIN_THRESHOLD }

// Composed at the call site
let eligible = orders
    .iter()
    .filter(and(is_active, above_threshold))
    .collect::<Vec<_>>();
```

---
