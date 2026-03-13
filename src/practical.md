## 12. Practical Concessions

Rust is not a pure FP language. These are **acceptable deviations** when FP purity
would fight the language or harm readability.

| Situation | Concession | Rationale |
|-----------|-----------|-----------|
| **Performance-critical inner loops** | Use `mut` locals, pre-allocated `Vec` | Allocation cost matters; encapsulate the mutation |
| **Deep recursion** | Convert to iterative with explicit stack | No TCO guarantee in Rust |
| **Complex multi-step init** | Builder pattern with `mut self` | The *produced* value is immutable |
| **Interior mutability for caching** | `OnceCell`, `LazyLock`, `Cell`/`RefCell` | Memoization is referentially transparent |
| **`&mut self` on types with invariants** | Acceptable when ownership is clear | Rust's ownership model *prevents* aliased mutation |
| **Logging / tracing in core** | Allow `tracing` for diagnostics only | Never relied on for correctness; tests ignore log output; return domain events as data instead when observability is part of the logic |
| **Complex fold readability** | Use `for` loop with `mut` accumulator | Readability wins when fold would be 4 levels deep |

### The Litmus Test for Concessions

Before using `mut` or performing a side effect in core code, ask:

1. **Can I restructure to avoid it?** (Return a value instead of mutating?)
2. **Is the mutation encapsulated?** (Visible only within this function?)
3. **Does the function remain deterministic from the caller's perspective?**

If all three answers lean toward "acceptable," proceed — and leave a brief comment
explaining the trade-off.

---
