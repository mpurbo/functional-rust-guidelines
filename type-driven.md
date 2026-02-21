## 10. Type-Driven Design

### Parse, Don't Validate

Convert unstructured data into structured types at the boundary. Once parsed, the
type guarantees validity — no need to re-validate downstream.

```rust
// The boundary: parse raw input into a domain type
struct PositiveAmount(Decimal);

impl PositiveAmount {
    fn new(value: Decimal) -> Result<Self, ValidationError> {
        if value > Decimal::ZERO {
            Ok(Self(value))
        } else {
            Err(ValidationError::NotPositive(value))
        }
    }

    fn value(&self) -> Decimal {
        self.0
    }
}

// Downstream: no validation needed — type guarantees it
fn calculate_fee(amount: PositiveAmount, rate: Rate) -> Decimal {
    amount.value() * rate.value()  // can't be negative, by construction
}
```

### Typestate Pattern

Encode state machines in the type system to make invalid transitions a compile
error:

```rust
struct Order<S: OrderState> {
    id: OrderId,
    items: Vec<Item>,
    state: S,
}

struct Draft;
struct Confirmed { confirmed_at: DateTime<Utc> }
struct Shipped { tracking: TrackingId }

trait OrderState {}
impl OrderState for Draft {}
impl OrderState for Confirmed {}
impl OrderState for Shipped {}

impl Order<Draft> {
    fn confirm(self, now: DateTime<Utc>) -> Order<Confirmed> {
        Order {
            id: self.id,
            items: self.items,
            state: Confirmed { confirmed_at: now },
        }
    }
}

impl Order<Confirmed> {
    fn ship(self, tracking: TrackingId) -> Order<Shipped> {
        Order {
            id: self.id,
            items: self.items,
            state: Shipped { tracking },
        }
    }
}

// Compile error: can't ship a Draft order
// let shipped = draft_order.ship(tracking);  ← won't compile
```

### Generic Traits as Typeclasses

Use trait bounds to express capabilities generically:

```rust
trait Summable {
    fn zero() -> Self;
    fn combine(self, other: Self) -> Self;
}

fn sum_all<T: Summable>(items: impl Iterator<Item = T>) -> T {
    items.fold(T::zero(), T::combine)
}
```

> This is effectively a **Monoid**. Rust's trait system supports typeclass-style
> programming naturally — you don't need a category theory crate for this.

---
