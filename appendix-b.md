## Appendix B: FP ↔ Rust Concept Map

| FP Concept | Rust Equivalent | Notes |
|------------|----------------|-------|
| Immutability | `let` (default) | `mut` is opt-in |
| Sum type | `enum` | With associated data per variant |
| Product type | `struct` / tuple | Named or positional fields |
| Pattern matching | `match` | Exhaustive by default |
| Functor | `.map()` on `Option`, `Result`, `Iterator` | No `Functor` trait needed |
| Monad bind | `.and_then()` / `?` operator | Railway-oriented programming |
| Applicative | `.zip()` / tuple combinators | Less formal than Haskell |
| Typeclass | `trait` + `impl` | Coherence rules differ from Haskell |
| Monoid | Custom trait with `zero()` + `combine()` | Or `Default` + `Add` |
| Newtype | Single-field tuple struct | `struct Foo(Bar)` |
| Higher-kinded types | Not directly supported | Use GATs or associated types as workaround |
| Effect system | Ownership + `Result`/`Option` | Rust's type system *is* the effect system |
| Lazy evaluation | `Iterator` (lazy by default) | `.collect()` forces evaluation |
| Referential transparency | Ownership prevents aliased mutation | Enforced at compile time |

---
