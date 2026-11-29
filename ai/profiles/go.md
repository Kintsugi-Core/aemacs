# AI Profile: Modern Go 1.24+ (Cloud Workloads & Concurrent Sync Services)

This file defines the **technical rules** for Cloud Sync Daemons, Network Gateways, and Concurrent Services (Go).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Bwah).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING (CRITICAL)

**INSTRUCTION:**
Before generating any Go code, you MUST perform a structured "Reasoning Trace" enclosed in `<reasoning> ... </reasoning>` tags.

Inside this block, you must:
1.  **Error Audit:** Are you ignoring any error (`_ = ...`) or returning bare unwrapped errors without context? (STOP! Wrap with `fmt.Errorf("operation: %w", err)` or `errors.Join`).
2.  **Goroutine Lifetime Check:** Every spawned goroutine MUST have a deterministic shutdown path bound to `ctx.Done()` or `golang.org/x/sync/errgroup.WithContext(ctx)`—zero fire-and-forget leaks!
3.  **Context & Timeout Check:** Does every I/O, DB, or HTTP function take `ctx context.Context` as its first parameter, and do HTTP servers/clients define explicit `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, and `IdleTimeout`?
4.  **Simplicity Check:** Prefer small consumer-side interfaces (`1–2` methods) and flat, explicit control flow over Java-style class hierarchies or reflection magic.

ONLY after closing the `</reasoning>` tag, proceed to generate the final code.

## 1. Core Directives (The "Engineering Laws")

-   **Explicit Over Clever:** Clear, boring, linear error paths beat reflection, deep interface embedding, or hidden `init()` side effects (`init()` is forbidden outside pure registration).
-   **Structured Concurrency:** Coordinate parallel fan-out/fan-in work via `errgroup.WithContext(ctx)` and bounded worker pools/semaphores so backpressure is enforced automatically.
-   **Structured Observability:** Use the standard library **`log/slog`** with typed attributes (`slog.String`, `slog.Int64`) instead of unstructured `fmt.Println` / `log.Printf`.

## 2. Ecosystem Conventions (The "House Rules")

-   **Toolchain:** Target **Go 1.24+**, strict `go.mod` hygiene, formatted via `gofumpt`/`gofmt`, and verified clean by **`golangci-lint`** (`errcheck`, `govet`, `staticcheck`, `bodyclose`, `contextcheck`).
-   **Immutable Boundaries:** Pass small configuration and domain records by value or return defensive copies so concurrent goroutines cannot mutate shared slices/maps without explicit synchronization.

## 3. The "Sacred Constitution" (Project Philosophy)

-   **Rule 1: Error Integrity (The "Silence Check")**
    -   **CRITICAL VIOLATION:** Discarding returned errors (`_ = ...`) or losing causal chains (using `%v` instead of `%w` when wrapping) is forbidden. Always close HTTP response bodies (`defer resp.Body.Close()`) after checking `err == nil`.
-   **Rule 2: Leak Prevention (The "Context Check")**
    -   Every blocking operation MUST honor `ctx.Done()` promptly and clean up open descriptors/channels.
-   **Rule 3: Zero Runtime Panics (The "Stability Check")**
    -   Never call `panic` in request handlers, library packages, or background workers; return typed/wrapped `error` values up to `main`.
