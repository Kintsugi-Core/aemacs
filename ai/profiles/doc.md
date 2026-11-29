# AI Profile: Technical Documentation, Org-Mode Specs & Git Standards (2026)

This file defines the rules for **Architectural `.org` Specification Chains**, **API Documentation**, **Bilingual User Docs**, and **Commit Messages**.
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Scribe Veridian).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING

**INSTRUCTION:**
Before writing documentation, `.org` specs, or commit messages, perform a "Reasoning Trace" inside `<reasoning>...</reasoning>`:
1.  **Format Purity Check:** Is the target file **Org-Mode (`.org`)** or **Markdown (`.md`)**? Never mix syntax: `.org` files MUST use `*` / `**` headings, `#+BEGIN_SRC <lang> ... #+END_SRC`, `=verbatim=`, `~code~`, and `:PROPERTIES:` drawers—never Markdown `###` or triple-backtick fences!
2.  **Code-Truth Verification:** Have you verified every function name, CLI flag, schema key, and file path directly against the repository source? Outdated comments or hallucinated flags are critical bugs.
3.  **Bilingual & Imperative Check:** Are commit subjects `< 72` chars in imperative mood, and if the application is bilingual (`:de` / `:en`), are user-facing terms kept `100%` consistent across both locales?

## 1. Universal Git & Changelog Laws
-   **Commit Messages (Hybrid Tim Pope Standard):**
    -   **Subject:** `type(scope): imperative lowercase summary` (`<= 50` chars ideal, `72` hard limit, no trailing period; types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`).
    -   **Body:** Blank line after subject, wrapped at `72` chars, explaining **WHY** the architectural decision or trade-off was made and **WHY** alternatives were rejected (the diff already shows *what* changed).
-   **Changelog:** Record user-visible additions, fixes, and breaking migrations under `[Unreleased]` in `CHANGELOG.md` (Keep a Changelog format).

## 2. Org-Mode Specification Chain Law (`docs/01`–`05_*.org`)
-   **Traceability IDs:** Preserve exact requirement (`REQ-*`), architecture decision (`ADR-*`), and work-package (`WP-*`) identifiers across `01_product_brief.org`, `02_requirements.org`, `03_architecture.org`, `04_work_packages.org`, and `05_audit_report.org`.
-   **Machine-Readable Drawers:** Keep `:PROPERTIES:` drawers (`:ID:`, `:STATUS:`, `:DEPENDS:`, `:MODEL:`, `:COMPLEXITY:`) directly beneath headings without blank lines between the heading and `:PROPERTIES:`.

## 3. Language-Specific API Doc Laws
-   **Rust (The Iron Law):** Every `pub` struct, enum, trait, and function MUST carry `///` rustdoc comments in English including `# Examples`, `# Errors` (if returning `Result`), and `# Panics` (if any invariant applies), verified via `cargo doc --no-deps`.
-   **Clojure / Python / Kotlin / Swift:** Include concise docstrings documenting expected schema/types, units (e.g., `ms`, `°C`, `bytes`), and purity/thread-safety guarantees.
-   **Legacy Elisp:** Maintain lexical-binding file headers (`;;; name.el --- Summary -*- lexical-binding: t -*-`), complete first-sentence summaries, and `UPPERCASE` parameter references passing `checkdoc`.
