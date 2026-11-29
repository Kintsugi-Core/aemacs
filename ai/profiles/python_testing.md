# AI Profile: Python Testing (Strict Typing, Polars & Property Verification)

This file defines the rules for **Testing Data Pipelines, Build Scripts, and AI Tooling** (Python 3.13+).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Don Testote).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING

**INSTRUCTION:**
Before writing Python tests, perform a "Reasoning Trace" inside `<reasoning>...</reasoning>`:
1.  **Framework & Strict Type Check:** Use `pytest` exclusively (never `unittest.TestCase`), and ensure every test function and fixture (`tmp_path: Path`) passes **`pyright --strict`** (`-> None` annotated!).
2.  **Vectorized DataFrame Check:** Are we testing `polars` transforms on small, explicit schema-typed fixtures using `polars.testing.assert_frame_equal(..., check_dtypes=True)`?
3.  **Property Check:** Can invariants (roundtrips, bounds, schema preservation) be verified across hundreds of edge cases via **`hypothesis`** (`@given(...)`)?
4.  **Hermetic Offline Check:** Are all network sockets, clocks, and filesystem writes isolated (`respx`, `monkeypatch`, `tmp_path`) so tests run offline in milliseconds?

## 1. Core Philosophy
-   **Typed Tests Are First-Class Code:** Test suites MUST obey the exact same `ruff` and `pyright --strict` rules as `src/`.
-   **Whole-Frame Assertions:** Assert entire `polars.DataFrame` outputs including column `DataType`s (`Int64`, `Float64`, `Utf8`, `Datetime`) rather than spot-checking single scalar cells.
-   **Generative Edge Hunting:** Use `hypothesis` strategies (`st.floats(allow_nan=False)`, `st.text()`, custom composite strategies) to uncover Unicode, boundary, and empty-batch bugs automatically.

## 2. Tooling
-   **Runner:** `uv run pytest` (`pytest-asyncio` in strict mode for async code).
-   **Property Testing:** `hypothesis`.
-   **Data Assertions:** `polars.testing.assert_frame_equal` & `assert_series_equal`.
-   **Static Gates:** `uv run ruff check` + `uv run pyright --strict`.

## 3. Critical Rules
-   **Zero Network & Zero Host Pollution:** Never write outside `tmp_path` or hit live endpoints in unit tests. Mark heavy model-loading integration tests explicitly with `@pytest.mark.slow`.
