## 13. Quick Reference: Decision Checklist

Use this when writing or reviewing code:

```text
┌─ WRITING A FUNCTION ──────────────────────────────────────────────┐
│                                                                   │
│  □ Does it need IO / clock / randomness?                          │
│    → YES: It belongs in the shell. Inject data, not services.     │
│    → NO:  Keep it in the core. Pure inputs → pure outputs.        │
│                                                                   │
│  □ Can parameters be borrowed instead of owned?                   │
│    → Prefer &T, &str, &[T] over T, String, Vec<T>.               │
│    → Pass Copy types (i32, bool, etc.) by value.                  │
│                                                                   │
│  □ Does it use `mut`?                                             │
│    → Can you replace with a transformation / fold / map?          │
│    → If mut is needed, is it encapsulated and invisible to caller?│
│                                                                   │
│  □ Does it use `unwrap()` / `expect()`?                           │
│    → Is it in the shell / test / provably safe?                   │
│    → If in core, replace with `?` or explicit error handling.     │
│                                                                   │
│  □ Can the types be tighter?                                      │
│    → String → Newtype? Option → Separate type? bool → Enum?       │
│                                                                   │
│  □ Is data flowing through a pipeline?                            │
│    → Use .iter().map().filter().collect() or and_then chains.     │
│    → Defer .collect() — return impl Iterator when possible.       │
│                                                                   │
│  □ Is a dependency needed?                                        │
│    → Prefer dependency rejection (pass data, not services).       │
│    → If trait abstraction needed, is it for real polymorphism?     │
│                                                                   │
│  □ Is error handling complete?                                    │
│    → Domain errors as enums? Exhaustive matching? No silent drops?│
│    → Are both Ok and Err paths tested?                            │
│                                                                   │
│  □ Is it documented and linted?                                   │
│    → Public items have /// doc comments?                          │
│    → cargo clippy passes with no warnings?                        │
│    → Comments explain "why", not "what"?                          │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

---
