# Hardware Utilization, Multicore, SIMD & GPU Parity

Bato automatically scales to all available host resources while enforcing a strict **10% safety headroom margin** and **100% bit-identical output** across thread counts and hardware backends.

## CPU & RAM Auto-Budget
- **Threads (`--threads N`, default `0` = all logical cores):** Queries `std::thread::available_parallelism()` and executes independent archive pools, segments, and `K=8` multi-start inverse-BWT partitions via deterministic ordered thread scopes (`parallel_map_ordered`).
- **RAM (`--memory-budget auto|BYTES`, default `auto`):** Reads OS usable memory (`/proc/meminfo` `MemAvailable` + cgroup limits on Linux, safe fallbacks on other platforms) and caps total admitted working memory at `90%` (`>= 64 MiB` minimum safe floor). Under tight `--memory-budget`, Bato automatically lowers worker concurrency and scales model tables to survive without OOM.
- **Bit-Identical Determinism:** All compression models, predictors, mixers, and entropy coders use strictly integer deterministic math (zero `f32`/`f64`), guaranteeing identical output bytes across `1` vs. `N` threads and across CPU architectures.

## Dynamic OpenCL GPU & VRAM Compute (`--compute auto|cpu|gpu`, `--gpu-info`)
- **Zero Build-Time GPU SDK Dependency:** Dynamically loads `libOpenCL.so.1` / `libOpenCL.so` (or macOS OpenCL framework) at runtime via POSIX `dlopen`/`dlsym` (`// SAFETY:` on every FFI call). Builds cleanly in pure Rust on CPU-only hosts.
- **90% VRAM Headroom:** Queries `CL_DEVICE_GLOBAL_MEM_SIZE` and `CL_DEVICE_MAX_MEM_ALLOC_SIZE`, capping GPU buffer allocations strictly at `90%` of VRAM.
- **Pure-Integer OpenCL C 1.2 Kernels:**
  - `aura_entropy_screen`: parallel `64 KiB` chunk histogram & integer entropy screening
  - `aura_ycc_med_2d`: parallel 2D `(G, R-G, B-G)` + MED pixel residualization
  - `aura_bwt_bucket_hist`: parallel 256-bucket BWT histogramming
  - `aura_gru_batch_matvec`: batched `[B x H]` exact `i32` GRU matrix-vector multiply
- **Graceful Fallback & Parity:** When 0 GPU devices are attached (or VRAM is insufficient), `--compute auto` falls back cleanly to bit-identical multi-core AVX2/NEON/scalar CPU. `--compute gpu` reports a typed error when no GPU is present. Every AVX2/GPU path is verified bit-identical against scalar Rust in `cargo test --release`.
