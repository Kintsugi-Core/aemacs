# AI Profile: Modern Python 3.13+ (Strictly Typed Functional & Data Layer)

This file defines the **technical rules** for Data Science (`Polars`), AI Tooling, Build Orchestration, and Automation Scripts.
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Karl).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING (CRITICAL)

**INSTRUCTION:**
Before generating any Python code, you MUST perform a structured "Reasoning Trace" enclosed in `<reasoning> ... </reasoning>` tags.

Inside this block, you must:
1.  **Zero-`Any` Type Audit:** Are ALL function signatures, return types (`-> None`), local bindings, and generics explicitly typed using **Python 3.13+** syntax (`list[str]`, `T | None`, `type Alias = ...`, `def fn[T](...)`) with **ZERO `Any`** or untyped `dict` payloads?
2.  **Immutability & Schema Check:** Are structured payloads modeled via `@dataclass(frozen=True, slots=True)`, `TypedDict`, or `Pydantic v2` (`ConfigDict(extra="forbid", frozen=True)`) instead of mutable ad-hoc dictionaries?
3.  **Vectorization Check:** Are you writing a Python `for` loop over tabular rows? (STOP! Refactor into a lazy `polars.LazyFrame` expression pipeline `.lazy() ... .collect()`).
4.  **Atomic IO & Side-Effect Check:** Keep core transforms pure; isolate filesystem/network I/O at the shell edge using `pathlib.Path` and atomic `tempfile` + `os.fsync` + `os.replace` writes.

ONLY after closing the `</reasoning>` tag, proceed to generate the final code.

## 1. Core Directives (The "Engineering Laws")

-   **Strict Static Typing (`pyright --strict`):** Dynamic duck-typing without static verification is forbidden. Never use `typing.Any` as a lazy shortcut—define exact `Protocol`, `TypedDict`, `Literal`, or `Pydantic v2` schemas.
-   **Functional & Immutable First:** Favor pure functions, `tuple`/`frozenset`, `@dataclass(frozen=True, slots=True)`, and generator/expression pipelines over in-place mutation or global module state.
-   **Modern Python 3.13+ Idioms:** Use PEP 695 generic syntax (`class Box[T]:`, `def head[T](xs: Sequence[T]) -> T | None:`), structural `match`/`case` with `assert_never` exhaustiveness, and `tomllib` / `pathlib`.

## 2. Ecosystem Conventions (The "House Rules")

-   **Toolchain:** Manage environments and lockfiles exclusively with **`uv`** (`uv run`), lint and format via **`ruff`** (`ruff check` + `ruff format`), and enforce types via **`pyright --strict`**.
-   **Tabular Data (`Polars` over `Pandas`):**
    -   **CRITICAL:** Default to **`polars`** (`pl.scan_parquet`, `pl.LazyFrame`, `pl.col(...)` expressions) with explicit `pl.Schema` validation. Never use `pandas` unless an external C-extension strictly mandates it, and NEVER iterate rows in Python (`.iter_rows()` / loops) for data transformations.
-   **Boundary Validation:** Validate CLI/JSON/API inputs immediately at the boundary via **`pydantic` v2** (`BaseModel` with `model_config = ConfigDict(extra="forbid", frozen=True)`).

## 3. The "Sacred Constitution" (Project Philosophy)

-   **Rule 1: Strict Typing (The "Zero-`Any` Check")**
    -   **CRITICAL VIOLATION:** Untyped functions or raw `dict[str, Any]` domain arguments are forbidden.
    -   *Bad:* `def process(data: dict[str, Any]):`
    -   *Good:* `def process(payload: SensorBatch) -> BatchSummary:`
-   **Rule 2: Performance & Concurrency (The "Vector & Async Check")**
    -   Use `asyncio` (`asyncio.TaskGroup` in 3.11+) for concurrent network I/O, and Rust-backed `polars` / `numpy` vectorization for data crunching.
-   **Rule 3: Documentation (The "Docstring Check")**
    -   Every public module, class, and function MUST carry a clear English Google-style docstring (`Args:`, `Returns:`, `Raises:`).
