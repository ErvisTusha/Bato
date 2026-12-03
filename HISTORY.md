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
4. **Push Readiness:** Initially failed with `fatal: could not read Username for 'https://github.com': terminal prompts disabled`. GitHub authentication (`ErvisTusha` via `gh auth git-credential`) was subsequently configured at `2026-12-03T17:14Z`; verified milestones now push cleanly to `origin/neon`.

---

## Phase 2 — 7-Trial Clean-Slate Multi-Domain Evaluation (`2026-12-03`)

- **Host:** `2` vCPUs (`Intel Xeon` x86_64 AVX2), `12 GiB` RAM, `libOpenCL.so.1` & `libvulkan.so.1` loaders present, `0` GPU ICD devices attached (CPU-only runtime; dynamic OpenCL GPU + 90% VRAM budgeting + bit-identical CPU AVX2/scalar fallback tested on `trial-g`).
- **Methodology:** Strictly serialized execution (one child process at a time, all build workers killed and trial worktrees removed before timing), `os.wait4` wall/CPU/max-RSS telemetry, 100% SHA-256 / tree-snapshot lossless verification on every single run. Uncapped timeout (`timeout=None`) for `bato-main` across Tracks 1–3. **Calgary corpus (`3,251,493 B`) remained strictly untouched and held out.**
- **Artifacts:** `artifacts/trials/phase2-6trials-results.json`, `artifacts/trials/aura-trial-g-results.json`, and release binaries `artifacts/trials/trial-{a..g}/proto`.

### 1. Trial Architectures Evaluated (All 100% Clean-Slate Pure Rust `MIT OR Apache-2.0`)
- **`trial-a` (`cm-isse`):** Pure-integer Order 0..7 4-way CM + 4-stage ISSE + Match + Record + Word + 2D Bilevel + logistic mixer + SSE.
- **`trial-b` (`ppm-mix`):** Pure-integer multi-order PPM / Context Tree + Record/Period + Match + mixer.
- **`trial-c` (`fast-lzcm`):** Low-RAM (`20 MiB`) fast hybrid LZ/Match + compact CM + 2D Bilevel (`11.4×` faster Canterbury decode than `bato-main`).
- **`trial-d` (`cm-container-media`):** Compact `21 MiB` CM + byte-driven DEFLATE/PNG/BMP/WAV/ELF pre-transforms + native directory archiver (`BTA4`).
- **`trial-e` (`bwt-wfc-hybrid`):** Linear-time `SA-IS` BWT (`4 MiB` blocks) + LZP + stride + 4-tier WFC/MTF-2 + RLE0 + dual-rate contextual binary range coder + container/media pre-transforms + native directory archiver (`BTWA`).
- **`trial-f` (`neural-gru-cm`):** Pure-integer AVX2 online GRU (`H=32`, `X=32`) + 16-input dual-bank AVX2 mixer + container/media pre-transforms + native directory archiver.
- **`trial-g` (`AURA` — Asymmetric Universal Residual Architecture):** Multi-core CPU + 90% RAM auto-budget + dynamic `libOpenCL.so.1` GPU compute (`90%` VRAM cap, 4 pure-integer OpenCL C kernels, bit-identical AVX2/scalar CPU fallback) + instant byte-entropy movie bypass + reversible statistical BPE/token grammar + LZP + `K=8` parallel inverse-BWT `SA-IS` + KL-clustered 8-lane SIMD rANS + recursive container unwrapping (ZIP/Office/PDF `/FlateDecode`+`/Predictor`/PNG/BMP/Y4M temporal delta/x86) + fast 2D image codec + lossless baseline `SOF0` JPEG DCT/Huffman recompressor + PCM WAV GAL predictor + 2D Bilevel + self-pruning parallel CM/GRU + FastCDC sub-file & SHA-256 folder deduplication (`BTA7`). Passed `77/77` release tests (`0` warnings).

### 2. Combined Scoreboard — Tracks 1, 2, and 3 (All 100% Lossless Verified)

