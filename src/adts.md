## 4. Algebraic Data Types

Rust's `enum` (sum types) and `struct` (product types) **are** ADTs. Use them as
the backbone of your domain model.

### Sum Types: Model Possibilities, Not Flags

```rust
// ✅ Sum type: each variant is a distinct state
enum PaymentStatus {
    Pending { initiated_at: DateTime<Utc> },
    Completed { settled_at: DateTime<Utc>, reference: String },
    Failed { reason: FailureReason, retryable: bool },
    Refunded { original_ref: String, refund_ref: String },
}

// ❌ Flag soup: stringly typed, invalid states representable
struct PaymentStatus {
    status: String,                         // "pending", "completed", ...
    settled_at: Option<DateTime<Utc>>,      // only valid if completed
    reason: Option<String>,                 // only valid if failed
}
```

### Make Illegal States Unrepresentable

Use the type system to enforce business rules at compile time:

```rust
// State machine via types — each state carries only its valid data
struct UnverifiedUser { email: Email }
struct VerifiedUser { email: Email, verified_at: DateTime<Utc> }
struct ActiveUser { email: Email, verified_at: DateTime<Utc>, subscription: Plan }

// Transitions are pure functions between types
fn verify(user: UnverifiedUser, now: DateTime<Utc>) -> VerifiedUser {
    VerifiedUser {
        email: user.email,
        verified_at: now,
    }
}

fn activate(user: VerifiedUser, plan: Plan) -> ActiveUser {
    ActiveUser {
        email: user.email,
        verified_at: user.verified_at,
        subscription: plan,
    }
}

// Compile error: can't ship a Draft order
// let shipped = draft_order.ship(tracking);  ← won't compile
```

### Newtypes: Semantic Precision

Wrap primitives to prevent misuse:

```rust
struct UserId(Uuid);
struct OrderId(Uuid);
struct Amount(Decimal);   // can't accidentally pass Amount where Rate is expected
struct Rate(Decimal);
```

### Exhaustive Pattern Matching

Match exhaustively whenever possible. Avoid `_ =>` as a **catch-all that silently
swallows future variants** — this is how bugs hide when enums grow:

```rust
// ✅ Exhaustive: compiler catches new variants
match status {
    PaymentStatus::Pending { .. } => handle_pending(),
    PaymentStatus::Completed { reference, .. } => handle_completed(reference),
    PaymentStatus::Failed { reason, retryable } => handle_failed(reason, retryable),
    PaymentStatus::Refunded { .. } => handle_refunded(),
}

// ✅ Acceptable: _ with an explicit comment when intentionally grouping
match log_level {
    Level::Error | Level::Fatal => alert(),
    _ => {} // intentionally ignoring non-critical levels
}

// ❌ Dangerous: _ hiding future variants
match status {
    PaymentStatus::Completed { .. } => handle_completed(),
    _ => {}  // silently ignores Pending, Failed, Refunded, and any future variant
}
```

---
