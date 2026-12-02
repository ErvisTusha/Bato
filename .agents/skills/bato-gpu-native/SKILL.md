---
name: bato-gpu-native
description: Guides changes to Bato's GPU byte-filter backends (CUDA, wgpu, HIP, Level Zero, Metal), native C ABI plugins, build.rs bundling, and GPU measurement gates. Use when editing src/core/gpu/, src/core/gpu_cpu.rs, native/, build.rs, or GPU CI workflows.
---

# Bato GPU & Native SDK Backends

Authoritative references (read on demand):
- [native/README.md](../../../native/README.md) — SDK build & single-file bundling instructions.
- [docs/gpu-branch-plan.md](../../../docs/gpu-branch-plan.md) — GPU audit, telemetry plan, and retention bar.

## Non-negotiable GPU contracts
1. **One universal executable per OS/arch:** Default Cargo features must remain
   `cuda`, `hip`, `level-zero`, `metal`, `wgpu` with `Compute::Auto` as default
   and full CPU fallback. Always verify with `python3 scripts/check_universal_features.py`.
2. **Exact byte parity:** GPU filters must preserve the wire format and produce
   identical bytes to CPU reference (`src/core/gpu_cpu.rs` / `src/core/cm/filters.rs`).
   Missing explicit backends return `BatoError::{Cuda,Wgpu,Native}` — never silently
   claim GPU execution.
3. **Measured-win retention bar:** Do not polish GPU code that cannot demonstrate
   measured size or decode wins on real workloads. Remove dead or probe-only GPU
   paths when proven unused or net-negative (noting `nvcc` is needed to regenerate
   `native/cuda/kernels.ptx` via `scripts/regenerate_cuda_ptx.sh`).
4. **Honest hardware reporting:** Explicitly list untested vendor backends (e.g.,
   HIP, Level Zero, Metal, multi-GPU) when running on hosts without those devices.

## Key files & build hooks
- Rust scheduler & operations: `src/core/gpu/scheduler.rs`, `device.rs`, `operations/filters.rs`.
- Backends: `src/core/gpu/backend/{cuda/mod.rs,wgpu/mod.rs,native.rs}`.
- Native ABI & sources: `native/include/bato_gpu_backend.h`, `native/{cuda,hip,level_zero,metal,reference}/`.
- Build/bundling: `build.rs` (`BATO_BUNDLE_{HIP,LEVEL_ZERO,METAL}_LIBRARY`, `BATO_REQUIRE_BUNDLED_NATIVE=1`),
  `scripts/build_native_backends.{sh,ps1}`.

## Verification
Run the Tier 1/2 + **CPU-only**, **isolated backend**, and **native C ABI**
checks from `bato-verification`. On GPU-equipped hosts, compare CPU vs GPU paths with:
```bash
python3 scripts/benchmark_bato_table.py --branch-bin target/release/bato --show-usage --gpu-compute auto
```
Verify `--stats` launch counts and processed filter bytes match expectations.
