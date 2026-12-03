---
name: bato-zero-trust
description: Implements and verifies Zero Trust security invariants for Bato including checked arithmetic, anti-OOM/bomb caps, cryptographic integrity, AEAD encryption, path/symlink rejection, and atomic staged extraction.
---

# Bato Zero Trust Security Verification

## Mandatory Threat Model
Assume every input archive, header, length field, varint, index, recovery file, split volume, password file, and directory entry is attacker-controlled.

## Verification Checklist
1. **Checked arithmetic & zero panics:** Audit all non-test code to confirm zero `unwrap()` / `expect()` on untrusted inputs and checked math (`checked_add`, `checked_mul`, `usize::try_from`) on every offset/length.
2. **Fuzz & corruption stress tests:** Test truncated headers, 1-bit flips across headers/payloads/manifests/indexes/parity volumes, unknown tags, trailing junk, and forged `u64::MAX` length headers—all MUST return typed `Err(...)` with zero panics and zero OOM.
3. **Decompression-bomb & tight-budget tests:** Verify hostile expansion ratios and tight `--memory-budget` settings fail cleanly or stream safely within budget without crashing.
4. **Filesystem confinement:** Test rejection of `../`, `.`, `/abs`, `C:/drive`, backslashes, NUL bytes, symlinks, hardlinks, FIFOs, and special devices on both `archive` and `extract`.
5. **Atomic staged extraction:** Verify extraction writes to a sibling staging directory, verifies CRC32C + SHA-256 (and AEAD auth tags when encrypted) before committing, and leaves no partial output on corruption or failure.
6. **Encryption & selective visibility:** Verify `--password-file`, `--protect MEMBER`, and `--public-only` enforce authenticated encryption (AEAD) with key derivation, zero plaintext leakage of protected members, and failure on wrong password or tampered ciphertext.
