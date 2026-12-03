# Bato Clean-Slate Engineering History & Experiment Ledger

Append-only log of baseline anchors, cross-branch audits, bounded algorithm trials, optimization cycles, and honest win/tie/loss measurements.

---

## 2026-12-03 — Phase 0: Environment & Baseline Anchor (`main` @ `c5db485`)

### Host & Toolchain Profile
- **Hardware:** Linux `x86_64`, `2` vCPUs (`Intel(R) Xeon(R) CPU @ 2.20GHz`, AVX2, FMA, AES, BMI1, BMI2, SSE4.2), `12 GiB` RAM (`0 B` swap), `108 GiB` disk available.
- **GPU:** None attached (`nvidia-smi`, `/dev/nvidia*`, `/dev/dri*`, `/usr/local/cuda*` all absent). GPU detection/budget/fallback code will be compiled and unit-tested with explicit CPU fallback; no GPU timings can be claimed on this host.
- **Toolchain:** `rustc 1.100.1 (20ddd0171 2026-11-25)`, `cargo 1.100.1 (3acc79c0c 2026-11-05)`, `rustfmt 1.11.0-stable`, `clippy 0.1.100`, `Python 3.13.18`, `gcc`, `gzip`, `bzip2`, `xz`, `7z`. (`paq8px`, `cmix`, `nncp`, `zpaq`, `rar`, `zstd`, `lz4` are not installed on this host.)

### Pre-Rewrite `main` Snapshot
- **Source Commit:** `c5db485adf526ab7bfe3e0523c1fc5781baf39f0` (`main`)
- **Version:** `bato 0.8.0 (format 1.22)`
- **Artifact Binary:** `artifacts/baseline-main/bato` (`3,125,272` bytes, SHA-256 `bc172f6e8452e744e01112196dc06f89826f4a95363cd50b524927eeeb7db92e`, built with `cargo build --release --locked`)

### Frozen Corpora
- **Canterbury Pilot Set (`artifacts/corpora/canterbury/`):** `cantrbry.tar.gz` (`739,071` bytes, SHA-256 `f140e8a5b73d3f53198555a63bfb827889394a42f20825df33c810c3d5e3f8fb`), **11 files**, **2,810,784** raw bytes.
- **Calgary Held-Out Set (`artifacts/corpora/calgary/`):** `calgary.tar.gz` (`1,070,276` bytes), **18 files**, **3,251,493** raw bytes. **Strictly held out** from all design and optimization decisions until the final evaluation.

### Serialized Canterbury Baseline Benchmark (11 Files, Default Settings, Byte-Verified Lossless)
Measured strictly serially (`artifacts/baseline-main/measure_canterbury.py`, one process at a time, host otherwise idle, per-process `os.wait4` CPU & peak RSS). Full machine-readable output: `artifacts/baseline-main/canterbury-baseline.json`.

