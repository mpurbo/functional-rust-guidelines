## 3. Pure Functions

A function is **pure** if it:

1. Always returns the same output for the same input (deterministic).
2. Produces no side effects (no IO, no mutation of external state).

### Writing Pure Functions in Rust

```rust
// Pure: depends only on inputs, returns a value
fn calculate_fee(amount: Decimal, rate: Rate) -> Decimal {
    amount * rate.as_decimal()
}

// Pure: even though it returns Result, the logic is deterministic
fn parse_transfer(raw: &str) -> Result<Transfer, ParseError> {
    // ...
}

// NOT pure: reads the clock
fn calculate_fee_with_timestamp(amount: Decimal) -> (Decimal, SystemTime) {
    (amount * FEE_RATE, SystemTime::now())  // SystemTime::now() is a side effect
}
```

### Refactoring Impurity Out

When a function *needs* something impure (time, random, config), **inject it as
a parameter** rather than reaching for it internally:

```rust
// ❌ Impure: secretly reads the clock
fn is_expired(token: &Token) -> bool {
    token.expires_at < SystemTime::now()
}

// ✅ Pure: time is an explicit input
fn is_expired(token: &Token, now: SystemTime) -> bool {
    token.expires_at < now
}
```

This is **dependency rejection** — the simplest and most Rust-idiomatic way to
push side effects to the edge. See [§8](#8-side-effect-management--dependency-rejection).

### Signature Tells the Story

A pure function's signature should communicate its full contract:

```rust
// Readable: inputs → output, no hidden channels
fn settle_batch(orders: &[Order], rates: &RateTable) -> Vec<Settlement>
```

No `&mut self`, no `&dyn SomeService`, no global state.

---
