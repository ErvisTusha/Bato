---
name: bato-docs-sync
description: Keeps BLUEPRINT.md, CHANGELOG.md, HISTORY.md, docs/format.md, docs/benchmark-iterations.md, and docs/wiki/ synchronized and pushes verified milestones cleanly to GitHub.
---

# Bato Living Docs & GitHub Push Discipline

## Synchronized Documentation Set
Before committing any verified milestone, update every affected document:
- `BLUEPRINT.md`: architecture diagrams/layers, Zero Trust invariants, CPU/RAM/GPU/VRAM budget design, CLI/archive feature parity matrix, and milestone status.
- `CHANGELOG.md`: Added/Changed/Fixed items, Format 2.x version bumps, and exact measured size & speed deltas.
- `HISTORY.md`: append-only chronological ledger with date, commit SHA, hypothesis, exact bytes, encode/decode wall time, peak RSS, and honest wins/losses (including rejected trials).
- `docs/format.md`: exact binary wire layouts for Format 2.0 containers, archives, embedded/recovery indexes, split parity volumes, and encryption envelopes.
- `docs/benchmark-iterations.md`: benchmark progression tables comparing Bato Format 2.0 against `artifacts/baseline-main/bato` and host compressors.
- `docs/wiki/`: fresh subsystem pages (`Home.md`, `Architecture-AURA.md`, `Zero-Trust-Security.md`, `Hardware-and-GPU.md`, `Archive-and-CLI.md`). Sync `.wiki.git` ONLY if already configured without interactive auth.

## Safe Commit & Push Gate
1. Confirm every mandatory verification gate passed (`cargo fmt`, `clippy`, `test`, `scripts/tests`, `scripts/run_tests.py`, benchmarks).
2. Inspect `git status` to ensure zero artifacts (`artifacts/`, `target/`, `*.bato`, `*.tmp`) are staged.
3. Commit cleanly against expected branch HEAD; never use `git push --force`.
4. Push non-interactively (`git push origin <branch>`) and record the pushed SHA in `HISTORY.md` on the next milestone.
