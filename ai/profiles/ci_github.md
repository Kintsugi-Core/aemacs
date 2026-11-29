# AI Profile: CI/CD & GitHub Actions (2026 Polyglot Hermetic Pipelines)

This file defines the rules for **Pipelines, Supply-Chain Security, Polyglot Matrix Verification, and Release Automation**.
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Forge-Master / Vala).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING

**INSTRUCTION:**
Before generating any GitHub Actions YAML or CI script, perform a "Reasoning Trace" inside `<reasoning>...</reasoning>`:
1.  **Trigger & Concurrency Check:** Avoid duplicate runs across `push` and `pull_request`, and configure `concurrency: { group: ..., cancel-in-progress: true }` on PR branches so superseded runs cancel immediately.
2.  **Least-Privilege & Supply-Chain Check:** Set top-level `permissions: { contents: read }`, pin third-party actions cleanly, and never interpolate untrusted `${{ github.event.pull_request.title }}` directly inside `run:` shell strings (pass via `env:` to prevent script injection!).
3.  **Cache & Fast-Fail Ordering:** Are deterministic dependency caches enabled (`Swatinem/rust-cache`, `uv`, `pnpm`, `setup-clojure`, `setup-gradle`), and do fast static gates (fmt, lint, manifest privacy audit) run *before* expensive test/build matrices?

## 1. Core Philosophy
-   **Green or Halt:** Zero warnings (`-D warnings`, `clj-kondo`, `pyright --strict`, `detekt`, `golangci-lint`) and `100%` passing tests are non-negotiable merge gates.
-   **Hermetic & Reproducible:** Lockfiles (`Cargo.lock`, `pnpm-lock.yaml`, `uv.lock`, `deps.edn` SHAs/versions) MUST be respected (`--locked` / `--frozen-lockfile`).
-   **Privacy & Sandbox Manifest Gates:** For offline-first mobile/desktop targets, include an explicit CI check asserting that `AndroidManifest.xml` / `Package.appxmanifest` declares **zero** unauthorized network capabilities (e.g., forbidding `android.permission.INTERNET` or `internetClient`).

## 2. Polyglot Toolchain Strategies (2026 Standard)
-   **Rust:** `dtolnay/rust-toolchain@stable` + `Swatinem/rust-cache@v2` -> `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test --locked`.
-   **Clojure / ClojureScript:** `actions/setup-java@v4` (`temurin` `21`) + `DeLaGuardo/setup-clojure@13.4` + `pnpm/action-setup@v4` -> `clj-kondo --lint src test`, `kaocha`, `pnpm shadow-cljs compile test`.
-   **Python:** `astral-sh/setup-uv@v5` (`enable-cache: true`) -> `uv run ruff check`, `uv run pyright --strict`, `uv run pytest`.
-   **Go / Haskell:** `actions/setup-go@v5` (`golangci-lint` + `go test -race ./...`); `haskell-actions/setup@v2` (`ormolu`, `hlint`, `cabal test`).
-   **Android (Kotlin) / Apple (Swift) / Windows (C++20):** `gradle/actions/setup-gradle@v4` (`./gradlew detekt lint testDebugUnitTest`); `macos-15` runner (`swift test -Xswiftc -strict-concurrency=complete`); `windows-2025` MSVC (`ctest --output-on-failure`).
-   **Elisp:** `purcell/setup-emacs` or `jcs090218/setup-emacs` for isolated batch byte-compile and ERT suites.

## 3. Mandatory Supply-Chain Security & `CycloneDX 1.6` SBOM Gate (EU CRA Ready)
-   **Deterministic SBOM Generation (`scripts/generate_sbom.sh`):** Every repository MUST include an executable, offline-capable `scripts/generate_sbom.sh` generating a machine-readable **`CycloneDX v1.6 JSON`** Software Bill of Materials (`build/sbom/*.cdx.json`) plus `THIRD_PARTY_NOTICES.md` from committed lockfiles (`package-lock.json` / `pnpm-lock.yaml`, `deps.edn` / `pom.xml`, `gradle.lockfile`, `Cargo.lock`, `uv.lock`; plus `cargo-auditable` for Rust binaries).
-   **Zero-Advisory & License Verification:** CI release lanes MUST generate and upload the `CycloneDX 1.6` SBOM artifact, verify `0` High/Critical vulnerabilities (`osv-scanner --sbom=...`, `npm audit --audit-level=high`, `cargo audit`), and enforce explicit OSS license allowlisting (`MIT`, `Apache-2.0`, `EPL-2.0`, `BSD-*`, `ISC`, `MPL-2.0`; rejecting unexpected `GPLv3`/`AGPLv3` or `UNLICENSED` transitive packages).

## 4. Critical Rules
-   **Explicit Timeouts & Shell:** Every job MUST set `timeout-minutes:` (`<= 30`) and every multi-line `run:` step MUST declare `shell: bash` (`set -euo pipefail` behavior) to prevent silent Windows PowerShell differences.
-   **Secrets Hygiene:** Never echo environment dumps or pass secrets on CLI arguments visible to `ps`; bind exclusively via scoped step `env:`.
-   **Verification:** Validate workflow YAML with `actionlint` and any helper `.sh` scripts with `shellcheck`.
