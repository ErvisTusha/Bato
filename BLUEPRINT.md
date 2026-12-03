# Bato Clean-Slate Architecture Blueprint (`neon` — Format 2.0)

> **Status:** Phase 1 Blueprint (Clean-Slate Anchor)  
> **License:** `MIT OR Apache-2.0` (clean-room pure Rust, zero GPL source inspection or porting)  
> **Target Binary:** `bato` (`bato 0.9.0 (format 2.0)`)  

---

## 1. Non-Negotiable Priorities & Clean-Slate Boundary

1. **Strict Priority Order:** **Compressed size > Decompression time > Compression time.**
   - Target compressed size: beat `artifacts/baseline-main/bato` (`335,885 B` on frozen Canterbury) and close the gap toward `paq8px -12L -lstmlayers=5` (`300,270 B` historical `-9L` ref).
   - Aspiration: dramatically faster decompression (eliminate fixed multi-second startup bottlenecks on small files, shrink decode-time overhead per bit via branchless SIMD/prefetching and specialized high-density fast paths where byte-identical or smaller).
2. **Single Implicit Strongest Mode:** No `-1`..`-9`, `--fast`, `--balanced`, `--ultra`, or single-value profile flags. Every invocation uses the strongest complete lossless pipeline.
3. **Universal Byte-Driven Archiver:** Handles arbitrary byte streams (text, binaries, already-compressed media, invalid UTF-8, empty files, nested archives). Model/transform selection depends strictly on **byte statistics and exact framed byte cost**—never file extension, MIME type, or filename heuristics. Incompressible data cleanly falls back to raw framed storage.
4. **Clean-Room Boundary:** Zero code, models, framing, `AGENTS.md`, `.agents/skills/`, or `docs/wiki/` ported from `main` or other branches. Only `scripts/` measurement harnesses and `artifacts/baseline-main/bato` (external reference binary) are retained. Every Rust source file carries a `// Provenance: Clean-slate original implementation (MIT OR Apache-2.0).` header.

---

## 2. Zero Trust Threat Model & Security Invariants

Every input file, CLI archive, header field, varint, segment/chunk payload, directory manifest, recovery index, split volume manifest, and checkpoint state file is treated as **actively hostile**:

1. **Integer & Panic Safety:**
   - Checked integer arithmetic (`checked_add`, `checked_mul`, `checked_sub`, `try_from`) on every offset, length, buffer allocation, segment count, and decoded-size field.
   - Zero `unwrap()`, `expect()`, or unchecked slice indexing on untrusted input paths; all parse/decode errors return structured typed errors (`BatoError`).
2. **Anti-OOM & Anti-Decompression-Bomb Caps:**
   - Pre-flight admission checks enforce `--memory-budget` (default `90%` of usable system RAM, leaving `10%` headroom) before allocating model tables, segment buffers, or transform workspaces.
   - Hard structural caps on frame headers, canonical varint encoding (reject non-minimal LEB128 / overflow), transform expansion ratios (e.g. bounded DEFLATE inflation), and archive catalog entry counts/string lengths.
   - Streaming decoder enforces exact declared segment/chunk output bounds and aborts immediately if decoded byte counts diverge.
3. **Mandatory Integrity Verification Before Publication:**
   - Every chunk/segment payload verifies CRC32C (fast corruption detection) and whole-stream / catalog / manifest **SHA-256** before finalizing output.
   - Encrypted archives (`--password-file`, `age`/ChaCha20-Poly1305 AEAD) authenticate headers, directory catalogs, and chunk extents prior to publishing any extracted byte.
4. **Hostile Path & Filesystem Containment:**
   - Reject traversal (`..`, `.`), empty segments, absolute paths, leading `/` or `\`, Windows drive prefixes, NUL bytes, and duplicate conflicting member paths.
   - Reject symlinks, hardlinks (where unsafe/unsupported or tracked strictly as forbidden special files), FIFOs, sockets, and block/char device nodes on both archive creation and extraction.
   - Never follow existing destination symlinks; write outputs to isolated temporary staging files/directories inside the destination parent or private temp workspace, and commit atomically only after full verification passes. On any failure, existing destination files remain untouched.
5. **Memory & Unsafe Verification:**
   - Every `unsafe` SIMD (`x86_64` AVX2) or optional GPU FFI function requires a `// SAFETY:` justification comment and a deterministic scalar/safe reference parity test verifying identical behavior on edge inputs.

