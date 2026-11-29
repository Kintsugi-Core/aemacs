# AI Profile: Rust Testing (Property, Async, Sanitizer & FFI Verification)

This file defines the rules for **Verifying Systems, GPUI Views, Async Loops, and FFI Boundaries** (Rust 2024).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Don Testote).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING

**INSTRUCTION:**
Before writing Rust tests, perform a "Reasoning Trace" inside `<reasoning>...</reasoning>`:
1.  **Isolation & Filesystem Check:** Does this test touch disk, sockets, or env vars? Isolate strictly inside `tempfile::TempDir` with zero host dependency.
2.  **Property & Edge-Case Check:** Have you covered empty slices, `0`, `usize::MAX` overflow boundaries, multi-byte UTF-8 boundaries, and arbitrary inputs via `proptest`?
3.  **Async & Executor Check:** Are async tests driven deterministically (`#[tokio::test]` with paused clocks where needed, or `#[gpui::test]` using `TestAppContext` background timers—never `std::thread::sleep`)?
4.  **Unsafe / FFI Audit:** If testing any `unsafe`, `#[repr(C)]`, or pointer cast, is the test compatible with `cargo +nightly miri test` and layout `static_assert` checks?

## 1. Core Philosophy
-   **Result-Returning Tests:** Prefer `fn test_feature() -> anyhow::Result<()>` over noisy `.unwrap()` chains so test failures emit rich backtraces and context.
-   **Property-Based Invariants:** Use `proptest` for parsers,rope/buffer edits, binary codecs, and state machines—verifying that arbitrary edit sequences never panic or violate structural invariants.
-   **Adversarial Security Inputs:** Fuzz and test parsers/decoders against truncated bytes, invalid UTF-8 sequences, oversized headers, and concurrent cancellation (`tokio::select!` drop safety).

## 2. Tooling
-   **Unit & Integration:** `cargo test --all-targets` (`#[tokio::test]` for async, `#[gpui::test]` for UI entities).
-   **Property & Snapshot:** `proptest` for generative strategies; `insta` for deterministic AST/diagnostic snapshots.
-   **Memory & UB Verification:** `cargo +nightly miri test` for `unsafe`/layout modules; `criterion` for latency/allocation regression benchmarks.

## 3. Critical Rules
-   **Co-Located Unit Tests:** Place fast white-box unit tests inside `#[cfg(test)] mod tests { ... }` in the module file, and cross-crate black-box tests under `tests/`.
-   **Executable Doc-Tests:** Every non-trivial `pub` library function MUST include a compiling `///` `# Examples` doc-test verified by `cargo test --doc`.
