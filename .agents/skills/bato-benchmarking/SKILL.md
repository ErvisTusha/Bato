---
name: bato-benchmarking
description: Runs strictly serialized, lossless-verified compression and archive benchmarks for Bato across Canterbury, real-dev, real-mixed-dir, real-large, and final held-out Calgary corpora.
---

# Bato Benchmarking Discipline

## When to Use
Use whenever measuring compression size, encode/decode wall & CPU time, peak RSS/VRAM, or comparing Bato Format 2.0 against `artifacts/baseline-main/bato` and host compressors (`xz`, `7z`, `bzip2`, `gzip`, `zip`).

## Non-Negotiable Rules
1. **Strictly serialized execution:** Never run benchmarks while `cargo` builds, tests, or other swarm workers are active. Kill temporary workers and remove trial worktrees first.
2. **Never contaminate Calgary:** Do NOT run development benchmarks on `artifacts/corpora/calgary/`. Use frozen Canterbury (`2,810,784 B`), `real-dev` (`20` files incl. movies, CSS, JS, images, audio, PDF, Office), `real-mixed-dir`, and `real-large` during development; touch Calgary **only** in the final rigorous evaluation (`--mode rigorous --warmups 1 --repetitions 5`).
3. **Never cap `bato-main`:** Run `artifacts/baseline-main/bato` with `timeout=None` (uncapped) so comparisons reflect its true size and wall time.
4. **Mandatory lossless proof:** Every timed run MUST verify byte-for-byte SHA-256 equality (single files) or full directory tree snapshot equality including empty directories (archives) before recording a pass.
5. **Measure with `os.wait4`:** Record wall seconds, user+sys CPU seconds, peak RSS (KiB), compressed bytes, and exact ratio; use temp files (never `PIPE`) for child stdout/stderr to avoid 64 KiB pipe deadlocks on large trees.
6. **Honest reporting:** Log every win, tie, loss, and timeout verbatim into `HISTORY.md` and `docs/benchmark-iterations.md`. Never cherry-pick subsets or hide regressions.
