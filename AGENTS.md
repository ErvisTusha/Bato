# Bato Engineering Rules & Agent Guide (Clean-Slate Format 2.0)

This repository implements **Bato (Format 2.0)**, a 100% clean-slate, pure-Rust universal lossless compression and archiving engine built on the **Enhanced AURA (Asymmetric Universal Residual Architecture)** pipeline.

## 1. Non-Negotiable Priority Order
1. **Compressed size** (primary goal: strictly smaller than the pre-rewrite `artifacts/baseline-main/bato` baseline across Canterbury and real-world mixed corpora; target: smaller than `paq8px -12L -lstmlayers=5`).
2. **Decompression time** (secondary goal: dramatic decode acceleration via asymmetric design, multi-core segment/pool parallelism, AVX2/NEON SIMD, fast media specialists, and instant high-entropy bypass).
3. **Compression time** (tertiary goal: saturate all available CPU cores, RAM, and GPU/VRAM safely without crashing).

- **Zero size regression rule:** Every CPU, SIMD, multicore, or GPU optimization MUST yield `<= 0` bytes compressed size increase (bit-identical output for pure speed refactors).
- **Evidence-driven modeling:** Justify every model/transform stage by decode time share (`--timing`) vs. measured byte gain (`scripts/ablate.py`). Discard any change that hurts size or adds decode cost without verified byte savings.

## 2. Universal, Single-Mode Design
- **Single implicit strongest mode ("ultra"):** Never add quality levels (`-1..-9`), compression profiles, or selectable algorithm flags.
- **Byte-driven only:** Every codec, pre-transform, clustering, and raw-fallback decision MUST be driven strictly by input byte statistics and verified round-trip structure—NEVER by filename extension, MIME type, or unverified magic assumptions.
- **Incompressible raw fallback:** High-entropy inputs (already-compressed video, audio, encrypted blobs, random noise) MUST bypass heavy modeling cleanly with minimal framing overhead and zero expansion beyond the fixed header.
- **No legacy wire compatibility:** Format 2.0 is a clean break from Format 1.x. Bump format versions freely when improving compression or security, and keep `docs/format.md` updated in the same commit.

## 3. Zero Trust Security Mandate
Treat every input file, archive, header, varint, length field, metadata entry, password file, recovery index, and path as **actively hostile**:
- **Checked arithmetic everywhere:** Use `checked_add`, `checked_mul`, `checked_shl`, `usize::try_from`, and hard allocation caps on every untrusted length. Zero `unwrap()` / `expect()` / slice-index panics on untrusted data.
- **Anti-OOM & anti-decompression-bomb caps:** Enforce strict RAM (`<= 90%` usable RAM), VRAM (`<= 90%` free VRAM), and decompressed output size caps before allocating buffers.
- **Verify before commit:** Verify header + payload CRC32C and object SHA-256 checksums (and AEAD tags when encrypted) **before** committing extracted files.
- **Filesystem safety:** Hard-reject `../`, `.`, absolute paths, NUL bytes, backslashes, Windows drive prefixes, symlinks, hardlinks, FIFOs, sockets, and device nodes. Always extract into a private sibling staging directory and commit atomically.
- **Clean-room permissive licensing:** Every source file MUST be original clean-room code under `MIT OR Apache-2.0` starting with `// Provenance: Clean-slate original implementation (MIT OR Apache-2.0).`. Never inspect, copy, or port GPL competitor source code or pre-rewrite `main` implementations.
- **Unsafe & hardware parity:** Every `unsafe` block, SIMD intrinsic, or GPU/FFI call MUST carry a `// SAFETY:` invariant comment AND a unit test proving **bit-identical output against a safe scalar Rust reference**.

## 4. Full-Hardware Utilization & Determinism
- Automatically detect and utilize all available CPU cores (`std::thread::available_parallelism`), up to `90%` of usable RAM, and available OpenCL/GPU compute units up to `90%` of free VRAM (10% safety headroom margin), with graceful bit-identical CPU fallback when no GPU is present.
- **Determinism:** Output archives and streams MUST be **bit-identical** across `1..N` thread counts, scalar vs. SIMD paths, and CPU vs. GPU backends. Never use floating-point math in compression models or probability coding.
- Only enable a GPU dispatch path when measured to improve size or speed with identical output bytes.

## 5. Mandatory Verification Gate Before Every Commit & Push
Run all checks cleanly before committing or pushing to GitHub:
1. `cargo fmt --check`
2. `cargo clippy --release --all-targets -- -D warnings`
3. `cargo test --release` (including scalar/SIMD/GPU bit-identity parity, multi-thread determinism, Zero Trust hostile/fuzz/bomb/path/symlink/tight-budget tests, and full CLI/archive feature tests)
4. `python3 -m unittest discover -s scripts/tests`
5. `python3 scripts/run_tests.py --bato-bin target/release/bato --timeout 180`
6. Strictly serialized benchmark (host idle, zero concurrent builds/workers) against `artifacts/baseline-main/bato` (uncapped) and host baselines, reporting every win, tie, and loss honestly.
   - **Never evaluate on held-out Calgary (`artifacts/corpora/calgary/`) during iterative development**—reserve Calgary strictly for the final rigorous evaluation.

## 6. Living Documentation & Push Discipline
Update these files with every verified milestone before committing and pushing:
- `BLUEPRINT.md` — architecture, Zero Trust invariants, hardware budget, feature matrix, roadmap
- `CHANGELOG.md` — verified milestones, format bumps, measured size & speed deltas
- `HISTORY.md` — append-only experiment & decision ledger (hypothesis, exact bytes, times, RSS, wins/losses, rejected trials)
- `docs/format.md`, `docs/benchmark-iterations.md`, and `docs/wiki/` — wire format & subsystem docs

Never force-push (`--force`). Never push unverified code or failed trials (log rejected trials in `HISTORY.md` only).