| Compressor | Total Bytes | vs `bato-main` | Pack Wall (s) | Pack CPU (s) | Pack Max RSS (KiB) | Decode Wall (s) | Decode CPU (s) | Decode Max RSS (KiB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`bato-main` (Format 1.22)** | **335,885** | Baseline | 95.281 | 139.174 | 657,572 | 64.000 | 62.041 | 324,624 |
| `xz -9e` | 493,168 | +46.8% | 3.687 | 3.529 | 46,208 | 0.083 | 0.078 | 20,492 |
| `7z -mx9` | 494,741 | +47.3% | 1.247 | 1.677 | 22,656 | 0.111 | 0.104 | 20,492 |
| `bzip2 -9` | 542,710 | +61.6% | 0.336 | 0.307 | 20,492 | 0.168 | 0.140 | 20,492 |
| `zip -9` (Python DEFLATE) | 729,024 | +117.0% | 1.530 | 1.478 | 20,492 | 0.781 | 0.683 | 20,492 |
| `gzip -9` | 730,625 | +117.5% | 1.019 | 0.945 | 20,492 | 0.054 | 0.040 | 20,492 |
| `paq8px -9L` *(historical doc ref, unmeasured here)* | 300,270 | -10.6% | ~280* | — | — | ~280* | — | — |

*\*External historical figure recorded in `main:docs/validation.md` on a 4-core host; `paq8px` is not installed on this host.*

#### Per-File Baseline Breakdown (Bytes & `bato-main` Timings)

| File | Raw Bytes | `bato-main` B | `bato` Enc/Dec (s) | `xz -9e` B | `7z -mx9` B | `bzip2 -9` B | `gzip -9` B | `zip -9` B |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `alice29.txt` | 152,089 | 35,836 | 4.715 / 3.427 | 48,536 | 48,572 | 43,202 | 54,179 | 54,284 |
| `asyoulik.txt` | 125,179 | 33,339 | 7.552 / 3.573 | 44,600 | 44,654 | 39,569 | 48,816 | 48,894 |
| `cp.html` | 24,603 | 5,858 | 1.972 / 1.730 | 7,660 | 7,710 | 7,624 | 7,973 | 8,046 |
| `fields.c` | 11,150 | 2,144 | 1.590 / 1.741 | 3,040 | 3,073 | 3,039 | 3,127 | 3,223 |
| `grammar.lsp` | 3,721 | 886 | 2.242 / 2.140 | 1,300 | 1,349 | 1,283 | 1,234 | 1,336 |
| `kennedy.xls` | 1,029,744 | 13,275 | 30.952 / 21.548 | 51,876 | 50,512 | 130,280 | 209,721 | 207,143 |
| `lcet10.txt` | 426,754 | 86,233 | 13.397 / 7.881 | 119,496 | 119,576 | 107,706 | 144,418 | 144,551 |
| `plrabn12.txt` | 481,861 | 123,980 | 15.629 / 9.683 | 165,464 | 165,641 | 145,577 | 194,264 | 194,448 |
| `ptt5` | 513,216 | 24,295 | 13.081 / 8.001 | 39,868 | 42,199 | 49,759 | 52,377 | 52,321 |
| `sum` | 38,240 | 8,856 | 2.274 / 2.073 | 9,508 | 9,593 | 12,909 | 12,768 | 12,936 |
| `xargs.1` | 4,227 | 1,183 | 1.876 / 2.203 | 1,820 | 1,862 | 1,762 | 1,748 | 1,842 |
| **Total** | **2,810,784** | **335,885** | **95.281 / 64.000** | **493,168** | **494,741** | **542,710** | **730,625** | **729,024** |

### Key Baseline Observations
1. `bato-main` beats `xz -9e` and `7z -mx9` by ~31.9%–32.1% in total bytes (`335,885 B` vs `493,168 B`), with huge wins on `kennedy.xls` (`13,275 B` vs `50,512 B`), `ptt5` (`24,295 B` vs `39,868 B`), and English text (`alice29.txt`, `lcet10.txt`, `plrabn12.txt`).
2. **Primary bottleneck:** Decompression takes `64.000 s` (`~42.9 KiB/s`), ~770× slower than `xz -9e` (`0.083 s`). Even tiny files (`grammar.lsp`, `xargs.1`, `fields.c`) take `~1.7–2.2 s` to decode due to fixed per-segment primer training overhead (~0.6–0.7 s/segment in Format 1.22).
3. **Largest size gap vs `paq8px -9L` (`300,270 B`):** `kennedy.xls` (`13,275 B` vs ~`7,694 B`), `ptt5` (`24,295 B` vs ~`16,907 B`), and multi-order prose context modeling (`alice29.txt`, `lcet10.txt`, `plrabn12.txt`).

---

## 2026-12-03 — Phase 1: Cross-Branch Audit & Architecture Decisions

Audited all five branches (`main`, `claude/focused-faraday-t2c712`, `codex/bato-rebuild-validation`, `experiment/declared-model`, `experiment/next`) read-only for empirical lessons and user-facing features.

### What Worked (Retain Concepts, Reimplement Clean-Slate)
- **Bitwise Integer Context Mixing (`main` Format 1.3 -> 1.22):** Order 0–7 hashed nibble-tree context maps + 4-way associative match model + word/text/sparse + record-stride + 2D bit-neighbourhood templates + ISSE chain + two-layer logistic mixer + compact APM calibration chain drove a ~20 KB reduction (`357,616 B` -> `335,885 B` on Canterbury) while remaining 100% deterministic.
- **Domain-Blind Reversible Transforms (`main` 1.9–1.20):** Exact framed byte-cost selection across raw CM, x86/x64 E8/E9/RIP-relative translation (including segment reach), dynamic+fixed DEFLATE stream discovery/recompression, and byte delta/row shuffle produced 10%–59% wins on containers/executables/PDFs/Office docs.
- **Hot-Path Engineering (`main` 1.21–1.22):** Compact cache-line structs, `const fn` lookup tables, APM center cache-line prefetches, AVX2 16-wide integer mixer dot-products/updates, and de-aliased match-APM contexts cut pack/decode wall time by ~30% with zero byte regressions (even improving size via 4-way match + 1024-bin match APM).
- **2D Spatial Coding for Periodic Bitmaps (`codex/bato-rebuild-validation` / `claude/focused-faraday-t2c712` Format 1.23):** Dedicated bit-plane spatial arithmetic coder on strongly periodic data cut `ptt5` decode time by ~3× and reduced `ptt5` size (`27,325` -> `26,175 B` in that branch's 9-worker baseline), while keeping non-periodic files untouched.
- **Compact Small-File Geometry (`codex`):** Sizing single small segments to input length instead of full 64 MiB default avoids unnecessary memory admission rejections under tight `--memory-budget` without enlarging output.

### What Failed / Was Rejected (Do Not Repeat)
- **Block-Sorting Rewrite (`experiment/next`):** BWT + small bitwise model + LZ unpacked 9–23× faster, but lost `+35%` on the Go tree (`45.6 MB` vs `33.8 MB`) and lost to `xz -9e` on mixed folders (`39.7 MB`). Rejected as primary architecture.
- **Per-Segment Declared Model Mask (`experiment/declared-model`):** Testing removal of 6 optional models saved `-197 B` across 24 files (`+1 B` header overhead on 14 files) at ~3× encode cost and zero decode speedup.
- **Parallel APM Blend / Mixer LR Search (`claude`):** Parallel APM blend grew dev files `+0.09%` to `+0.9%`; per-file LR search yielded `-0.03%` for huge encode cost.
- **Early Incompressible Bailout:** Skipping remaining chunks after two incompressible chunks broke mixed media+text files (`+10.5%`).
- **Stored-Block DEFLATE Scanning / Path Reordering by Extension / 127-Word Fixed Dictionary:** Stored DEFLATE blocks grew Node.js `+18,266 B`; grouping folder members text-before-binary grew Go tree `+1.22%` vs path order; fixed primer word dictionary grew `alice29.txt` / `lcet10.txt`.
- **PCIe GPU Filter Offload (`claude` Phase 2 plan lesson):** Offloading lightweight byte filters over PCIe cannot beat CPU L1/L2 pass due to transfer overhead; GPU work only pays off if compute density exceeds PCIe latency and maintains bit-exact output.

### Clean-Slate Decisions
1. **Working Branch:** All clean-slate development and verified milestone commits land on branch `neon`; `main` remains untouched at `c5db485` as the baseline anchor.
2. **Format Version:** Clean break to **Format 2.0** (no legacy Format 1.x wire compatibility).
3. **Measurement Tooling Verification:** Carried over `scripts/` onto `neon` and added `--self-contained` to `scripts/run_tests.py`. `python3 -m unittest discover -s scripts/tests` passed `145` tests (`3` skipped on unavailable/corpus gates, `1` expected error in `test_ablate.py` awaiting Phase 4 `src/`).
4. **Push Readiness:** Checked non-interactive push (`GIT_TERMINAL_PROMPT=0 git push --dry-run origin neon`): failed with `fatal: could not read Username for 'https://github.com': terminal prompts disabled`. No GitHub credentials (`gh` / SSH key / PAT) are configured in this runtime, so remote push is deferred until credentials are supplied; verified milestones are committed locally on `neon`.

