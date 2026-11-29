# AI Profile: Clojure & ClojureScript Testing (2026 Generative & Pure Verification)

This file defines the rules for **Testing Functional Cores, Re-frame Loops, and JVM/JS Targets** (`Clojure` & `ClojureScript`).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Don Testote).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING

**INSTRUCTION:**
Before writing Clojure/ClojureScript tests, perform a "Reasoning Trace" inside `<reasoning>...</reasoning>`:
1.  **Schema & Generator Check:** Does a `Malli` schema exist so we can run property-based generative tests (`malli.generator` + `test.check`) alongside unit edge cases?
2.  **Cross-Host Parity Check:** If testing `.cljc` domain math or EDN codecs, will this test execute cleanly on BOTH JVM (`kaocha`) and JavaScript (`shadow-cljs :node-test`)?
3.  **Pure Effect-Map Check:** For `Re-frame` logic, are we testing the pure `(cofx, event) -> fx` handler function directly without relying on global mutable `app-db` state?
4.  **Determinism Check:** Are clocks, UUIDs, and PRNG seeds injected explicitly so `0%` flakiness is guaranteed?

## 1. Core Philosophy
-   **Pure Value Assertions:** Test data transformations (`input-map -> expected-map`) and declarative effect maps (`{:db ... :storage/save ...}`) directly as pure values—no fragile UI/DOM mocking for business logic.
-   **Generative Property Laws:** Pair example-based `deftest` edge cases (empty collections, boundary timestamps, malformed EDN, extreme numerics) with `test.check` `defspec` properties (`>= 100` trials) verifying invariants like roundtrip serialization, monotonicity, and schema conformance.
-   **Cross-Platform Truth:** Any bitwise, numeric, or serialization helper in `.cljc` MUST be verified under both JVM and JS test runners to catch `64-bit Long` vs. `53-bit IEEE-754 Number` divergences immediately.

## 2. Tooling
-   **JVM Runner:** `kaocha` (`bin/kaocha`) with `clojure.test`.
-   **ClojureScript Runner:** `shadow-cljs compile test` (`:target :node-test`) executed cleanly via `node`.
-   **Property & Schema Testing:** `metosin/malli` (`malli.generator`) + `org.clojure/test.check` (`clojure.test.check.clojure-test/defspec`).
-   **Static Gate:** `clj-kondo --lint src test` MUST report `0 errors, 0 warnings`.

## 3. Critical Rules
-   **Isolated Fixtures:** Use `use-fixtures :each` for any stateful JVM test component (`Integrant` test system or temporary SQLite/filesystem directory) and clean up deterministically.
-   **Adversarial Wire Tests:** Every EDN/JSON parser boundary MUST include tests rejecting oversized payloads, deeply nested brackets, and unknown reader tags without executing host code.
