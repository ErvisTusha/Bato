---
name: bato-docs-wiki
description: Maintains Bato's structured docs/wiki/ code-wiki and keeps README.md, REQUIREMENTS.md, docs/format.md, docs/validation.md, and native/README.md synchronized with code. Use when updating architecture docs, bumping format versions, adding/removing features or CLI flags, or auditing documentation drift.
---

# Bato Documentation & Code-Wiki Maintenance

Keep documentation accurate, concise, grounded in verified code/measurements, and
free of stale claims.

## Canonical documentation map
1. **Normative specs & operational docs (existing):**
   - `docs/format.md` — Authoritative wire format, header, block types, primer SHA-256, portable path rules.
   - `docs/benchmark-iterations.md` & `docs/measurement-database.md` — Measurement procedure and SQLite schema.
   - `docs/validation.md` — Chronological version/benchmark log (append verified entries only; read slices, never dump whole file).
   - `README.md`, `REQUIREMENTS.md`, `native/README.md` — User-facing build, CLI, capabilities, and honest benchmarks.
2. **Structured Code-Wiki (`docs/wiki/`):**
   Maintain concise, cross-linked engineering pages (each <= ~250 lines, linking to
   actual source files instead of duplicating code):
   - `docs/wiki/index.md` — Sitemap, core priorities, and quick navigation.
   - `docs/wiki/architecture.md` — Crate layout, framing/codec pipeline, memory admission, `safe_fs/`, jobs/recovery.
   - `docs/wiki/cm-engine.md` — Integer-only CM ensemble (`predictor/`, `models/`, `mixer`, `apm`, `isse`, `simd`, transforms, `primer.bin`).
   - `docs/wiki/archive-and-cli.md` — Directory catalogue, grouping, managed archives (encryption, splitting, parity), CLI contract (`src/main.rs`).
   - `docs/wiki/gpu-backends.md` — Universal GPU scheduler, CUDA/wgpu/native ABI plugins, fallback & bundling.
   - `docs/wiki/testing-and-benchmarks.md` — Tiered tests, CI workflows, `ablate.py`, corpus & SQLite tooling.

## Update & drift-audit protocol
1. **Sync on code changes:**
   - Format/primer change (`src/core/types.rs`, `primer.bin`) → update `docs/format.md`, `docs/wiki/cm-engine.md`, and `README.md` format label.
   - CLI flag or capability change (`src/main.rs`, `src/core/archive/`) → update `README.md` and `docs/wiki/archive-and-cli.md`.
   - New/removed module or Cargo feature → update `AGENTS.md` ownership map (if top-level), `docs/wiki/architecture.md`, and `REQUIREMENTS.md` if toolchain/deps changed.
   - Deleted feature → remove its sections, CLI examples, and wiki references cleanly.
2. **Strict accuracy checks:**
   - Verify every referenced file path, symbol, CLI flag, and Cargo feature exists in the repo.
   - Never fabricate or carry over stale benchmark numbers; cite exact format version, hardware, profile, and run ID (or mark `"not measured"`).
   - Keep `docs/wiki/` pages diagram- and table-driven rather than prose-heavy; prefer Mermaid `flowchart`/`sequenceDiagram` only when it clarifies real data flow.
3. **Verify links & formatting:**
   Check all relative markdown links resolve and confirm `git diff` touches only docs in scope.
