# Bato Clean-Slate Architecture Blueprint (`neon` — Format 2.0 / Enhanced AURA)

> **Status:** Phase 3 Complete — Architecture Locked from 7-Trial Phase 2 Evaluation; Entering Phase 4 Full Clean-Slate Build  
> **License:** `MIT OR Apache-2.0` (clean-room pure Rust, zero GPL source inspection or porting)  
> **Target Binary:** `bato` (`bato 0.9.0 (format 2.0)`)  

---

## 1. Non-Negotiable Priorities & Clean-Slate Boundary

1. **Strict Priority Order:** **Compressed size > Decompression time > Compression time.**
   - Target compressed size: strictly beat `artifacts/baseline-main/bato` (`335,885 B` on frozen Canterbury; `9,929,633 B` on 20-file `real-dev`; `2,180,500 B` on `real-mixed-dir`) and `7z -mx9` / `xz -9e` across large files and mixed directories, while closing toward `paq8px -12L -lstmlayers=5`.
   - Decompression speed target: `5×–150×` faster decode than `bato-main` via asymmetric decoding, multi-core segment/pool parallelism, AVX2/NEON SIMD, fast media specialists, and instant high-entropy movie bypass.
2. **Single Implicit Strongest Mode:** No `-1`..`-9`, `--fast`, `--balanced`, `--ultra`, or selectable quality/algorithm flags. Every invocation runs the single strongest adaptive lossless pipeline.
3. **Universal Byte-Driven Archiver:** Arbitrary byte streams and directory trees (text, CSS, JS, binaries, movies, audio, images, PDF, Office, invalid UTF-8, empty files, nested containers). Every decision uses byte statistics and exact verified round-trip byte cost—never extension, MIME type, or unverified magic dispatch.
4. **Clean-Room Boundary:** Zero codec, model, GPU, framing, `AGENTS.md`, `.agents/skills/`, or `docs/wiki/` copied or ported from `main` or other branches. Every `.rs` source file carries `// Provenance: Clean-slate original implementation (MIT OR Apache-2.0).`.

---

## 2. Locked Architecture — Enhanced AURA (Phase 2 Winner)

Based on our 7-trial multi-domain Phase 2 evaluation (`HISTORY.md`), Bato Format 2.0 adopts **Enhanced AURA (Asymmetric Universal Residual Architecture)**, synthesizing the exact proven wins across all 7 trials while closing the 3 gaps exposed on Canterbury, PNG/PDF, and large multi-file directories:

```mermaid
flowchart TD
    IN["Input File or Directory Tree"] --> SEC["Zero-Trust Validator (Path, Symlink, Cap, Budget)"]
    SEC --> DIR{"Directory?"}
    DIR -- Yes --> DEDUP["Whole-File SHA-256 + FastCDC Sub-File Dedup"]
    DIR -- No --> ENT
    DEDUP --> ENT["GPU / Multi-Core Byte-Entropy Gate"]
    ENT -- "High-Entropy (Movies/Encrypted)" --> RAW["Raw-Store Framed Output (<0.05s)"]
    ENT -- Compressible --> REC["Recursive Byte-Driven Unwrapper (depth <= 4)"]
    REC --> SPEC["Media Specialists: 2D Image / JPEG DCT / PCM GAL / 2D Bilevel"]
    REC --> POOLS["Homogeneous Solid Pools (Text, Binary, Recipes, Skeletons)"]
    POOLS --> CORE{"Cost-Gated Segment Codec Selector"}
    CORE --> LRZ["Global 64-256 MiB Long-Range LZ / Match Pre-Coder"]
    LRZ --> FAST["AURA Fast Core: Grammar + K=8 Parallel SA-IS BWT + KL-Clustered 8-Lane SIMD rANS"]
    LRZ --> PREC["AURA Precision Core: Self-Pruning Parallel Order 0..7 ISSE + Record 2..512 + Match + AVX2/GPU GRU CM"]
    SPEC --> FRAME["Format 2.0 Framed Envelope (CRC32C + SHA-256 + Optional AEAD / Split RS Parity)"]
    FAST --> FRAME
    PREC --> FRAME
    RAW --> FRAME
```

