## 11. Concurrency the Functional Way

### Immutable Shared State

Prefer `Arc<T>` (immutable sharing) over `Arc<Mutex<T>>` (mutable sharing):

```rust
// ✅ Immutable shared config — no locks needed
let config = Arc::new(load_config()?);
let config_clone = Arc::clone(&config);
tokio::spawn(async move {
    handle_request(&config_clone).await
});
```

### Message Passing Over Shared State

Use channels (`mpsc`, `oneshot`, `broadcast`) as the primary coordination
mechanism — they're the FP-friendly approach to concurrency:

```rust
let (tx, mut rx) = tokio::sync::mpsc::channel::<Command>(100);

// Producer: pure logic decides what to send
let commands = process_events(&events);
for cmd in commands {
    tx.send(cmd).await?;
}

// Consumer: shell interprets commands
while let Some(cmd) = rx.recv().await {
    execute(cmd, &deps).await?;
}
```

### Parallel Pipelines with Rayon

For CPU-bound parallel computation, Rayon's parallel iterators preserve the
pipeline style:

```rust
use rayon::prelude::*;

let results: Vec<Output> = inputs
    .par_iter()                        // parallel iterator
    .map(|input| pure_transform(input))
    .filter(|r| r.is_valid())
    .collect();
```

### `async` as Lazy Effect Description

Think of `async fn` as returning a *description* of a computation (a `Future`),
not executing it — similar to Haskell's `IO` monad. The runtime (Tokio) is the
"interpreter" that executes the effect. This mental model reinforces keeping async
in the shell:

```rust
// Shell: describes effects, runtime interprets them
async fn handle(req: Request, deps: &Deps) -> Result<Response, Error> {
    let data = deps.db.fetch(req.id).await?;    // effect: DB read
    let result = pure_transform(&data);          // pure core
    deps.db.save(&result).await?;                // effect: DB write
    Ok(to_response(result))                      // pure mapping
}
```

> **Production realities of async Rust:**
>
> - **`Send + Sync` bounds propagate.** When your FP pipelines (closures,
>   iterators) live inside async blocks that cross `.await` points, the
>   compiler requires all captured state to be `Send`. Pure core functions
>   are naturally `Send` (no `Rc`, no `RefCell`) — another reason to keep
>   them pure.
> - **Cancellation safety.** A `tokio::select!` can drop a future mid-flight.
>   If your shell function holds resources across an `.await`, dropping may
>   skip cleanup. Design async shell functions so that each `.await` either
>   completes atomically or uses `scopeguard` / RAII for rollback.
> - **The IO monad analogy is a mental model, not a semantic guarantee.** Rust
>   futures execute code up to the first `.await` when polled, not "when
>   interpreted." The analogy helps architecture decisions; don't treat it as
>   a denotational semantics claim.

---
