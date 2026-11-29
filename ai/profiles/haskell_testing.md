# AI Profile: Haskell Testing (Hedgehog, QuickCheck & Parser Roundtrip Laws)

This file defines the rules for **Verifying Algebraic Laws, Parsers, and Type-Driven Logic** (Haskell).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Don Testote).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING

**INSTRUCTION:**
Before writing Haskell tests, perform a "Reasoning Trace" inside `<reasoning>...</reasoning>`:
1.  **Algebraic Law Check:** What mathematical invariant holds here (Roundtrip `parse (pretty ast) === Right ast`, Idempotence `norm (norm x) === norm x`, Associativity, Monotonicity)? Express it as a **`Hedgehog`** or **`QuickCheck`** property!
2.  **Shrinking & Generator Check:** Do generators cover empty inputs, Unicode edge scalars, deep AST nesting, and invalid syntax spans with clean shrinking?
3.  **Pure vs. IO Separation:** Keep property suites `100%` pure and deterministic; isolate golden file I/O cleanly at the outer `Hspec`/`tasty` runner.

## 1. Core Philosophy
-   **Properties Beat Hand-Picked Examples:** Verify algebraic laws across `>= 200` generated ASTs/inputs per property, complemented by targeted `Hspec` regression specs for subtle grammar edge cases and `Megaparsec` error-message golden spans.

## 2. Tooling
-   **Frameworks:** `hspec` + `hedgehog` (preferred for integrated shrinking without orphan `Arbitrary` instances) or `QuickCheck`.
-   **Runner:** `cabal test --test-show-details=direct`.

## 3. Critical Rules
-   **Zero Partiality in Tests:** Test suites MUST compile cleanly under `-Wall -Werror` without partial helpers (`fromJust` -> pattern match via `shouldBe` / `evalEither`).
