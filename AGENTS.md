# Working on Bato

Bato (`bato-engine`, Rust 1.89+, `MIT OR Apache-2.0`) is an original, lossless,
pure-Rust byte-oriented context-mixing compressor and directory archiver with
bounded multicore execution and optional GPU byte-filter acceleration.

## Non-negotiable priorities
1. **Order: compressed size > decompression time > compression time.** The
   higher goal wins every conflict. No size loss for speed; no slower decoding
   for faster encoding. *(Exception: commit `593e3ce` 4-stream auto split is an
   owner-approved trade; do not revert or extend it without owner confirmation.)*
2. **One mode, always the strongest.** No fast/balanced presets, quality flags,
   or header fields that hold only one value.
3. **Target:** smaller than `paq8px` at its strongest setting (`-12L -lstmlayers=5`)
   and decoding as fast as possible (ZIP speed aspiration). Speed work targets
   decompression first and never costs size.
4. **Honest reporting:** name competitor, workload, settings, and exact margin
   for every win, tie, loss, or failure. If unmeasured, say `"not measured"`.

## Engine invariants
- **Pure Rust & clean-room provenance:** Never invoke another compressor inside
  Bato (external archivers and `tar` belong only in `scripts/`). Never copy
  GPL (`paq8px`, `cmix`) or proprietary/reverse-engineered (`RAR`, `KGB`) code.
  Implement only public, unencumbered algorithms originally and cite the source
  in each module's `//! Provenance:` header.
- **Universal byte archiver:** Accept arbitrary regular-file bytes (empty,
  invalid UTF-8, already compressed, encrypted, unknown). Never route, transform,
  or reject by filename, extension, MIME type, or magic signature. Every
  transform keeps the raw fallback and counts metadata + CPU cost.
- **Deterministic integer-only CM:** `src/core/cm/` is strictly integer-only
  (enforced by `cm_sources_are_integer_only` in `src/core/cm/mod.rs`) — no
  floats, clocks, RNG, or hash-map/thread-order nondeterminism. Any machine
  decodes any archive. Segment count may follow worker count.
- **Safety & cross-OS native feel:** Preserve CRC32C chunk/stream checksums,
  SHA-256 identities, bounded memory/output limits (`--threads 0 --memory-budget auto`
  = all CPUs, 90% usable RAM, 10% headroom), `safe_fs/` traversal/symlink/device
  guards, staged atomic extraction, portable paths across Linux/macOS/Windows
  (`docs/format.md`), and crisp CLI diagnostics without silent filename changes.
- **Format & compatibility:** Currently writes format `1.25` and decodes
  `1.22..=1.25` (`src/core/types.rs`, `tests/supported_versions.rs`).
  `src/core/cm/primer.bin` is normative. Development mode permits breaking
  format changes: bump `VERSION_MINOR`, update `docs/format.md` and
  `tests/supported_versions.rs`, and reject unsupported versions clearly.
- **Universal GPU contract:** Default Cargo features (`cuda`, `hip`,
  `level-zero`, `metal`, `wgpu`) + CPU fallback with `--compute auto` produce
  one executable per OS/arch (enforced by `scripts/check_universal_features.py`).
  Gate any new GPU work on measured size or decode wins with byte-identical
  output; remove GPU code that cannot show benefit.

## Ownership map
- `src/main.rs` — CLI arg parsing, library invocation, and formatted output only.
- `src/lib.rs` — Public crate API surface.
- `src/core/types.rs` — Format constants (`VERSION_*`, limits), options, `BatoError`.
- `src/core/frame.rs`, `codec.rs`, `checksum.rs`, `recovery.rs`, `jobs.rs` —
  Framing, worker/memory admission, CRC32C, salvage indexes, checkpoint/resume.
- `src/core/archive.rs`, `src/core/archive/` — Directory catalogue, grouping,
  `fragments.rs` cross-file reuse, selective/encrypted/split/parity managed archives.
- `src/core/cm/` — Integer-only context-mixing engine: `predictor/`, `models/`,
  `deflate/`, `segment.rs`, `primer_cache.rs`, `raw_noise.rs`, `mixer.rs`,
  `apm.rs`, `isse.rs`, `simd.rs`, `x86.rs`, `filters.rs`, `lz.rs`, `huffman.rs`,
  `ans.rs`, `numbers.rs`, `spatial.rs`, `profile.rs`, `primer.bin`.
- `src/core/gpu/`, `src/core/gpu_cpu.rs`, `native/`, `build.rs` — GPU filter
  scheduler, CUDA/wgpu/native backends, C ABI header and SDK shaders.
- `src/core/memory/`, `src/core/safe_fs/` — OS memory probes, admission budgets,
  anchored safe extraction.
- `scripts/` — Stdlib-only Python testing, ablation, corpus, and benchmarking
  harness (`run_tests.py`, `ablate.py`, `check_universal_features.py`,
  `download_corpus.py`, `benchmark_suite.py`, `compare_benchmarks.py`,
  `benchmark_bato_table.py`, `bato_tools/`, `tests/`).
- `docs/`, `docs/wiki/`, `README.md`, `REQUIREMENTS.md` — Specs, wiki, validation logs.

