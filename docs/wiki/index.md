# Bato Code-Wiki

Engineering map of the **Bato** lossless context-mixing compressor and
directory archiver (`bato-engine`, Rust 1.89+, `MIT OR Apache-2.0`).

## Wiki Pages

| Page | Scope |
| :--- | :--- |
| [Architecture](architecture.md) | Crate layout, stream framing, worker/memory admission, `safe_fs/`, refactor hotspots |
| [CM Engine](cm-engine.md) | Integer-only context-mixing predictor, models, SIMD, transforms, `primer.bin`, profiling |
| [Archive & CLI](archive-and-cli.md) | Directory catalogue, managed archives (encryption, split, parity), recovery, CLI surface |
| [GPU Backends](gpu-backends.md) | Universal GPU contract, scheduler, CUDA/wgpu/native C ABI plugins, retention bar |
| [Testing & Benchmarks](testing-and-benchmarks.md) | Tiered verification gates, CI workflows, ablation, frozen corpora, SQLite databases |

## Canonical Specifications & Operational Docs

- [Wire Format Specification (`docs/format.md`)](../format.md) — Normative header, block types `0..=7`, primer, portable paths.
- [Benchmark Methodology (`docs/benchmark-iterations.md`)](../benchmark-iterations.md) — Frozen dev/held-out split and measurement rules.
- [Measurement Database (`docs/measurement-database.md`)](../measurement-database.md) — SQLite tables and views (`measurements.sqlite3`).
- [Validation Log (`docs/validation.md`)](../validation.md) — Chronological version and benchmark records.
- [GPU Branch Plan (`docs/gpu-branch-plan.md`)](../gpu-branch-plan.md) — GPU filter audit, telemetry, and retention criteria.
- [Project README](../../README.md) · [Requirements](../../REQUIREMENTS.md) · [Native GPU Packaging](../../native/README.md)

## Non-Negotiable Priorities

1. **Order: compressed size > decompression time > compression time.** No size loss for speed; no slower decode for faster encode.
2. **One mode, always the strongest.** No fast/balanced presets or quality switches.
3. **Universal byte archiver.** Decisions follow byte patterns and exact framed byte costs—never filenames, extensions, or MIME types.
4. **Pure-Rust, deterministic decoding.** `src/core/cm/` is strictly integer-only so any architecture decodes any archive identically.
