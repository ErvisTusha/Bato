---
name: bato-cm-optimization
description: Guides context-mixing (CM) model, transform, SIMD, and decompression-speed optimizations in Bato. Use when modifying src/core/cm/, profiling with bato --timing, running scripts/ablate.py, tuning transforms or primer.bin, or iterating on Canterbury pilot files.
---

# Bato CM & Performance Optimization

Follow this workflow for any change touching `src/core/cm/`, `src/core/codec.rs`,
or segment/framing hot paths.

## 1. Establish the gap before editing
1. Read [docs/format.md](../../../docs/format.md) for the affected block type,
   transform, or model stage.
2. Measure current step timings on a pilot file (`<= 2 MiB` each, `<= 8 MiB` total,
   whole files from Canterbury; **never** tune on held-out Calgary):
   ```bash
   cargo build --release --locked
   target/release/bato --timing <pilot_file> -o /tmp/pilot.bato
   target/release/bato -d --timing /tmp/pilot.bato -o /tmp/pilot.out
   cmp <pilot_file> /tmp/pilot.out
   ```
3. Before adding, removing, or changing a model step, quantify its size contribution
   against its CPU share with `scripts/ablate.py`:
   ```bash
   python3 scripts/ablate.py --help
   ```

## 2. Hard constraints during implementation
- **Priority:** `compressed size > decompression time > compression time`. Reject
  any speed optimization that loses bytes; reject any encode speedup that slows decode.
- **Integer-only CM:** Zero floating-point types/ops, RNG, clocks, or nondeterministic
  iteration inside `src/core/cm/` (verified by `cm_sources_are_integer_only`).
- **One encoder/decoder path:** Keep `Predictor::probability` and `Predictor::observe`
  in lockstep; never diverge encode/decode state transitions.
- **SIMD & `unsafe`:** Keep scalar reference intact; add a `// SAFETY:` comment and
  a scalar-vs-SIMD parity test in `cargo test` for every SIMD change.
- **Modularity:** `src/core/cm/segment.rs` is already over the ~800-line target.
  Extract cohesive helpers/submodules rather than growing it.
- **Provenance:** Add or update the `//! Provenance:` header citing public,
  unencumbered literature for any new algorithm.
- **Format & primer changes:** If encoded bytes or `src/core/cm/primer.bin` change,
  bump `VERSION_MINOR` in `src/core/types.rs` and update `docs/format.md` and
  `tests/supported_versions.rs` in the same change.

## 3. Keep-or-revert gate
1. Run `bato-verification` (Tier 1 while iterating; Tier 2 before keeping).
2. **Pure refactor:** Build previous branch head as a reference binary, compress
   the Canterbury development files with both binaries, and verify `cmp` reports
   zero byte differences on every archive.
3. **Behavioral/model change:** Benchmark candidate vs previous best on identical
   hardware/limits (use `bato-benchmarking`). Keep only for a measured useful gain
   in exact bytes and/or decode CPU; record any regressions honestly. Revert
   rejected experiments cleanly — no dead flags or fallback variants.
