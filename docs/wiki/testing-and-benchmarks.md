# Testing & Benchmarking

[← Wiki Index](index.md)

## Verification Tiers

Use the lowest tier covering your change while iterating, and run Tier 2 once before committing:

| Tier | When | Commands |
| :--- | :--- | :--- |
| **Tier 0** | Inner edit loop | `cargo test --lib <name>` · `cargo test --test <file> <name>` · `python3 -m unittest scripts/tests/test_<name>.py` |
| **Tier 1** | Pre-handoff / lint | `cargo fmt --all -- --check` · `python3 scripts/check_universal_features.py` · `cargo clippy --release --all-targets --locked -- -D warnings` + Tier 0 tests |
| **Tier 2** | Final gate before commit | Tier 1 + `cargo test --locked` + `cargo test --release --locked` + `cargo build --release --locked` + `python3 -m unittest discover -s scripts/tests -p 'test_*.py'` + `python3 scripts/run_tests.py --self-contained --bato-bin target/release/bato --timeout 180` |
| **Extra (if in scope)** | Feature/GPU/native/refactor | CPU-only (`--no-default-features`), isolated backend matrix (`cuda`, `wgpu`, `hip`, `level-zero`, `metal`), native C ABI fixture (`native/reference/test_abi.c`), or `cmp` vs reference binary for pure refactors |

## CI Workflows (`.github/workflows/`)

- [context-codec.yml](../../.github/workflows/context-codec.yml) — `codec`, `cpu-only`, `isolated-backends` matrix, `native-feature-check` (with C/C++ header syntax + `libbato_test_abi.so`), `apple-metal-build`, and `portable-paths` (macOS + Windows).
- [universal-binaries.yml](../../.github/workflows/universal-binaries.yml) — Builds and smoke-tests the 5 portable OS/arch binaries (`linux-x64`, `linux-arm64`, `windows-x64`, `macos-arm64` + Metal, `macos-x64` + Metal) and publishes tag releases (`v*`).
- [native-all-gpu.yml](../../.github/workflows/native-all-gpu.yml) — Self-hosted SDK runners embedding native HIP + Level Zero libraries.
- [extreme-model-pilot.yml](../../.github/workflows/extreme-model-pilot.yml) — Rigorous Canterbury pilot benchmark on `src/core/cm/**` / `codec.rs` changes.

## Python Tooling & Benchmark Suite (`scripts/`)

All scripts use **Python standard library only** (`python3 3.8+`, see [REQUIREMENTS.md](../../REQUIREMENTS.md)) with unit tests in [scripts/tests/](../../scripts/tests/) and shared library modules in [scripts/bato_tools/](../../scripts/bato_tools/__init__.py).

| Script | Purpose |
| :--- | :--- |
| [scripts/run_tests.py](../../scripts/run_tests.py) | End-to-end CLI round-trip, corruption, nested archive, Unicode/deep-path, and optional copied-corpus tests |
| [scripts/ablate.py](../../scripts/ablate.py) | Measures compressed-byte and time contribution of individual CM model steps |
| [scripts/download_corpus.py](../../scripts/download_corpus.py) | Downloads and audits real corpora (Canterbury = development; Calgary = held-out) |
| [scripts/benchmark_suite.py](../../scripts/benchmark_suite.py) | Freezes manifests (`--list-workloads` / `--frozen-workloads`), preflights competitors (`--check-tools`), runs `--mode rigorous --warmups 1 --repetitions 5` |
| [scripts/compare_benchmarks.py](../../scripts/compare_benchmarks.py) | Compares candidate Bato runs against baseline Bato and reused `--competitor-run` baselines |
| [scripts/benchmark_bato_table.py](../../scripts/benchmark_bato_table.py) | Side-by-side table comparing `main` vs branch CPU vs `--gpu-compute` cached in SQLite |
| [scripts/check_universal_features.py](../../scripts/check_universal_features.py) | Verifies universal default GPU features, `Compute::Auto`, CLI options, and native backend files |

## Benchmark Rules & SQLite Stores

- **Development vs. Held-out:** Iterate on frozen **Canterbury** (pilots `<= 2 MiB` each, `<= 8 MiB` total). Keep **Calgary** strictly held-out for post-selection evaluation ([docs/benchmark-iterations.md](../benchmark-iterations.md)).
- **Canonical Databases:**
  - Full suite & competitor baselines: `~/data-research/measurements.sqlite3` ([docs/measurement-database.md](../measurement-database.md)).
  - Branch table comparisons: `~/data-research/bato-table.sqlite3`.
  - Copied-corpus project runs: `data-research/measurements.sqlite3` (gitignored).
- Keep all datasets, manifests, binaries, reports, and databases in gitignored paths (`artifacts/`, `multi_corpus/`, `scratch/`, `data-research/`).