### Specific Phase 4 Upgrades Over `trial-g` Prototype
1. **Canterbury Precision Upgrade (`372.7 KB` -> `< 335.9 KB`):** Upgrade `cm_aura` with `trial-a`'s deeper Order `0..7` 4-way 64B-aligned CMs + 4-stage ISSE (`1->2->3->4->6`), `trial-b`'s `kennedy.xls` exact record/period alignment (`13.0 KB` vs. `20.8 KB`), and tuned 2D bilevel (`ptt5` `< 22.5 KB`), while preserving self-pruning active-model header masks and multi-core AVX2 decode.
2. **Global `64–256 MiB` Long-Range LZ / Match Pre-Coder (Fixes `-3.8 MB` Directory Gap vs. `7z`):** Scales rolling LZ/match window with available RAM (`<= 90%` budget) *across* solid directory pools and large files (`windows-everyday`, `macos-everyday`, `node-npm-everyday`, `antigravity-sample`, `typescript_large.js`) before BWT-KL-rANS / LZ-CM, eliminating the `4 MiB` BWT cross-file horizon limit.
3. **Tighter PNG & PDF DEFLATE Recipe Coding (`-220+ KB` on `real-dev` & `real-mixed-dir`):** Improve RFC 1951 predictive LZ77 match-chain scoring (covering zlib levels `1..9`) so `kodim03.png` beats `bato-main` (`< 431 KB`) via `image2d` instead of raw fallback, and pool all multi-object PDF `/FlateDecode` + font + XRef streams into full-strength solid compression (`tracemonkey.pdf` `< 401 KB`).

---

## 3. Zero Trust Threat Model & Security Invariants

Every file, archive, header, varint, segment/chunk payload, manifest, index, split volume, password file, and checkpoint file is treated as **actively hostile**:
1. **Checked Integer Math & Zero Panics:** `checked_add`, `checked_mul`, `checked_shl`, `usize::try_from`, canonical minimal LEB128 varint decoding, and zero `unwrap()`/`expect()` on untrusted data paths.
2. **Anti-OOM & Anti-Decompression-Bomb Caps:** Pre-flight allocation checks against `--memory-budget` (default `90%` usable RAM), `90%` free VRAM, and strict per-frame/total decompressed-size limits.
3. **Mandatory Integrity Verification Before Publication:** Header + chunk CRC32C, stream/object SHA-256, and authenticated encryption tags (ChaCha20-Poly1305 / PBKDF2-HMAC-SHA256 or Scrypt-hardened KDF) verified **before** committing any output file.
4. **Hostile Filesystem Confinement:** Reject `..`, `.`, empty path components, `/abs`, `\`, NUL bytes, Windows drive prefixes, duplicate member collisions, symlinks, hardlinks, FIFOs, sockets, and special devices on both `archive` and `extract`. Atomic staging in sibling temporary directories/files; untouched target on any error.
5. **`unsafe` & Hardware Parity:** Mandatory `// SAFETY:` comment and unit test proving **bit-identical** scalar vs. AVX2 vs. GPU behavior on every `unsafe` or FFI path.

---

## 4. Hardware & Resource Budget Architecture

- **CPU (`--threads N`, default `0` = all logical cores):** Deterministic ordered parallel execution across independent segments and homogeneous archive pools (`std::thread::scope`). Guaranteed **bit-identical output** for `1..N` threads (pure integer deterministic math, zero floats).
- **RAM (`--memory-budget auto|BYTES`, default `auto`):** Reads OS usable RAM (`MemAvailable` + cgroup limits on Linux) and enforces a strict **90% cap** (`10%` safety headroom, safe minimum floor). Tight budgets automatically serialize workers and shrink hash/dictionary windows crash-free.
- **GPU & VRAM (`--compute auto|cpu|gpu` + `--gpu-info`):**
  - Pure-Rust dynamic OpenCL loader (`dlopen("libOpenCL.so.1")` / platform equivalents) with zero build-time C/GPU SDK dependency.
  - Queries `CL_DEVICE_GLOBAL_MEM_SIZE` & `CL_DEVICE_MAX_MEM_ALLOC_SIZE`, enforcing a strict **90% VRAM cap**.
  - Pure-integer deterministic OpenCL C kernels (`aura_entropy_screen`, `aura_ycc_med_2d`, `aura_bwt_bucket_hist`, `aura_gru_batch_matvec`).
  - Transparently falls back to bit-identical multi-core AVX2/scalar CPU when 0 GPU devices are present (e.g., CPU-only hosts), and only dispatches GPU when verified bit-identical and faster.

---

## 5. User-Facing Archive & CLI Feature Parity Matrix

Preserves full `scripts/run_tests.py` & `scripts/bato_tools/codecs.py` compatibility (`--help` contains `Pure Rust Bato`, `--segment-size`, `--chunk-size`; `--version` matches `bato X.Y.Z (format 2.0)`):

