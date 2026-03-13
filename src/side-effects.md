## 8. Side-Effect Management & Dependency Rejection

### The Dependency Rejection Pattern

Instead of injecting trait objects (`&dyn Repository`), **pass data in and get
data out**. This is the simplest, most testable approach and avoids the "mockall
everywhere" syndrome.

```rust
// ❌ Dependency injection — now you need mocks to test
fn process_order(repo: &dyn OrderRepo, id: OrderId) -> Result<Receipt, Error> {
    let order = repo.find(id)?;         // IO happens inside the core
    let receipt = compute_receipt(order);
    repo.save(&receipt)?;               // IO again
    Ok(receipt)
}

// ✅ Dependency rejection — core is pure, shell does IO
fn compute_receipt(order: &Order) -> Receipt {
    // Pure computation — no IO, trivially testable
    Receipt { /* ... */ }
}

// Shell orchestrates
fn handle_process_order(repo: &PgOrderRepo, id: OrderId) -> Result<Receipt, Error> {
    let order = repo.find(id)?;            // IO in shell
    let receipt = compute_receipt(&order);  // Pure core
    repo.save(&receipt)?;                   // IO in shell
    Ok(receipt)
}
```

### When the Core Needs to Express Side Effects: Commands as Data

Sometimes the pure core needs to express a *decision* that implies a side effect
(e.g., "send this notification"). Return a **command enum** instead of performing
the effect:

```rust
// Core returns decisions as data
enum Command {
    SendNotification { to: UserId, message: String },
    UpdateBalance { account: AccountId, new_balance: Decimal },
    LogAudit { entry: AuditEntry },
}

fn process(event: DomainEvent) -> Vec<Command> {
    match event {
        DomainEvent::PaymentReceived { from, amount } => vec![
            Command::UpdateBalance {
                account: from,
                new_balance: compute_new(amount),
            },
            Command::SendNotification {
                to: from,
                message: format!("Received {amount}"),
            },
            Command::LogAudit {
                entry: AuditEntry::payment_received(from, amount),
            },
        ],
        // ...
    }
}

// Shell interprets commands
async fn execute(commands: Vec<Command>, deps: &AppDeps) -> Result<(), Error> {
    for cmd in commands {
        match cmd {
            Command::SendNotification { to, message } => {
                deps.notifier.send(to, &message).await?
            }
            Command::UpdateBalance { account, new_balance } => {
                deps.repo.update_balance(account, new_balance).await?
            }
            Command::LogAudit { entry } => {
                deps.audit_log.append(entry).await?
            }
        }
    }
    Ok(())
}
```

```mermaid
flowchart LR
    E["Domain Event"] --> C["Pure Core: process()"]
    C --> D["Vec&lt;Command&gt;"]
    D --> S["Shell: execute()"]
    S --> N["Notifier"]
    S --> R["Repository"]
    S --> A["Audit Log"]

    style C fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style S fill:#fff3e0,stroke:#e65100,stroke-width:2px
```

### When Trait Abstraction Is Justified

Use trait-based abstraction (`&dyn Trait` or generics) when:

- The core genuinely has **multiple runtime backends** (not "for testing" — that's
  what dependency rejection solves).
- You're writing a **library** consumed by others who provide implementations.

Even then, keep traits small (ISP) and prefer generic parameters over trait objects
for better inlining.

---
