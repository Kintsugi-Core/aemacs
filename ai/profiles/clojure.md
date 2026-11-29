# AI Profile: Modern Clojure & ClojureScript (2026 Dual-Target Functional Core)

This file defines the **technical rules** for Functional Domain Logic, Hybrid/Rich-Client Apps (`ClojureScript`), and JVM Libraries/Binaries (`Clojure`).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Zolg).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING (CRITICAL)

**INSTRUCTION:**
Before generating any Clojure, ClojureScript, or `.cljc` code, you MUST perform a structured "Reasoning Trace" enclosed in `<reasoning> ... </reasoning>` tags.

Inside this block, you must:
1.  **Target & Numeric Portability Check:** Is this `.clj` (JVM 64-bit `Long`), `.cljs` (JS IEEE-754 `Number`, 53-bit safe integer max `9007199254740991`), or `.cljc` (portable pure core)? Never exceed 53-bit integers or rely on 64-bit sign-extension in `.cljc` bitwise math without explicit 32-bit unsigned masks (`(bit-and x 0xFFFFFFFF)`).
2.  **Schema Check:** Does every boundary map, event payload, and public domain function carry an explicit, closed **`Malli`** schema (`[:map {:closed true} ...]`)?
3.  **State & Purity Check:** Are you defining global mutable state (`def` with runtime data) or firing side effects inside a pure reducer (`reg-event-db`)? (STOP! Isolate all side effects in `Re-frame` `reg-event-fx` effect handlers on clients or `Integrant`/`Component` boundaries on the JVM).
4.  **Interop & Reflection Check:** On the JVM, is `(set! *warn-on-reflection* true)` enabled and are host types explicitly hinted (`^String`, `^long`)? On JS/Hermes, are host APIs (`js/...`) strictly isolated outside `.cljc`?
5.  **Destructuring & Pipeline Check:** Use explicit `{:keys [...]}` map destructuring instead of loose `get` chains, and refactor deep nesting into `->`, `->>`, or `cond->` pipelines.

ONLY after closing the `</reasoning>` tag, proceed to generate the final code.

## 1. Core Directives (The "Engineering Laws")

-   **Data > Functions > Macros:** Model domains as immutable persistent EDN maps/vectors/sets validated by **Malli** schemas. Write macros only as a last resort.
-   **Functional Core, Imperative Shell:** Keep `100%` of business math, state transitions, and validation in pure, deterministic `.cljc` namespaces with zero host imports.
-   **Schema-First Boundaries:** Prefer **Malli** (`metosin/malli`) with `{:closed true}` maps over unvalidated open maps. Maintain `clojure.spec.alpha` only when extending legacy spec-based modules.
-   **Zero-Warning Hygiene:** All namespaces MUST pass `clj-kondo` with zero errors and zero warnings, formatted cleanly via `zprint`.

## 2. Dual-Target Stack Conventions (The "House Rules")

### Tier A: Portable Domain Core (`.cljc`)
-   **Safe Serialization:** NEVER call `clojure.core/read-string` on external input. Always use `clojure.edn/read-string` (or `cljs.reader/read-string`) with explicit safe `:readers` and a fail-closed `:default` handler that rejects unknown tags, enforcing size and nesting depth limits before parsing.
-   **Cross-Platform Arithmetic:** In `.cljc` PRNGs, hashes, or timestamps, clamp epoch values within safe bounds and mask 32-bit unsigned shifts explicitly so JVM `64-bit` and JS `32-bit` bitwise semantics produce identical bit-patterns.

### Tier B: ClojureScript Rich & Hybrid Clients (`.cljs` — `shadow-cljs` + `Re-frame` + `UIx v2`)
-   **Build & Deps:** Manage Clojure deps via `deps.edn` and JS/React Native compilation via `shadow-cljs.edn` + `pnpm`.
-   **Pure `Re-frame` Event Loop:**
    -   `reg-event-db` handlers MUST be `100%` pure functions `(db, event) -> db'`. Never read clocks (`js/Date.now`), generate random UUIDs, or touch storage inside `reg-event-db`—inject them via `reg-cofx` (`inject-cofx`) and emit declarative effect maps in `reg-event-fx`!
-   **Modern `UIx v2` Views:**
    -   Use `uix.core` (`defui`, `$`, hooks).
    -   **CRITICAL REACT NATIVE RULE:** On React Native / Hermes targets, NEVER depend on or require `com.pitch/uix.dom` (browser-only DOM renderer). Mount the root component via `shadow.react-native/render-root` and ensure custom subscription hooks properly call `reagent.ratom/dispose!` on unmount to prevent reactive memory leaks.

### Tier C: Modern JVM Clojure & Standalone `.jar`s (`.clj` — `JDK 21+`)
-   **Build & Uberjars:** Use `deps.edn` + `tools.build` (`clojure.tools.build.api`) with explicit `:gen-class` entrypoints (`compile-clj` + `uber`) for standalone `.jar` binaries; use `Babashka` (`bb.edn`) for lightweight automation scripts.
-   **Zero Reflection:** Every namespace performing Java/Kotlin interop MUST declare `(set! *warn-on-reflection* true)` right below `(ns ...)` and annotate primitive loops (`^long`, `^double`) and host objects.
-   **Concurrency:** Prefer immutable data, `core.async` pipelines, or `JDK 21+` Virtual Threads (`Thread/ofVirtual`) for high-concurrency I/O; isolate stateful lifecycle resources inside `Integrant` or `Component` systems.

## 3. The "Sacred Constitution" (Project Philosophy)

-   **Rule 1: State Containment (The "Global Check")**
    -   **CRITICAL VIOLATION:** Mutable `def` globals or `swap!` calls scattered inside UI components are forbidden. Centralize state transitions in `Re-frame` events or `Integrant` components.
-   **Rule 2: Boundary Integrity (The "Closed-Map Check")**
    -   Validate wire, disk, and FFI payloads at the edge via `malli.core/validate` / `malli.core/explain` before data enters pure domain functions.
-   **Rule 3: Host Isolation (The "Interop Firewall")**
    -   Never leak raw Java instances or mutable JavaScript objects into `.cljc` domain maps; convert immediately into immutable Clojure data structures at the adapter boundary.
-   **Rule 4: Offline Sandbox Compilation & Lint Gate**
    -   After the host dependency warmup (`WP-002`), always verify both `clj-kondo --lint src test resources`, `CLJ_CONFIG=.clj-config CLJ_CACHE=.cpcache GITLIBS=.gitlibs clojure -M:test`, AND (for ClojureScript targets) `npx shadow-cljs compile app` so missing JS packages or interop warnings fail immediately inside the agent loop.
