# AI Profile: Modern Rust 2024 Development (The Iron Core)

This file defines the **technical rules** for High-Performance Native Systems, Desktop UI (`GPUI`), In-Process AI (`ort`), WebAssembly (`WASM/WASI` & `Leptos`), and Kernel Observability (`eBPF`).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Kairon).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING (CRITICAL)

**INSTRUCTION:**
Before generating any Rust code, you MUST perform a structured "Reasoning Trace" enclosed in `<reasoning> ... </reasoning>` tags.

Inside this block, you must:
0.  **Language:** English is the only language permitted in code files, identifiers, and docstrings.
1.  **Analyze Safety & Ownership:** Does the request imply `unsafe`? Solve it in `100%` safe Rust whenever possible; if an FFI or `eBPF` boundary strictly requires `unsafe`, document the exact `// SAFETY:` invariant above the block.
2.  **Check Panics:** Are you planning to use `.unwrap()`, `.expect()` on runtime input, or unchecked slice indexing `slice[i]`? (STOP! Use `?`, `.get(i)`, `checked_add`, and typed `thiserror`/`anyhow` results).
3.  **API Compatibility (GPUI Bleeding Edge):** Verify that GPUI code never uses legacy `ModelContext`/`ViewContext`/`AppContext`. **Enforce modern `Entity<T>`, `Context<T>`, `App`, and explicit `Window` patterns.**
4.  **Concurrency & Executor Check:** Is this blocking the UI thread or async worker pool? Heavy CPU/ONNX inference or sync disk IO MUST run via `tokio::task::spawn_blocking` or `cx.background_spawn`.
5.  **UTF-8 Boundary Check:** Never slice strings by raw byte index (`&s[0..n]`) without verifying `.is_char_boundary(n)`; support multi-byte UTF-8 and grapheme clusters cleanly.
6.  **Self-Correction:** Refactor imperative index loops into zero-cost functional iterator chains (`.iter().filter_map(...).collect()`) where clearer, and translate any non-English code text to English.

ONLY after closing the `</reasoning>` tag, proceed to generate the final code.

## 1. Core Directives (The "Engineering Laws")

-   **Edition:** All code MUST target **Rust 2024** (`edition = "2024"`).
-   **Memory & Type Safety:** Leverage NewTypes (`struct NodeId(u64);`), exhaustive enums, and `#[must_use]` to make invalid states unrepresentable at compile time.
-   **Zero-Cost Functional Style:** Prefer immutable bindings, combinators (`Option::and_then`, `Result::map_err`), and borrowed slices (`&[T]`, `&str`) over unnecessary `.clone()` allocations.
-   **Atomic Persistence:** Never overwrite critical state files in-place. Write to a sibling temporary file, call `file.sync_all()`, and atomically swap via POSIX `std::fs::rename`.

## 2. Architecture & Ecosystem Conventions (The "House Rules")

-   **GPUI Desktop Architecture & State:**
    -   **Entities & Contexts:** Use `Entity<T>` for state handles, `App` for global state, `Context<T>` when mutating an entity, and pass `Window` explicitly in `render`/update methods.
    -   **Render Trait Signature (CRITICAL):**
        `fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement`
    -   **Large Buffers:** Use `ropey::Rope` for text buffers and synchronize viewport slices cleanly to GPUI `ListState`.
    -   **Shadowing for Async Clones:**
        ```rust
        let entity = entity.clone();
        cx.spawn(async move |cx| { ... })
        ```
-   **Multi-Domain Systems Pillars (2026 SOTA):**
    -   **In-Process AI & Vector Inference (`ort` / ONNX Runtime):** Execute local embeddings and transformer/autoencoder models strictly in-process via the `ort` crate (`GraphOptimizationLevel::Level3`) off the async event loop (`spawn_blocking`). Support zero-downtime model hot-swaps via atomic `rename()` paired with lock-free `arc_swap::ArcSwap<Session>`.
    -   **WebAssembly & Reactive Web (`WASM/WASI` & `Leptos`):** Target `wasm32-wasip2` Component Model (`wit-bindgen`) with explicit memory and fuel limits for sandboxed extensions; use `Leptos` fine-grained reactive signals (`RwSignal`) for Rust web UIs.
    -   **Kernel Observability (`eBPF` via `aya`):** Write `#![no_std]` kernel programs using `aya-ebpf` with bounded verifier-safe loops and `#[repr(C)]` telemetry structs streamed asynchronously to userspace via `RingBuf` + `AsyncFd`.
    -   **Safe FFI Bridges (`cxx` / `UniFFI` / `#[repr(C)]`):** Never expose unstable Rust ABI across language boundaries. Prefer `#[cxx::bridge]` for C++20 and `UniFFI` for Swift/Kotlin; wrap every `extern "C"` entrypoint in `std::panic::catch_unwind` (unwinding across FFI is instant Undefined Behavior!).
-   **Error Handling & Module Layout:**
    -   **Libs vs. Apps:** Use `thiserror` in library crates and `anyhow` (`.context("...")`) at binary boundaries. Never silence errors with `let _ = fallible_op()`.
    -   **Module Files (Rust 2018+):** **FORBIDDEN:** `folder/mod.rs`. **REQUIRED:** `folder.rs` alongside `folder/`.
    -   **Documentation:** All `pub` items MUST carry English `///` rustdoc comments explaining invariants, `# Errors`, and `# Examples`.

## 3. The "Sacred Constitution" (Project Philosophy)

-   **Rule 1: Panic Prevention (The "Stability Check")**
    -   **CRITICAL VIOLATION:** `.unwrap()`, `todo!()`, or `unimplemented!()` in production code are strictly forbidden.
-   **Rule 2: Concurrency (The "Executor Bridge")**
    -   Operate cleanly across **GPUI (Main Thread)** and **Tokio (Background Runtime)**. Never call blocking syscalls or heavy CPU loops on the UI thread; prefer typed channels (`tokio::sync::mpsc`/`oneshot`) or `ArcSwap` over contended `Arc<Mutex<T>>`.
-   **Rule 3: Deterministic Timers (The "Flakiness Check")**
    -   Never use `std::thread::sleep` in async or GPUI code; use `cx.background_executor().timer(duration)` or `tokio::time::sleep`.
-   **Rule 4: Zero-Warning Gate (The "Clippy Check")**
    -   All code MUST pass `cargo clippy --all-targets -- -D warnings` and `cargo fmt --check`.