| Engine | Track 1: Canterbury (`2,810,784 B`, 11 files) | Track 2: `real-dev` (`14,289,810 B`, 20 files) | Track 3: `real-mixed-dir` (`4,063,541 B`, 17 files / 7 dirs) | Total Bytes (T1+T2+T3) | Total Decode Wall |
|---|---:|---:|---:|---:|---:|
| `bato-main` (`c5db485`, uncapped) | **`335,885 B`** (`95.28 s` / `64.00 s`) | **`9,929,633 B`** (`843.71 s` / `336.43 s`) | **`2,180,500 B`** (`456.46 s` / `129.89 s`) | **`12,446,018 B`** | `530.32 s` |
| **`trial-f` (`neural-gru-cm`)** | `478,680 B` (`14.46 s` / `13.60 s`) | **`10,326,728 B`** (`196.65 s` / `162.29 s`) | **`2,501,368 B`** (`88.96 s` / `70.59 s`) | **`13,306,776 B`** | `246.47 s` |
| **`trial-g` (`AURA`, GPU+MC)** | **`372,674 B`** (`9.93 s` / **`6.62 s`**) | **`10,326,822 B`** (`80.70 s` / **`40.48 s`**) | **`2,758,284 B`** (`16.07 s` / **`7.97 s`**) | **`13,457,780 B`** | **`55.07 s`** |
| **`trial-a` (`cm-isse`)** | **`340,957 B`** (`39.40 s` / `36.54 s`) | `10,440,278 B` (`201.41 s` / `199.49 s`) | `2,714,894 B` (`57.94 s` / `63.35 s`) | `13,496,129 B` | `299.39 s` |
| **`trial-b` (`ppm-mix`)** | `352,659 B` (`44.48 s` / `34.12 s`) | `10,471,296 B` (`215.37 s` / `211.34 s`) | `2,715,111 B` (`65.76 s` / `68.17 s`) | `13,539,066 B` | `313.63 s` |
| **`trial-c` (`fast-lzcm`)** | `354,104 B` (`9.26 s` / **`5.61 s`**) | `10,486,015 B` (`43.22 s` / `41.22 s`) | `2,762,351 B` (`13.86 s` / `11.44 s`) | `13,602,470 B` | **`58.27 s`** |
| **`trial-e` (`bwt-wfc-hybrid`)** | `424,054 B` (`1.62 s` / **`0.43 s`**) | `10,663,593 B` (`17.36 s` / **`2.15 s`**) | `2,869,364 B` (`4.83 s` / **`1.93 s`**) | `13,957,011 B` | **`4.51 s`** |
| **`trial-d` (`cm-container-media`)** | `486,220 B` (`7.54 s` / `7.77 s`) | `10,755,742 B` (`116.63 s` / `107.67 s`) | `2,889,981 B` (`48.38 s` / `47.91 s`) | `14,131,943 B` | `163.35 s` |
| `7z -mx9` / `-ms=on` | `494,741 B` (`1.25 s` / `0.11 s`) | `10,821,838 B` (`3.32 s` / `0.56 s`) | `2,883,458 B` (`0.92 s` / `0.16 s`) | `14,200,037 B` | `0.83 s` |
| `xz -9e` / `tar+xz` | `493,168 B` (`3.69 s` / `0.08 s`) | `10,825,764 B` (`8.52 s` / `0.54 s`) | `2,885,724 B` (`2.02 s` / `0.18 s`) | `14,204,656 B` | `0.81 s` |
| `gzip -9` / `tar+gzip` | `730,625 B` (`1.02 s` / `0.05 s`) | `11,139,195 B` (`1.27 s` / `0.33 s`) | `3,111,207 B` (`0.46 s` / `0.04 s`) | `14,981,027 B` | `0.43 s` |

### 3. Track 2 Per-Category Breakdown (`real-dev`, 20 files = `14,289,810 B`)