---

## 3. Hardware & Resource Utilization Design

- **CPU & Threads (`--threads N`, default `0` = all logical cores):** Automatically uses all available logical CPUs for parallel segment compression/decompression and parallel independent transform trials within memory limits. Output bytes are **bit-identical** across all CPU architectures and thread counts (pure integer deterministic math; zero floating-point, RNG, or schedule-dependent state).
- **RAM Budget (`--memory-budget auto|BYTES`, default `auto`):** Probes system usable RAM (Linux `/proc/meminfo` `MemAvailable` / cgroup limits) and caps total admitted working memory at **90%** (10% safety headroom margin). Tight budgets cleanly serialize segment trials or scale model memory within allowed caps without OOM crashes.
- **GPU / VRAM Architecture (`--compute auto|cpu|gpu`):**
  - Clean-slate compute capability probe detects available GPU devices and usable VRAM with a strict **10% headroom margin** (`90%` max allocation).
  - **Strict Gating Rule:** GPU acceleration is enabled on default paths **only** when verified bit-identical to CPU scalar output AND measured faster on decode or smaller in archive bytes. On CPU-only hosts (such as the current 2-vCPU Colab host) or unsupported workloads, `--compute auto` transparently falls back to CPU (`--compute gpu` fails explicitly with a clear typed error when no GPU is present).

---

## 4. User-Facing Archive & CLI Feature Parity Matrix

Derived from `artifacts/baseline-main/help.txt` and `scripts/run_tests.py` (`resolve_bato` compatibility contract preserved: `--help` includes `Pure Rust Bato`, `--segment-size`, `--chunk-size`; `--version` matches `bato X.Y.Z (format 2.0)`):

| Capability | CLI Syntax / Flags | Clean-Slate Requirements |
|---|---|---|
| **Single-File / Stdin** | `bato [-c] [FILE] [-o PATH] [-f]`, `-d`, `-t`, `-i` | Compress, decompress, verify integrity (`-t`), inspect metadata (`-i`); `-` stdin/stdout; atomic output staging; `-f` overwrite |
| **Directory Archives** | `archive DIR -o ARCHIVE`, `extract ARCHIVE [MEMBER...] -o DIR` | Lossless tree capture (empty dirs, hidden/UTF-8/deep paths, zero-byte files, exact content dedup); selective extraction (`--` separator, exact member vs directory prefix) |
| **In-Place Archive Edits** | `add ARCHIVE PATH... [-f]`, `remove ARCHIVE MEMBER...` | Atomic generation replacement; duplicate rejection without `-f`; hostile path rejection; preserve archive integrity on failure/FS limit |
| **Zero-Scratch Listing** | `list ARCHIVE [--json] [--password-file F \| --public-only]` | Read catalog directly without extracting payloads or requiring `TMPDIR`; JSON schema `[{"path": ..., "size": int\|null}]` |
| **Archive Diff** | `diff ARCHIVE ARCHIVE_OR_DIR [--json]` | Detect added, removed, content-changed (even same-size via SHA-256), and file/dir type changes |
| **Embedded Index** | `archive DIR --indexed [-o ARCHIVE] [--password-file F]` | Single-file indexed envelope enabling selective extraction decoding only required segments; works with encryption |
| **External Salvage Index** | `recovery-index ARCHIVE -o INDEX`, `recover ARCHIVE --index INDEX -o DIR` | Authenticated salvage index; reconstructs intact segments from damaged archives while rejecting tampered indices |
| **Authenticated Encryption** | `--password-file FILE`, `--protect MEMBER` (repeatable), `--public-only` | Full-archive encryption (`--password-file`) or selective subtree protection keeping public catalog readable under `--public-only` |
| **Split Volumes & Parity** | `--split-size BYTES`, `--parity`, `--parity-volumes N`, `repair-split ARCHIVE -o PATH`, `health ARCHIVE [--json]` | Fixed-size volume parts + Reed-Solomon parity volumes; detect healthy/degraded/repairable/unrecoverable; repair missing/corrupt parts |
| **Checkpoints & Resume** | `--checkpoint DIR`, `--resume DIR`, `--pause-file FILE`, `--pause-after-segments N`, `--progress`, `job-status DIR` | Crash-safe / pause-able segment checkpoints with exclusive file lock (`flock`), source-change validation, encrypted private checkpoint state when password-protected, and selective-extract binding |
| **Geometry & Diagnostics** | `--segment-size BYTES`, `--chunk-size BYTES`, `--threads N`, `--memory-budget auto\|BYTES`, `--compute auto\|cpu\|gpu`, `--stats`, `--timing` | Power-of-2 segment (`64 KiB`–`1 GiB`) & chunk (`4 KiB`–`1 MiB`) controls; `--stats` and `--timing` outputs never alter compressed bytes |

