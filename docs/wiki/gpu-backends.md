# GPU Backends & Native SDK Plugins

[← Wiki Index](index.md)

See [native/README.md](../../native/README.md) for SDK build commands and [docs/gpu-branch-plan.md](../gpu-branch-plan.md) for the audit and retention criteria.

## Universal Binary Contract

Bato ships **one universal executable per OS/architecture**, never per-GPU binaries.
- `Cargo.toml` default features enable all five interfaces: `cuda`, `hip`, `level-zero`, `metal`, `wgpu` (plus `gpu = ["cuda", "wgpu"]` alias).
- `Compute::Auto` is the default (`--compute auto`), discovering devices and falling back cleanly to CPU ([src/core/gpu_cpu.rs](../../src/core/gpu_cpu.rs)).
- Explicit backend selection (`--compute cuda|hip|level-zero|metal|wgpu`) returns `BatoError::{Cuda,Wgpu,Native}` if unavailable rather than silently running on CPU.
- Static CI check: `python3 scripts/check_universal_features.py`.

## What Runs on the GPU

- **Active archive workload:** Only the 5 reversible byte filters (**delta 1/2/4** and **byte-shuffle 2/4**) run on GPU backends via [src/core/gpu/operations/filters.rs](../../src/core/gpu/operations/filters.rs) and [scheduler.rs](../../src/core/gpu/scheduler.rs).
- **CPU-only workloads:** All context mixing, arithmetic/Huffman/ANS coding, and CRC32C checksums run on CPU and are identical regardless of `--compute`.
- **Probe-only modules:** [src/core/gpu/matvec.rs](../../src/core/gpu/matvec.rs), [streams.rs](../../src/core/gpu/streams.rs), and their `.wgsl` / CUDA kernels are used by `examples/gpu_probe.rs`, not archive compression.
- **Retention bar:** GPU paths are kept only when measured to improve compressed size or decompression speed with byte-identical output ([docs/gpu-branch-plan.md](../gpu-branch-plan.md)).

## Backend Architecture & Native C ABI

| Component | Path | Notes |
| :--- | :--- | :--- |
| Scheduler & device pool | [scheduler.rs](../../src/core/gpu/scheduler.rs), [device.rs](../../src/core/gpu/device.rs), [filters.rs](../../src/core/gpu/filters.rs) | Coordinates multi-device slots; matches CUDA & wgpu PCI IDs (preferring CUDA) |
| CUDA backend | [backend/cuda/](../../src/core/gpu/backend/cuda/mod.rs), [kernels.cu](../../native/cuda/kernels.cu), [kernels.ptx](../../native/cuda/kernels.ptx) | Embedded `sm_75` PTX loaded dynamically via `libloading` (`scripts/regenerate_cuda_ptx.sh` uses `nvcc`) |
| wgpu backend | [backend/wgpu/](../../src/core/gpu/backend/wgpu/mod.rs), [byte_filters.wgsl](../../src/core/gpu/backend/wgpu/byte_filters.wgsl) | Portable Vulkan / DX12 / Metal fallback |
| Native plugin loader | [backend/native.rs](../../src/core/gpu/backend/native.rs), [hip.rs](../../src/core/gpu/backend/hip.rs), [level_zero.rs](../../src/core/gpu/backend/level_zero.rs), [metal.rs](../../src/core/gpu/backend/metal.rs) | Loads vendor plugins via C ABI; validates every native output against CPU reference |
| Native C ABI & sources | [bato_gpu_backend.h](../../native/include/bato_gpu_backend.h), [filters.hip](../../native/hip/filters.hip), [filters.cpp](../../native/level_zero/filters.cpp), [filters.mm](../../native/metal/filters.mm), [test_abi.c](../../native/reference/test_abi.c) | Reference C fixture tests ABI parity in CI without vendor GPU hardware |
| Compile-time embedding | [build.rs](../../build.rs), [build_native_backends.sh](../../scripts/build_native_backends.sh), [build_native_backends.ps1](../../scripts/build_native_backends.ps1) | Embeds built plugins via `BATO_BUNDLE_{HIP,LEVEL_ZERO,METAL}_LIBRARY` (`BATO_REQUIRE_BUNDLED_NATIVE=1` in release workflows) |