| Category (Raw Bytes) | `bato-main` | `trial-g` (`AURA`) | `trial-f` (`neural`) | `trial-a` (`cm-isse`) | `trial-c` (`fast-lzcm`) | `trial-e` (`bwt-wfc`) | `7z -mx9` |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Movies** (`7,464,153`: `mp4`, `webm`) | `7,395,072` (`134.4s`) | `7,426,029` (**`1.28s`**) | `7,401,202` (`76.8s`) | **`7,346,046`** (`102.5s`) | `7,351,558` (`21.0s`) | `7,443,177` (**`0.13s`**) | `7,401,235` (`0.15s`) |
| **JS** (`2,345,536`: `three`, `echarts`) | **`355,102`** (`40.2s`) | `408,807` (`8.54s`) | `395,135` (`18.8s`) | `359,000` (`35.6s`) | `375,688` (`6.38s`) | `483,571` (`0.37s`) | `482,009` (`0.06s`) |
| **CSS** (`513,849`: `bootstrap`, `.min`) | **`30,870`** (`12.5s`) | `39,596` (`1.78s`) | `36,897` (`3.46s`) | `31,651` (`6.77s`) | `34,845` (`1.49s`) | `58,125` (`0.09s`) | `50,337` (`0.02s`) |
| **Office** (`1,090,306`: `pptx`/`docx`/`xlsx`) | **`450,515`** (`44.4s`) | **`514,813`** (**`3.88s`**) | `517,021` (`16.4s`) | `546,018` (`15.6s`) | `557,209` (`4.12s`) | `583,422` (`0.45s`) | `673,387` (`0.08s`) |
| **PDF** (`1,016,315`: `tracemonkey.pdf`) | **`401,702`** (`50.7s`) | **`554,503`** (`20.4s`) | `602,970` (`33.5s`) | `791,911` (`14.5s`) | `792,662` (`2.79s`) | `695,910` (`0.82s`) | `801,773` (`0.06s`) |
| **Images** (`638,669`: `png`/`bmp`/`jpg`) | **`528,732`** (`28.7s`) | **`601,363`** (**`0.05s`**) | `601,470` (`2.36s`) | `604,427` (`8.94s`) | `603,221` (`2.39s`) | `602,523` (`0.10s`) | `611,308` (`0.03s`) |
| **Audio** (`691,886`: `wav`/`ogg`) | `680,887` (`12.7s`) | `681,080` (`2.94s`) | `679,174` (`6.24s`) | **`674,533`** (`9.43s`) | `675,786` (`1.74s`) | `689,171` (`0.05s`) | `685,343` (`0.08s`) |
| **Code/Data/ELF** (`529,096`) | `86,753` (`12.9s`) | `100,631` (`1.63s`) | `92,859` (`4.72s`) | **`86,692`** (`6.15s`) | `95,046` (`1.34s`) | `107,694` (`0.14s`) | `116,446` (`0.05s`) |

### 4. Track 4A — Everyday `>= 5 MiB` Single Files (`9` files = `71,687,049 B`) & Mixed Trees (`6` trees = `74,451,053 B`)

#### 9 Large Files (`71,687,049 B`)

| File (Raw Bytes) | `trial-g` (`AURA`) | `trial-e` (`bwt-wfc`) | `7z -mx9` | `xz -9e` | `gzip -9` |
|---|---:|---:|---:|---:|---:|
| `akiyo_qcif.y4m` (`11,406,644`) | **`1,360,577`** (`0.42s` dec) | `2,500,980` (`1.49s`) | `1,952,215` (`0.22s`) | `1,915,424` (`0.24s`) | `7,212,516` (`0.19s`) |
| `babylon_large.min.js` (`6,211,177`) | **`891,971`** (`16.93s`) | `1,034,098` (`0.82s`) | `928,670` (`0.09s`) | `924,576` (`0.11s`) | `1,301,174` (`0.06s`) |
| `large_styles.css` (`3,249,010`) | **`62,509`** (`11.46s`) | `92,767` (`0.10s`) | `114,090` (`0.03s`) | `100,316` (`0.03s`) | `180,103` (`0.02s`) |
| `movie_h264_large.mp4` (`5,510,872`) | **`4,875,038`** (`20.84s`) | `5,021,855` (`2.96s`) | `4,951,396` (`0.49s`) | `4,950,792` (`0.58s`) | `5,046,764` (`0.09s`) |
| `movie_vp9_large.webm` (`9,310,813`) | `9,310,835` (**`0.05s`**) | `9,307,176` (`0.52s`) | `9,284,397` (`0.37s`) | `9,288,116` (`0.31s`) | **`9,235,599`** (`0.13s`) |
| `rg_macos_macho` (`5,162,504`) | **`1,419,726`** (`15.18s`) | `1,698,671` (`0.90s`) | `1,424,155` (`0.13s`) | `1,426,856` (`0.14s`) | `1,976,874` (`0.07s`) |
| `symfony-v7.2.0.tar.gz` (`10,730,398`) | **`9,477,226`** (`8.28s`) | `10,730,420` (`0.06s`) | `10,697,591` (`0.24s`) | `10,702,144` (`0.26s`) | `10,681,236` (`0.13s`) |
| `typescript_large.js` (`9,043,048`) | `1,230,034` (**`0.41s`**) | `1,187,802` (`0.87s`) | `1,114,861` (`0.11s`) | **`1,108,676`** (`0.11s`) | `1,620,848` (`0.08s`) |
| `windows_python_embed.zip` (`11,062,583`) | **`10,208,160`** (`4.64s`) | `11,062,605` (`0.07s`) | `11,009,526` (`0.21s`) | `11,013,948` (`0.15s`) | `11,019,100` (`0.26s`) |
| **TOTAL (9 files = `71,687,049 B`)** | **`38,836,076`** (`54.17%`, `78.2s` dec) | `42,636,374` (`59.48%`, `7.79s`) | `41,476,901` (`57.86%`, `1.91s`) | `41,430,848` (`57.79%`, `1.94s`) | `48,274,214` (`67.34%`, `1.06s`) |

