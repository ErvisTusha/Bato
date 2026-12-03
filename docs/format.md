# Bato Format 2.0 Wire Specification (Clean Slate)

> **Version:** Format `2.0` (`bato 0.9.0 (format 2.0)`)  
> **Backward Compatibility:** None by design. Format `2.0` is a clean break from legacy Format `1.x`.

All multi-byte integers are **little-endian** unless noted otherwise. Every variable-length integer uses **canonical minimal unsigned LEB128** (non-minimal encodings or >10-byte values are rejected immediately with `BatoError::Overflow`).

---

## 1. Common Security & Framing Invariants
- Every envelope begins with a 4-byte ASCII magic + 1-byte major version (`2`) + 1-byte minor version (`0`).
- Every header ends with a **Castagnoli CRC32C** covering all preceding header bytes.
- Every declared uncompressed length is checked against `--memory-budget` and hard per-segment/total allocation caps **before** allocating any buffer.
- Every stream and archive carries a whole-payload **SHA-256** digest verified before committing output files.

---

## 2. Single-Stream Container (`BTO2`)

| Offset | Size | Field | Description |
|---:|---:|---|---|
| `0` | `4` | `magic` | `b"BTO2"` |
| `4` | `1` | `fmt_major` | `2` |
| `5` | `1` | `fmt_minor` | `0` |
| `6` | `2` | `flags` | Bit 0: encrypted envelope; Bits 1..15 reserved (`0`, non-zero rejected) |
| `8` | `8` | `orig_size` | Exact uncompressed byte count (`u64` LE) |
| `16` | `4` | `segment_size` | Power-of-2 segment geometry (`64 KiB`..`1 GiB`) |
| `20` | `4` | `chunk_size` | Power-of-2 chunk geometry (`4 KiB`..`1 MiB`) |
| `24` | `4` | `segment_count` | Number of encoded segments (`u32` LE) |
| `28` | `32` | `orig_sha256` | SHA-256 of exact original uncompressed stream |
| `60` | `4` | `header_crc32c` | CRC32C of bytes `0..60` |

### Segment Record (repeated `segment_count` times)
- `seg_orig_len: varint` — exact uncompressed length of this segment
- `seg_codec: u8` — byte-driven winning codec tag:
  - `0`: `RawStore` (incompressible / entropy-gate bypass)
  - `1`: `AuraFastBwtKlRans` (optional global/local LZP + Grammar + `K=8` parallel-inverse `SA-IS` BWT + WFC/MTF-2 + RLE0 + KL-clustered 8-lane SIMD rANS)
  - `2`: `AuraPrecisionCmGru` (self-pruning 16-bit active-model mask + Order `0..7` 4-way CM + 4-stage ISSE + Match + Record `2..=512` + Word + Sparse + AVX2/GPU pure-integer GRU + dual-context logistic mixer + 2-stage SSE)
  - `3`: `AuraLongRangeLz` (RAM-scaled `64–256 MiB` solid LZ77/ROLZ + entropy backend)
  - `4`: `AuraJpegDct` (bit-exact baseline `SOF0` JPEG Huffman/DCT recompressor)
  - `5`: `AuraAudioPcm` (RIFF/WAVE 16-bit PCM Mid-Side + GAL/LPC)
  - `6`: `AuraBilevel2D` (16-bit causal 2D bilevel spatial coder)
  - `7`: `AuraRecursiveTransform` (recursive byte-driven PNG/ZIP/Office/PDF/gzip/zlib/BMP/PPM/Y4M/x86 decomposition with substream codings + specialist blobs)
- `seg_comp_len: varint` — exact byte length of `seg_payload`
- `seg_orig_crc32c: u32` — CRC32C of uncompressed segment bytes
- `seg_comp_crc32c: u32` — CRC32C of `seg_payload`
- `seg_payload: [u8; seg_comp_len]`

---

## 3. Directory Archive Container (`BTA2`) & Indexed Envelopes (`BAI2` / `BAE2`)

### 3.1 Solid Directory Archive (`BTA2`)
- Magic `b"BTA2"`, version `2.0`, header CRC32C, followed by:
  1. **Zero-Scratch Catalog Section** (stored at a fixed header offset so `bato list` & `bato diff` read member metadata + SHA-256 digests without decompressing payload pools or creating temp files).
  2. **Homogeneous Solid Pools** (`Text`, `TransformText`, `TransformBinary`, `Recipes`, `Skeletons`, `Binary`, `HighEntropy`) compressed in parallel across all CPU cores (using `LongRangeLz` / `AuraFast` / `AuraPrecision` per pool).
  3. **Specialist Blobs** (`image2d`, `jpeg`, `audio`, `bilevel`) and **Whole-File SHA-256 + FastCDC Chunk Dedup Table**.
  4. **Archive SHA-256 Footer**.

### 3.2 Embedded Indexed Envelope (`BAI2` Plain / `BAE2` Encrypted or Selectively Protected)
- Magic `b"BAI2"` (plain indexed) or `b"BAE2"` (authenticated encryption / `--protect` selective visibility).
- Places a self-verifying **Segment Directory & Member Map** so `extract ARCHIVE MEMBER...` decodes **only** the segments required by the requested members.
- For `--protect MEMBER`: public members live in a plaintext-readable public catalog + segment group (`--public-only` lists/extracts them without a password), while protected members live in an AEAD-encrypted private catalog + segment group authenticated with ChaCha20-Poly1305 (`32 B` salt + `12 B` nonce + `16 B` Poly1305 tag + Scrypt/PBKDF2-HMAC-SHA256 derived 256-bit key).

---

## 4. Authenticated Salvage Index (`BAR2`), Split Volumes (`BAS2`), & Checkpoints (`BAJ2`)

- **External Salvage Index (`BAR2`):** Stores source archive length, whole-archive SHA-256, per-segment byte offsets, segment compressed/uncompressed CRC32C & SHA-256, and catalog snapshot authenticated by an outer CRC32C + SHA-256 trailer. `bato recover` validates every segment independently and reconstructs intact files while rejecting tampered indices.
- **Split Volumes & Reed-Solomon Parity (`BAS2`):** Splits an archive into fixed `--split-size` parts (`.part0001`, `.part0002`, ...) plus an authenticated manifest and `K` optional GF(256) Vandermonde/Cauchy **Reed-Solomon parity volumes** (`.par0001`, ...). `health` verifies every part/parity volume; `repair-split` reconstructs up to `K` missing or corrupted parts byte-for-byte.
- **Job Checkpoints (`BAJ2`):** Atomic JSON/binary checkpoint state under `--checkpoint DIR` guarded by an exclusive POSIX `flock` lockfile, recording source fingerprints (size, mtime, SHA-256), completed segments, selective-extraction target binding, and encrypted private state when `--password-file` is active.