---

## 5. Wire Format Overview (Format 2.0 — Clean Slate)

To be finalized with exact binary layout in `docs/format.md` after Phase 2 winner selection:
- **Stream Envelope:** Fixed magic `BATO` + Version `2.0` + canonical LEB128 varints + strict segment/chunk table + per-chunk CRC32C + stream SHA-256 footer.
- **Directory Catalog & Indexed / Encrypted / Split Wrappers:** Distinct clean-slate versioned headers (`BAI2` indexed plain, `BAE3` indexed/selective encrypted, `BAR3` authenticated recovery index, `BAS2` split manifest, `BAJ3` job checkpoint), all authenticated before publishing bytes.

---

## 6. Phase 2 Trial Plan & Milestone Roadmap

1. **Phase 2 — Bounded Parallel Algorithm Trials (3 Isolated Worktrees):**
   - **Trial A (`trial-cm-nibble`):** Clean-slate high-order bitwise CM with adaptive pre-warmed compact state map (eliminating slow multi-second primer startup via compact embedded prior table or fast adaptive warmup), 4-way match model, record/stride/2D-row experts, ISSE + 2-layer logistic mixer + AVX2 integer SIMD + reversible x86/DEFLATE/delta/spatial transforms.
   - **Trial B (`trial-cm-lstm` / `trial-hybrid`):** Context-mixing + online integer-quantized byte/bit recurrent/gated predictor + multi-scale match/sparse context maps + structural transforms (targeting `kennedy.xls`, `ptt5`, and prose).
   - **Trial C (`trial-fast-cm`):** Lightweight fast-decode architecture (adaptive byte/nibble prediction + LZ77/ROLZ pre-coder + fast bit refinement) testing whether decode speed can jump 5–10× without exceeding `335,885 B`.
   - Measure **strictly serially** on frozen Canterbury pilot set (`2,810,784 B`) against `artifacts/baseline-main/bato` (`335,885 B`). Pick winner strictly on bytes + decode speed.
2. **Phase 3 — Fresh `AGENTS.md`, `.agents/skills/`, & Initial Docs/Wiki:** Author fresh customization rules, skills, `CHANGELOG.md`, `docs/format.md`, `docs/wiki/`.
3. **Phase 4 — Clean-Slate Build & Milestone A:** Build full clean-slate `bato` (codec, Zero Trust framing/FS, full CLI parity, CPU/RAM/GPU scheduler) with parallel swarm workers, pass every verification gate, beat/match `baseline-main` on Canterbury.
4. **Phase 5 — Milestone B (Up to 8 Focused Optimization Cycles) & Final Rigorous Evaluation:** Iterative size/decode improvements (no size regressions), ending with `--mode rigorous --warmups 1 --repetitions 5` on frozen Canterbury + strictly held-out Calgary.