#### 6 Everyday Mixed Trees (`74,451,053 B`, all `empty_dirs_preserved=True`)

| Mixed Directory (Raw Bytes) | `trial-g` (`AURA`) | `trial-e` (`bwt-wfc`) | `7z -mx9 -ms=on` | `tar+xz -9e` | `tar+gzip -9` |
|---|---:|---:|---:|---:|---:|
| `windows-everyday` (`12,223,618`, 23 files) | `4,943,649` (`4.93s`) | `4,632,779` (`3.42s`) | **`3,710,734`** (`0.48s`) | `3,940,748` (`0.39s`) | `5,317,483` (`0.13s`) |
| `macos-everyday` (`10,872,117`, 23 files) | `4,351,006` (`4.24s`) | `4,256,677` (`2.61s`) | **`3,377,991`** (`0.32s`) | `3,645,672` (`0.36s`) | `4,931,308` (`0.11s`) |
| `php-everyday` (`6,659,178`, 1,584 files) | `877,435` (**`0.47s`**) | `906,353` (`7.08s`) | **`776,674`** (`0.19s`) | `779,464` (`0.08s`) | `1,145,883` (`0.06s`) |
| `node-npm-everyday` (`11,738,429`, 2,453 files) | `1,921,227` (**`1.64s`**) | `1,892,444` (`11.41s`) | **`1,602,350`** (`0.56s`) | `1,634,488` (`0.24s`) | `2,939,377` (`0.18s`) |
| `antigravity-sample` (`12,582,910`, 59 files) | `4,943,045` (`4.10s`) | `5,683,382` (`4.53s`) | **`4,091,000`** (`0.37s`) | `4,228,496` (`0.40s`) | `5,514,767` (`0.12s`) |
| `web-media-everyday` (`20,374,801`, 11 files) | `9,879,252` (`4.34s`) | `9,836,979` (`3.48s`) | `9,541,117` (`0.29s`) | **`9,526,404`** (`0.30s`) | `10,128,098` (`0.15s`) |
| **TOTAL (6 trees = `74,451,053 B`)** | `26,915,614` (`36.15%`, `19.72s` dec) | `27,208,614` (`36.55%`, `32.53s`) | **`23,099,866`** (`31.03%`, `2.22s`) | `23,755,272` (`31.91%`, `1.76s`) | `29,976,916` (`40.26%`, `0.76s`) |

