# Changelog

All verified milestones for clean-slate **Bato (Format 2.0)** are documented here.
Unverified experiments and rejected trials are recorded exclusively in [HISTORY.md](HISTORY.md).

## [Unreleased] — Clean-Slate Rewrite (`neon` branch, Format 2.0)

### Phase 3 — Living Documentation, Agent Rules, & Workspace Skills (`2026-12-03`)
- **Added** clean-slate [AGENTS.md](AGENTS.md) establishing priority order (compressed size > decode speed > encode speed), Zero Trust invariants, clean-room provenance rules, hardware parity rules, and mandatory pre-push verification gates.
- **Added** 5 workspace skills under `.agents/skills/`: `bato-benchmarking`, `bato-optimization`, `bato-gpu-parity`, `bato-zero-trust`, and `bato-docs-sync`.
- **Added** Format 2.0 wire specification ([docs/format.md](docs/format.md)), benchmark progression ledger ([docs/benchmark-iterations.md](docs/benchmark-iterations.md)), and clean-slate subsystem wiki pages under [docs/wiki/](docs/wiki/Home.md).
- **Changed** [BLUEPRINT.md](BLUEPRINT.md) to lock the Phase 2 winning architecture (**Enhanced AURA**) with global `64–256 MiB` long-range LZ/match pre-coding, deeper Order `0..7` ISSE/Record/GRU self-pruning parallel CM, tighter PNG/PDF DEFLATE recipes, and dynamic OpenCL GPU + 90% VRAM/RAM auto-budgeting.

### Phase 2 — 7-Trial Multi-Domain Algorithm Evaluation (`2026-12-03`, commit `c452bfe`)
- **Evaluated** 7 clean-slate prototypes (`trial-a`..`trial-g`) strictly serially against uncapped pre-rewrite `bato-main` (`c5db485`) and host baselines (`7z -mx9`, `xz -9e`, `bzip2 -9`, `gzip -9`, `zip -9`) across frozen Canterbury (`2.81 MB`), expanded 20-file `real-dev` (`14.29 MB` incl. H.264 MP4, VP8 WebM, CSS, min CSS, JS, min JS, images, audio, PDF, Office), `real-mixed-dir` (`4.06 MB`), and `real-large` (`71.69 MB` 9 large files + `74.45 MB` 6 everyday mixed directories).
- **Measured highlights (`trial-g` AURA, `77/77` release tests, `0` warnings):**
  - Beat `7z -mx9` by **`-2,640,825 B` (`-2.64 MB`)** and `xz -9e` by **`-2,594,772 B` (`-2.59 MB`)** across the 9 large real-world files (`38,836,076 B` vs. `41,476,901 B` / `41,430,848 B`).
  - Decoded **`9.6×` faster** than `bato-main` across Tracks 1–3 (`55.07 s` vs. `530.32 s`) while beating `bato-main` head-to-head on `hopper.bmp` (`20,290 B` at `180×` faster decode), `movie_clip.webm` (`44×` faster), and `compressed_audio.ogg` (`4.3×` faster), and bypassing `movie_clip.mp4` / `movie_vp9_large.webm` at `140–182 MB/s`.
  - Exposed exact Phase 4 targets: global `64–256 MiB` solid LZ/match window for large multi-file directories (where `7z -mx9 -ms=on` beat `4 MiB`-block BWT by `-3.8 MB`), deeper `trial-a`/`trial-b` CM/Record models for Canterbury (`372.7 KB` -> `< 335.9 KB`), and tighter PNG/PDF DEFLATE recipes.

### Phase 0–1 — Baseline Anchor & Branch Audit (`2026-12-03`, commits `b9aa26b`..`f715da5`)
- **Anchored** pre-rewrite `main` release binary (`c5db485`, `3,125,272 B`) in gitignored `artifacts/baseline-main/bato` with serialized Canterbury baseline (`335,885 B`, `95.28 s` enc / `64.00 s` dec).
- **Audited** all 5 historical branches read-only for empirical lessons and full CLI/archive feature inventory in [HISTORY.md](HISTORY.md) and [BLUEPRINT.md](BLUEPRINT.md).
- **Carried over** `scripts/` measurement harnesses cleanly onto `neon` (`145` unit tests passing prior to Phase 4 `src/` creation).