| Capability | CLI Syntax / Flags | Zero Trust Format 2.0 Implementation |
|---|---|---|
| **Single-File / Stdin** | `bato [-c] [FILE] [-o PATH] [-f]`, `-d`, `-t`, `-i` | Compress, decompress, integrity test (`-t`), inspect (`-i`), `-` stdin/stdout, atomic staging |
| **Directory Archives** | `archive DIR -o ARCHIVE`, `extract ARCHIVE [MEMBER...] -o DIR` | Lossless tree (empty dirs, dotfiles, UTF-8, mode bits, dedup, FastCDC); selective extraction + `--` |
| **In-Place Mutations** | `add ARCHIVE PATH... [-f]`, `remove ARCHIVE MEMBER...` | Atomic rewrite; duplicate guard without `-f`; hostile path/symlink rejection; safe on disk-full |
| **Zero-Scratch Listing** | `list ARCHIVE [--json] [--password-file F \| --public-only]` | Reads catalog directly without payload extraction or `TMPDIR`; JSON `[{"path": ..., "size": int\|null}]` |
| **Archive Diff** | `diff ARCHIVE ARCHIVE_OR_DIR [--json]` | Reports added, removed, SHA-256 content-changed, and file/dir type changes |
| **Embedded Index** | `archive DIR --indexed [-o ARCHIVE] [--password-file F]` | `BAI2` / `BAE2` indexed envelope enabling selective segment decode |
| **External Salvage Index** | `recovery-index ARCHIVE -o INDEX`, `recover ARCHIVE --index INDEX -o DIR` | `BAR2` authenticated salvage index; recovers intact segments from damaged archives, rejects tampered indices |
| **Authenticated Encryption** | `--password-file FILE`, `--protect MEMBER` (repeatable), `--public-only` | Pure-Rust ChaCha20-Poly1305 AEAD + KDF; full encryption or selective member protection with public catalog |
| **Split Volumes & Parity** | `--split-size BYTES`, `--parity`, `--parity-volumes N`, `repair-split ARCHIVE -o PATH`, `health ARCHIVE [--json]` | Fixed-size volume parts + GF(256) Reed-Solomon parity volumes; health reporting & missing/corrupt part repair |
| **Checkpoints & Resume** | `--checkpoint DIR`, `--resume DIR`, `--pause-file FILE`, `--pause-after-segments N`, `--progress`, `job-status DIR` | Crash-safe segment checkpoints with `flock` exclusive lock, source-change validation, encrypted private job state |
| **Controls & Diagnostics** | `--segment-size`, `--chunk-size`, `--threads`, `--memory-budget`, `--compute`, `--gpu-info`, `--stats`, `--timing` | Power-of-2 segment/chunk sizing; deterministic diagnostics that never alter compressed bytes |

---

## 6. Milestone Roadmap

- **Phase 0–2 (Complete):** Baseline `main` snapshot (`c5db485`), 5-branch read-only audit, 7 clean-slate prototypes (`trial-a`..`trial-g`) benchmarked across Canterbury, `real-dev` (+ movies/CSS/JS), `real-mixed-dir`, and `real-large` (9 files + 6 everyday trees).
- **Phase 3 (Complete):** Fresh `AGENTS.md`, 5 workspace skills under `.agents/skills/`, updated `BLUEPRINT.md`, `CHANGELOG.md`, `docs/format.md`, `docs/benchmark-iterations.md`, and `docs/wiki/`.
- **Phase 4 — Milestone A (Next):** Full clean-slate `bato` (`0.9.0`, Format `2.0`) build via disjoint swarm workers (core Enhanced AURA engine, Zero Trust framing/crypto/RS-parity/archive/checkpoint/CLI, stress & parity test suites), passing every verification gate (`cargo fmt`, `clippy`, `test`, `scripts/tests`, `scripts/run_tests.py`, serialized Canterbury + real-data benchmarks matching/beating `bato-main`), pushed to `origin/neon`.
- **Milestone B (Bounded Optimization):** Up to 8 evidence-driven cycles (`<= 0` byte regression on speed work; stop early if target met or 3 consecutive cycles `< 0.1%` size gain & `< 5%` decode speedup).
- **Final Evaluation:** One serialized rigorous run (`--mode rigorous --warmups 1 --repetitions 5`) on frozen Canterbury and strictly held-out Calgary, recorded honestly in `HISTORY.md` and `CHANGELOG.md`, and pushed to GitHub.
