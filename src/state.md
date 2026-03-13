## 7. State Without Mutation

### Fold / Reduce Over Mutation

Replace `for` loops that accumulate into a `mut` variable with `fold`:

```rust
// ✅ Fold: accumulation as a pure function
let total = line_items
    .iter()
    .fold(Decimal::ZERO, |acc, item| acc + item.subtotal());

// ❌ Mutation: imperative accumulation
let mut total = Decimal::ZERO;
for item in &line_items {
    total += item.subtotal();
}
```

### Scan for Running State

When you need intermediate accumulator states:

```rust
let running_balances: Vec<Decimal> = transactions
    .iter()
    .scan(initial_balance, |balance, tx| {
        *balance += tx.amount;    // scan's accumulator is necessarily mut
        Some(*balance)
    })
    .collect();
```

> `scan`'s internal mutation is *encapsulated* — the outer world sees only the
> iterator of snapshots.

### Recursive Structures

For tree-like or recursive data, prefer recursive pure functions or use
`Box` / `Rc` for heap-allocated recursive types:

```rust
enum Expr {
    Literal(f64),
    Add(Box<Expr>, Box<Expr>),
    Mul(Box<Expr>, Box<Expr>),
}

fn eval(expr: &Expr) -> f64 {
    match expr {
        Expr::Literal(v) => *v,
        Expr::Add(a, b) => eval(a) + eval(b),
        Expr::Mul(a, b) => eval(a) * eval(b),
    }
}
```

> **Note:** Rust does not guarantee tail-call optimization. For deep recursion,
> consider `trampoline` patterns or iterative rewriting (a valid practical
> concession — see [§12](#12-practical-concessions)).
>
> **Production caveat:** Deeply nested `Box` structures can cause stack
> overflows *during drop* — Rust's default `Drop` is recursive. For ASTs or
> trees that may be thousands of levels deep, consider: (a) an arena allocator
> (`bumpalo`, `typed-arena`) where deallocation is O(1), or (b) a custom
> iterative `Drop` implementation.

---
