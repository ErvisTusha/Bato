---
name: bato-optimization
description: Guides bounded, evidence-driven compression size and decompression speed optimization cycles with zero size regression and bit-identical verification.
---

# Bato Optimization Workflow

## Priority & Budget
- **Priority order:** Compressed size > decompression time > compression time.
- **Zero size regression rule:** Speed/SIMD/multicore/GPU changes MUST produce `<= 0` bytes increase (bit-identical for pure speed refactors).
- **Bounded cycles:** Run max 1–2 iterations per hypothesis; discard immediately if size regresses or decode speedup is negligible. Stop early if target goals are achieved or 3 consecutive cycles yield `< 0.1%` size gain and `< 5%` decode speedup.

## Required Steps Per Hypothesis
1. **Profile first:** Run `bato --timing` and `scripts/ablate.py` on Canterbury and `real-dev` to identify the exact model/stage dominating decode wall time or losing bytes against `bato-main`.
2. **Formulate a measurable hypothesis:** State expected byte delta and decode time delta in `HISTORY.md` before coding.
3. **Implement pure-integer deterministic changes:** No floating-point math in predictors/mixers/entropy coders; maintain bit-identity across `1..N` threads and scalar vs. SIMD.
4. **Verify gates:** Run `cargo fmt --check`, `cargo clippy --release --all-targets -- -D warnings`, `cargo test --release`, and serialized Canterbury + `real-dev` + `real-mixed-dir` benchmarks.
5. **Keep or discard honestly:** Keep only verified wins; revert failed trials cleanly and record what failed and why in `HISTORY.md`.
