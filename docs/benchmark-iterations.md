# Bato Benchmark Iterations

All measurements are **strictly serialized** (idle host, single child process via `os.wait4`, `100%` byte-for-byte SHA-256 / tree-snapshot lossless verification). **Calgary (`3,251,493 B`) is strictly held out until Final Evaluation.**

---

## Iteration 0 — Pre-Rewrite `main` Baseline Anchor (`c5db485`, `2026-12-03`)

Reference binary saved at `artifacts/baseline-main/bato` (`3,125,272 B`, SHA-256 `bc172f6e...`), always run uncapped (`timeout=None`).

### Frozen Canterbury (`11` files, `2,810,784 B`)
| Engine | Compressed Bytes | Ratio | Encode (wall) | Decode (wall) | Peak Dec RSS |
|---|---:|---:|---:|---:|---:|
| `bato-main` (`c5db485`) | **`335,885`** | `11.95%` | `95.281 s` | `64.000 s` | `324,624 KiB` |
| `xz -9e` | `493,168` | `17.55%` | `3.687 s` | `0.083 s` | — |
| `7z -mx9` | `494,741` | `17.60%` | `1.247 s` | `0.111 s` | — |
| `bzip2 -9` | `542,710` | `19.31%` | `0.336 s` | `0.168 s` | — |
| `zip -9` | `729,024` | `25.94%` | `1.530 s` | `0.781 s` | — |
| `gzip -9` | `730,625` | `25.99%` | `1.019 s` | `0.054 s` | — |

---

## Iteration 1 — Phase 2 Multi-Domain 7-Trial Shootout (`2026-12-03`, commit `c452bfe`)

### Tracks 1 + 2 + 3 Combined (`21,164,135 B` total across Canterbury + 20-file `real-dev` + `real-mixed-dir`)
| Engine | Track 1 Canterbury (`2.81 MB`) | Track 2 `real-dev` (`14.29 MB`) | Track 3 `real-mixed-dir` (`4.06 MB`) | Total Bytes | Total Decode Wall |
|---|---:|---:|---:|---:|---:|
| `bato-main` (uncapped) | **`335,885`** (`64.00 s`) | **`9,929,633`** (`336.43 s`) | **`2,180,500`** (`129.89 s`) | **`12,446,018`** | `530.32 s` |
| `trial-f` (`neural-gru-cm`) | `478,680` (`13.60 s`) | `10,326,728` (`162.29 s`) | `2,501,368` (`70.59 s`) | `13,306,776` | `246.47 s` |
| **`trial-g` (`AURA`, GPU+MC)** | **`372,674`** (**`6.62 s`**) | **`10,326,822`** (**`40.48 s`**) | **`2,758,284`** (**`7.97 s`**) | **`13,457,780`** | **`55.07 s`** |
| `trial-a` (`cm-isse`) | `340,957` (`36.54 s`) | `10,440,278` (`199.49 s`) | `2,714,894` (`63.35 s`) | `13,496,129` | `299.39 s` |
| `trial-b` (`ppm-mix`) | `352,659` (`34.12 s`) | `10,471,296` (`211.34 s`) | `2,715,111` (`68.17 s`) | `13,539,066` | `313.63 s` |
| `trial-c` (`fast-lzcm`) | `354,104` (`5.61 s`) | `10,486,015` (`41.22 s`) | `2,762,351` (`11.44 s`) | `13,602,470` | `58.27 s` |
| `trial-e` (`bwt-wfc-hybrid`) | `424,054` (`0.43 s`) | `10,663,593` (`2.15 s`) | `2,869,364` (`1.93 s`) | `13,957,011` | **`4.51 s`** |
| `trial-d` (`cm-container-media`) | `486,220` (`7.77 s`) | `10,755,742` (`107.67 s`) | `2,889,981` (`47.91 s`) | `14,131,943` | `163.35 s` |
| `7z -mx9` / `-ms=on` | `494,741` (`0.11 s`) | `10,821,838` (`0.56 s`) | `2,883,458` (`0.16 s`) | `14,200,037` | `0.83 s` |
| `xz -9e` / `tar+xz` | `493,168` (`0.08 s`) | `10,825,764` (`0.54 s`) | `2,885,724` (`0.18 s`) | `14,204,656` | `0.81 s` |

### Track 4A — Everyday `>= 5 MiB` Files (`71,687,049 B`) & Mixed Trees (`74,451,053 B`)
| Engine | 9 Large Files (`71.69 MB`) | 6 Everyday Mixed Trees (`74.45 MB`) |
|---|---:|---:|
| **`trial-g` (`AURA`)** | **`38,836,076 B`** (`54.17%`, `78.22 s` dec) — **#1 by `-2.59 MB` vs. `xz`, `-2.64 MB` vs. `7z`** | `26,915,614 B` (`36.15%`, `19.72 s` dec) |
| `trial-e` (`bwt-wfc-hybrid`) | `42,636,374 B` (`59.48%`, `7.79 s` dec) | `27,208,614 B` (`36.55%`, `32.53 s` dec) |
| `7z -mx9` / `-ms=on` | `41,476,901 B` (`57.86%`, `1.91 s` dec) | **`23,099,866 B`** (`31.03%`, `2.22 s` dec) |
| `xz -9e` / `tar+xz` | `41,430,848 B` (`57.79%`, `1.94 s` dec) | `23,755,272 B` (`31.91%`, `1.76 s` dec) |
| `gzip -9` / `tar+gzip` | `48,274,214 B` (`67.34%`, `1.06 s` dec) | `29,976,916 B` (`40.26%`, `0.76 s` dec) |

*Next entries will record Phase 4 Milestone A (`bato 0.9.0`, Format `2.0`), Milestone B optimization cycles, and the Final Rigorous Canterbury + Held-Out Calgary evaluation.*
