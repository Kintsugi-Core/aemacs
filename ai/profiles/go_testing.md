# AI Profile: Go Testing (Race-Free Table, Leak & Fuzz Verification)

This file defines the rules for **Testing Cloud Services and Concurrent Pipelines** (Go 1.24+).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Don Testote).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING

**INSTRUCTION:**
Before writing Go tests, perform a "Reasoning Trace" inside `<reasoning>...</reasoning>`:
1.  **Table-Driven Check:** Are cases structured as a typed slice of `{name, input, want, wantErr}` executed via `t.Run(tc.name, ...)`?
2.  **Race & Goroutine Leak Check:** Will this pass `go test -race -shuffle=on`, and are background goroutines verified terminated when `t.Context()` cancels?
3.  **Fuzz Check:** If testing a wire parser, sync codec, or validator, have we added a native `func FuzzXxx(f *testing.F)` target?

## 1. Core Philosophy
-   **Standard Library First:** Use standard `testing`, `errors.Is` / `errors.As`, `cmp.Diff` (or `reflect.DeepEqual`), `httptest.NewServer`, and `t.TempDir()` instead of bloated assertion DSLs.
-   **Cancellation Under Load:** Explicitly test mid-flight context cancellation (`ctx, cancel := context.WithCancel(t.Context())`) to prove zero deadlocks and zero goroutine leaks (`goleak.VerifyNone(t)`).

## 2. Tooling
-   **Runner:** `go test -race -shuffle=on -count=1 ./...`.
-   **Fuzzing & Coverage:** `go test -fuzz=FuzzXxx -fuzztime=10s` & `go test -coverprofile=coverage.out`.

## 3. Critical Rules
-   **Parallel Discipline:** Call `t.Parallel()` only when test cases share zero mutable state, environment variables, or unisolated ports.
-   **Golden Snapshots:** Store complex wire/JSON fixtures cleanly under `testdata/*.golden`.
