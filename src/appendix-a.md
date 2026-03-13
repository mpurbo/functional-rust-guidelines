## Appendix A: Crate Recommendations

| Purpose | Crate | Notes |
|---------|-------|-------|
| Error handling (core) | `thiserror` | Derive `Error` for domain enums |
| Error handling (shell) | `anyhow` | Convenient `Result<T>` for shell code |
| Decimal math | `rust_decimal` | Avoid floating-point for financial amounts |
| Serialization | `serde` + `serde_json` | Derive-based, composable |
| Date/Time | `chrono` or `time` | Inject `now` from the shell |
| Async runtime | `tokio` | Shell only — core stays sync and pure |
| Parallel iterators | `rayon` | Drop-in `.par_iter()` for CPU-bound work |
| CLI parsing | `clap` | Declarative derive-based argument parsing |
| Tracing | `tracing` | Structured logging; acceptable as benign side effect |
| Property testing | `proptest` | Excellent for testing pure functions with generated inputs |
| Snapshot testing | `insta` | Snapshot-based regression tests (`cargo-insta` CLI) |
| Linting | `clippy` (built-in) | Configure via `[workspace.lints.clippy]` — see Appendix D |
| Pipe / tap | `tap` | Pipe and tap operators for pipeline readability — see Appendix C |
| Iterator extensions | `itertools` | Extended pipeline combinators — see Appendix C |

---
