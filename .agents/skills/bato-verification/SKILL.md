---
name: bato-verification
description: Executes Bato's tiered verification gates, CI parity checks, feature-matrix builds, native C ABI checks, and refactor byte-identity checks. Use before handing off, committing, reviewing PRs, or when acting as the read-only verifier.
---

# Bato Tiered Verification

Run the **lowest tier** that covers your edit while iterating; run **Tier 2 once**
at the end before committing or accepting work. Never loop on an already-passing
gate when none of its inputs changed.

## Tier 0 — Inner edit loop (fast, targeted)
- Rust unit test: `cargo test --lib <test_name>`
- Rust integration test: `cargo test --test <file_stem> <test_name>`
- Python tooling test: `python3 -m unittest scripts/tests/test_<name>.py`

## Tier 1 — Pre-handoff static & fast checks
```bash
cargo fmt --all -- --check
python3 scripts/check_universal_features.py
cargo clippy --release --all-targets --locked -- -D warnings
```
Plus the Tier 0 tests covering all modified modules.

## Tier 2 — Final merge / release gate (run once at completion)
Matches `.github/workflows/context-codec.yml` (`codec` job):
```bash
cargo fmt --all -- --check
python3 scripts/check_universal_features.py
cargo clippy --release --all-targets --locked -- -D warnings
cargo test --locked
cargo test --release --locked
cargo build --release --locked
python3 -m unittest discover -s scripts/tests -p 'test_*.py'
python3 scripts/run_tests.py --self-contained --bato-bin target/release/bato --timeout 180
```

## Conditional extra gates (run only when in scope)
- **CPU-only / feature-flag / `Cargo.toml` / `src/core/gpu/` changes:**
  ```bash
  cargo clippy --release --all-targets --no-default-features --locked -- -D warnings
  cargo test --release --all-targets --no-default-features --locked
  ```
  And spot-check affected isolated backends (`--no-default-features --features <backend>`
  for `cuda`, `wgpu`, `hip`, `level-zero`, `metal`).
- **Native C ABI / `native/` changes:**
  ```bash
  cc -x c -fsyntax-only native/include/bato_gpu_backend.h
  c++ -x c++ -fsyntax-only native/include/bato_gpu_backend.h
  mkdir -p target/native && cc -O2 -fPIC -shared native/reference/test_abi.c -o target/native/libbato_test_abi.so
  BATO_TEST_NATIVE_PLUGIN=1 BATO_HIP_LIBRARY="$PWD/target/native/libbato_test_abi.so" \
    cargo test --release --locked --no-default-features --features hip \
    native_plugin_fixture_matches_cpu_filter_and_inverse -- --nocapture
  ```
- **Pure refactors (must be byte-identical):**
  Build the previous branch head into an ignored path (e.g. `artifacts/ref-bato`),
  compress Canterbury development files with both binaries under identical flags,
  and verify `cmp` exits `0` on every archive.

## Failure circuit breaker
If a gate fails twice on the same root cause, stop re-running. Inspect the exact
failing assertion, compiler diagnostic, or `git diff`, diagnose why, and fix or
hand back to the planner with the last 20 lines of output.
