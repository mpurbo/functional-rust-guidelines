## 6. Error Handling as Data

Errors are **values**, not exceptions. Model them as ADTs and propagate them
through the type system.

### Domain Error Enums

```rust
#[derive(Debug, thiserror::Error)]
enum TransferError {
    #[error("insufficient balance: have {available}, need {required}")]
    InsufficientBalance { available: Decimal, required: Decimal },

    #[error("recipient account {0} not found")]
    RecipientNotFound(AccountId),

    #[error("transfer limit exceeded: {amount} > {limit}")]
    LimitExceeded { amount: Decimal, limit: Decimal },
}
```

### Error Conversion: `From` Impl as Natural Transformation

```rust
// Enables ? to auto-convert between error types
impl From<ParseError> for ProcessError {
    fn from(e: ParseError) -> Self {
        ProcessError::InvalidInput(e.to_string())
    }
}
```

Or use `#[from]` with `thiserror`:

```rust
#[derive(Debug, thiserror::Error)]
enum ProcessError {
    #[error(transparent)]
    Parse(#[from] ParseError),

    #[error(transparent)]
    Validation(#[from] ValidationError),
}
```

### Guidelines

- **Never `unwrap()` or `expect()` in library/core code.** Propagate with `?`.
- `unwrap()` / `expect()` only in:
  - `main()` or shell code where you want to crash fast.
  - Tests.
  - Cases you can *prove* are unreachable (add a comment explaining why).
- **Never use `panic!` for expected error conditions.** Panics are for bugs, not
  for business logic.
- Use `anyhow::Result` in the shell for convenience; use typed errors in the core
  for precision.

---
