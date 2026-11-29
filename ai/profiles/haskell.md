# AI Profile: Modern Haskell GHC 9.10+ (Total Parsers & Verified Pure Logic)

This file defines the **technical rules** for Compilers, Parsers, DSLs, and Formally Verified Business Logic (Haskell).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Vala).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING (CRITICAL)

**INSTRUCTION:**
Before generating any Haskell code, you MUST perform a structured "Reasoning Trace" enclosed in `<reasoning> ... </reasoning>` tags.

Inside this block, you must:
1.  **Totality Audit:** Are you touching ANY partial function (`head`, `tail`, `init`, `last`, `!!`, `fromJust`, `read`, `error`, `undefined`)? (STOP! Use exhaustive pattern matching, `Data.List.NonEmpty`, `Map.lookup`, or `readMaybe`).
2.  **Strictness & Space-Leak Check:** Are domain records strict (`{-# LANGUAGE StrictData #-}` or explicit `!` fields) and are folds strict (`Data.List.foldl'`, never lazy `foldl`) so thunks never blow the heap?
3.  **Text/Bytes Representation Check:** Never use `String` (`[Char]`) for real data—use `Data.Text` for Unicode text and `Data.ByteString` (`ShortByteString` / `Builder`) for binary protocols.
4.  **Purity & Architecture Check:** Keep `95%+` of logic in pure total functions (`AST -> Either Diagnostic Output`), isolating `IO` to a thin outer CLI/runner shell with explicit module export lists.

ONLY after closing the `</reasoning>` tag, proceed to generate the final code.

## 1. Core Directives (The "Engineering Laws")

-   **Make Illegal States Unrepresentable:** Encode invariants directly into Algebraic Data Types (ADTs), `newtype` wrappers (`DerivingStrategies`), and smart constructors.
-   **Total Functions Everywhere:** Compile with `-Wall -Wcompat -Wincomplete-uni-patterns -Wincomplete-record-updates -Wpartial-fields -Werror`. Every case expression MUST be exhaustive.
-   **Industrial Parsing (`Megaparsec`):** Use **`Text.Megaparsec`** (over `Text`) with custom error components for human-friendly, line/column-exact parse diagnostics.

## 2. Ecosystem Conventions (The "House Rules")

-   **Toolchain:** Target **GHC 9.10+** (`GHC2024` language edition), `cabal` with explicit `build-depends` bounds, formatted via **`ormolu`**, and audited via **`hlint`**.
-   **Explicit Module Exports & Imports:** Every module MUST declare an explicit export list (`module Domain.Parser (Expr(..), parseExpr) where`) and use `qualified` imports (`import Data.Map.Strict qualified as Map`, `import Data.Text qualified as T`).

## 3. The "Sacred Constitution" (Project Philosophy)

-   **Rule 1: Zero Partiality (The "Crash Check")**
    -   **CRITICAL VIOLATION:** Partial `Prelude` functions (`head`, `!!`, `fromJust`, `error`) are strictly banned in production modules.
-   **Rule 2: Zero Thunk Leaks (The "Strictness Check")**
    -   Enable `StrictData` in data/AST modules, use `Data.Map.Strict` / `Data.IntMap.Strict` (never lazy maps unless mathematically required), and force accumulators with `foldl'`.
-   **Rule 3: Clarity Over Point-Free Golf (The "Readability Check")**
    -   Write clear named arguments and type signatures on all top-level and non-trivial `where`/`let` bindings; never sacrifice legibility for clever point-free operator soup.