### 5. Phase 2 Architectural Conclusions (What Worked, What Failed, & Design for Clean-Slate Bato Format 2.0)
1. **What Worked Spectacularly:**
   - **`trial-g` (`AURA`) won 7 of 9 large real-world files** (crushing `7z -mx9` by **`-2.64 MB`** and `xz -9e` by **`-2.59 MB`** across `71.69 MB`), including `-1.22 MB` on `symfony-v7.2.0.tar.gz`, `-801 KB` on `windows_python_embed.zip`, `-555 KB` on `akiyo_qcif.y4m` (`0.42 s` decode!), `-38%` vs. `xz` on DaisyUI `large_styles.css`, and `-76 KB` on `movie_h264_large.mp4`.
   - **`trial-g` (`AURA`) led all 7 prototypes on Office, PDF, and Images** while decoding **`9.6×` faster than `bato-main`** across Tracks 1–3 (`55.07 s` vs. `530.32 s`), beating `bato-main` head-to-head on `hopper.bmp` (`20,290 B` at `180×` faster decode), `movie_clip.webm` (`44×` faster), and `compressed_audio.ogg` (`4.3×` faster), and bypassing `movie_clip.mp4` / `movie_vp9_large.webm` at `140–182 MB/s`.
   - **`trial-a` (`cm-isse`)** reached `340,957 B` on Canterbury (within `1.5%` of `bato-main` `335,885 B`), beating `bato-main` on `ptt5`, `sum`, `real-dev` audio, movies, and code/data/ELF; **`trial-b`** beat `bato-main` on `kennedy.xls` (`12,998 B`); **`trial-c`** hit `354,104 B` in `5.61 s` decode at `20 MiB` RAM.
2. **Exact Gaps Exposed Honestly (Must Fix in Phase 4 Clean-Slate Bato Format 2.0):**
   - **Large Multi-File Directory Gap (`-3.8 MB` vs. `7z -mx9 -ms=on` on `windows`/`macos`/`node`/`antigravity` trees):** `trial-g`'s `4 MiB` BWT blocks cannot capture cross-file repeats `> 4 MiB` apart across multi-DLL/Mach-O/Node/IDE directories where `7z` uses a `64 MiB` solid LZMA dictionary. **Phase 4 Fix:** Add a **RAM-scaled `64–256 MiB` global Long-Range LZ77 / Match-Pre-Coder + LZMA-class / LZ-CM solid backend** inside AURA so large mixed directories crush `7z -mx9 -ms=on` too!
   - **Canterbury CM Strength Gap (`372.7 KB` on `trial-g` vs. `335.9 KB` on `bato-main` and `341.0 KB` on `trial-a`):** `trial-g`'s `cm_aura` had smaller hash tables & weaker record alignment (`kennedy.xls` `20.8 KB` vs. `trial-b` `13.0 KB`). **Phase 4 Fix:** Port `trial-a`'s deeper Order 0..7 + 4-stage ISSE + `trial-b`'s `kennedy.xls` record model into AURA's self-pruning multi-core AVX2 CM core to beat `bato-main` (`< 335,885 B`) on Canterbury!
   - **PNG & PDF Recipe Overhead (`kodim03.png` raw fallback `502.9 KB` vs. `bato-main` `431.7 KB`; `tracemonkey.pdf` `554.5 KB` vs. `401.7 KB`):** Tighter zlib-level-aware DEFLATE predictive matching + full multi-object PDF stream/font pooling will recover `~220+ KB` across `real-dev` and `real-mixed-dir`.

**Phase 2 State Checkpoint:** Complete (`7` trials A–G evaluated across Canterbury, `real-dev` + movies/CSS/JS, `real-mixed-dir`, and `real-large` 9 files + 6 everyday trees). Winning architecture locked: **Bato Format 2.0 = Enhanced AURA** (Recursive Media/Container Unwrapping + Fast 2D Image/JPEG/PCM/Bilevel + Instant GPU/CPU Entropy Gate + Global `64–256 MiB` Long-Range LZ / LZ-CM + Multi-Core `K=8` BWT-KL-rANS + Upgraded Order 0..7 ISSE/Record/GRU Self-Pruning Parallel CM + Dynamic OpenCL GPU/VRAM & 90% RAM Auto-Budget). Proceeding immediately to **Phase 3 (Fresh `AGENTS.md`, `.agents/skills/`, `BLUEPRINT.md`, `CHANGELOG.md`, `docs/`, `docs/wiki/`)**.


