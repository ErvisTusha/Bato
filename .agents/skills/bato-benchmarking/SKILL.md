---
name: bato-benchmarking
description: Runs reproducible Bato benchmarks, corpus downloads, SQLite measurement tracking, and competitor comparisons. Use when benchmarking Bato against baseline or competitors (paq8px, cmix, nncp, 7z, xz, zstd, rar, zip, gzip, bzip2, lz4, zpaq, kgb), freezing workloads, or inspecting benchmark databases.
---

# Bato Reproducible Benchmarking

Authoritative references (read on demand, do not duplicate):
- [docs/benchmark-iterations.md](../../../docs/benchmark-iterations.md)
- [docs/measurement-database.md](../../../docs/measurement-database.md)

## Rules of measurement
- Use only the repo's stdlib Python tools: `scripts/download_corpus.py`,
  `scripts/benchmark_suite.py`, `scripts/compare_benchmarks.py`, and
  `scripts/benchmark_bato_table.py`. Extend them instead of creating parallel scripts.
- Store corpora, frozen manifests, binaries, reports, SQLite DBs, and scratch
  strictly in ignored paths (`multi_corpus/`, `artifacts/`, `scratch/`,
  `~/data-research/`). Keep `--scratch-dir` outside synced folders.
- Nothing else may run on the host during timed trials.

## Standard workflow
1. **Preflight tools & freeze workloads once:**
   ```bash
   python3 scripts/benchmark_suite.py --check-tools --allow-unavailable
   python3 scripts/benchmark_suite.py -c multi_corpus --mode rigorous --target canterbury \
     --track both --workload both --list-workloads > artifacts/development.frozen.json
   ```
   Verify manifest paths, file counts, and total bytes match intent. Never tune on
   held-out Calgary; duplicate files are not independent held-out evidence.
2. **Development iteration (Bato-only):**
   Run `scripts/benchmark_suite.py --codecs bato` or compare against a pinned
   reference binary with `scripts/benchmark_bato_table.py --branch-bin target/release/bato`.
   Note: `benchmark_bato_table.py` caches verified cells in
   `~/data-research/bato-table.sqlite3` (prefixed `=`); pass `--refresh` to re-measure.
3. **Full evaluation (only after Tier 2 verification passes):**
   Use `--mode rigorous --warmups 1 --repetitions 5` (and
   `--large-warmups 1 --large-repetitions 5` for large cases) on frozen development
   and held-out manifests. Keep `--bato-modes cpu1,cpu`, `native` vs `common-tar`,
   and GPU (`--nncp-cuda` / `--bato-compute`) tracks strictly separate.
4. **Reuse competitor baselines honestly:**
   Run competitors once per `(workload, profile, track, hardware, limits)` at
   `--profile high` (`paq8px` uses `-12L -lstmlayers=5`). Reuse via
   `compare_benchmarks.py --competitor-run` while only Bato changes, always
   reporting the baseline run ID and date. Never copy stored trials into new runs.
5. **Preserve canonical SQLite evidence:**
   Do not rely on JSON reports alone. If a DB is corrupted, preserve it and start
   fresh in a new ignored directory.

## Reporting checklist
- Report wins, ties, losses, and uncertain results per workload and metric for
  **one declared Bato configuration** (never cherry-pick best metrics across runs).
- Unavailable tools, timeouts, and zero-exit partial archives are **failures**,
  never Bato wins. Mark uninstrumented VRAM/energy/I/O as `"unknown"`.
- Delete temporary archives/extraction trees after verifying lossless round trips,
  keeping measurements and run identities.
