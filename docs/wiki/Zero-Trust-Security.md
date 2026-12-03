# Zero Trust Security Architecture

Bato treats **every** input file, archive, header, length field, varint, index, parity volume, checkpoint file, password file, and directory entry as actively hostile.

## Security Invariants

1. **Zero Panics & Checked Arithmetic:**
   - All untrusted length, offset, dimension, and count calculations use `checked_add`, `checked_mul`, `checked_shl`, and `usize::try_from`.
   - Variable-length integers reject non-minimal LEB128 and overflow (`> 10` bytes or `> u64::MAX`).
   - Non-test code prohibits `unwrap()` / `expect()` on untrusted data paths; every parse error returns a structured `BatoError`.
2. **Anti-OOM & Anti-Decompression-Bomb Enforcement:**
   - Pre-flight admission checks validate declared uncompressed lengths against `--memory-budget` (default `90%` usable RAM) and hard per-segment / total extraction limits **before** allocation.
   - Forged `u64::MAX` headers or runaway expansion ratios abort immediately with `BatoError::BudgetExceeded`.
3. **Verify Before Commit:**
   - Every frame header and payload segment carries Castagnoli **CRC32C**; every stream and archive object carries **SHA-256**.
   - Encrypted archives (`--password-file`, `--protect`) use authenticated encryption (**ChaCha20-Poly1305 AEAD**) with hardened KDF; any wrong password or 1-bit ciphertext flip fails authentication before any plaintext is written.
4. **Filesystem Confinement & Atomic Staging:**
   - Hard-rejects `..`, `.`, empty path components, leading `/` or `\`, NUL bytes, Windows drive letters (`C:`), duplicate member collisions, symlinks, hardlinks, FIFOs, sockets, and device nodes on both `archive` and `extract`.
   - Extracts into a private sibling staging directory/file and renames atomically only after 100% checksum and SHA-256 verification succeeds; destination files remain untouched on error or disk exhaustion.
5. **Clean-Room & `unsafe` Verification:**
   - All source files are `MIT OR Apache-2.0` clean-room Rust with `// Provenance:` headers.
   - Every `unsafe` SIMD or OpenCL FFI block carries a `// SAFETY:` justification and a scalar bit-identity parity unit test.