## Execution discipline (anti-loop & token efficiency)
- **Scope lock:** Edit only files required by the task or swarm brief. Do not
  refactor unrelated modules, reformat untouched files, or add unrequested features.
- **Failure circuit breaker:** Never retry the same failing command or hypothesis
  more than twice. After 2 failures, stop, diagnose root cause from error output
  or source, and either change approach or escalate/re-plan.
- **Search & read budgets:** Use targeted search (`rg`) before reading; read only
  relevant line slices (never dump whole `docs/validation.md` or 1,000+ line
  files blindly); never re-read unchanged files.
- **Tiered verification (never loop passing gates):**
  - *Tier 0 (inner loop):* Narrow unit/integration test for the touched module.
  - *Tier 1 (pre-handoff):* `cargo fmt --all -- --check`,
    `python3 scripts/check_universal_features.py`,
    `cargo clippy --release --all-targets --locked -- -D warnings`, targeted tests.
  - *Tier 2 (final gate, run once before commit/handoff):*
    `cargo test --locked && cargo test --release --locked && cargo build --release --locked`,
    `python3 -m unittest discover -s scripts/tests -p 'test_*.py'`,
    `python3 scripts/run_tests.py --self-contained --bato-bin target/release/bato --timeout 180`.
  - Skip re-running a gate that already passed with no subsequent edits to its inputs.
- **Multi-agent & swarm protocol:** Use Planner → Workers → Verifier. Give each
  worker disjoint owned paths and `workspace: "share"` when editing concurrently.
  Run `@verifier` (read-only, fresh context, different/stronger model) before
  accepting changes. Keep reports under 15 lines with repo-relative `path:line`
  citations and real command output.

## Code craft, modularity & dependency minimalism
- **Dependency minimalism:** Prefer Rust stdlib and existing workspace crates
  over new dependencies; `scripts/` is strictly Python stdlib-only. Any new Rust
  crate must be `MIT OR Apache-2.0`-compatible and keep `Cargo.lock` locked.
- **DRY, KISS, YAGNI:** Encoder and decoder share one model path
  (`Predictor::probability`/`observe`). Prefer plain functions/data over
  single-use traits/generics. Delete dead/commented code, unused deps, stale
  tests, and stale docs cleanly; no `#[allow(dead_code)]`, no unused parameters,
  no feature flags for inferior variants. Test-only code lives under `#[cfg(test)]`.
- **Modularity (avoid god files):** Single responsibility per module, target
  <= ~800 lines. Do not grow existing oversized files (`cm/segment.rs`, `main.rs`,
  `archive.rs`, `archive/managed.rs`, `frame.rs`); extract cohesive submodules
  when adding behavior.
- **Rust hygiene:** <= 4 parameters per function (else struct); enums/newtypes
  instead of boolean flags or bare ints/strings; named `const`s with units and
  rationale; nesting <= 3 (return early); no mutable globals (only exception:
  test heap observer in `src/core/diagnostics.rs`); no `dyn Any` control flow;
  no `unwrap`/`expect` on input-dependent library paths; every `unsafe` block
  requires a `// SAFETY:` comment and scalar parity test; never discard `Result`
  (`let _ =`, `.ok()`, `unwrap_or_default()`) without a same-line reason comment.
  Mutating methods declare mutation; getters/`Display`/`Drop` do no I/O.

## Done means (and git workflow)
- Appropriate verification tier passes (Tier 2 before committing); pure refactors
  also prove byte-identical archives via `cmp` against a reference build.
- Performance/size changes are retained only for measured useful gains (exact
  encoded bytes + encode/decode CPU) with regressions recorded.
- Commit and push each verified, retained improvement to the active branch / `main`
  against the expected remote SHA, preserving concurrent changes and file modes.
  In a swarm, **only the coordinator commits and pushes** after `@verifier [accepted]`.
- Record source/binary identities and accepted run IDs in ignored directories
  (`artifacts/`, `multi_corpus/`, `scratch/`).

## Never
- Never force-push, rebase/merge unrelated branch histories, or commit datasets,
  binaries, checkpoints, or SQLite databases outside ignored paths.
- Never claim an unmeasured gain, silently alter segment geometry/profiles, or
  treat unavailable/timed-out competitors as Bato wins.
- Never edit files outside your owned paths or loop on blocked environment setup
  (checkpoint state and report the block instead).

## On-demand skills (`.agents/skills/`)
Load the matching skill before starting specialized work:
- `bato-cm-optimization` — CM model, transforms, SIMD, profiling (`--timing`), ablation (`ablate.py`).
- `bato-benchmarking` — Frozen corpora, competitor baselines, SQLite DB, comparison tables.
- `bato-verification` — Full Tier 0/1/2 test ladder, feature-matrix CI parity, native ABI & `cmp` checks.
- `bato-gpu-native` — Universal GPU scheduler, CUDA PTX, wgpu, native HIP/Level Zero/Metal SDKs.
- `bato-docs-wiki` — `docs/wiki/` code-wiki maintenance, `docs/format.md` sync, doc drift audits.
