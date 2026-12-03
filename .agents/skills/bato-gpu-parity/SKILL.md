---
name: bato-gpu-parity
description: Enforces dynamic OpenCL/GPU discovery, 90% VRAM safety caps, pure-integer deterministic GPU kernels, graceful CPU fallback, and bit-exact scalar/SIMD/GPU parity tests.
---

# Bato GPU, SIMD, & Hardware Parity

## Design Invariants
1. **Dynamic zero-bloat GPU discovery:** Load `libOpenCL.so.1` / platform OpenCL dynamically via FFI (`// SAFETY:` on every FFI call) so builds remain pure Rust with zero hard CUDA/OpenCL build-time dependencies and run on CPU-only machines cleanly.
2. **90% safety headroom:** Enforce `ram_budget = (usable_ram * 9) / 10` and `vram_budget = (device_global_mem * 9) / 10`, clamped by `CL_DEVICE_MAX_MEM_ALLOC_SIZE`. Never allocate unbounded device buffers; fall back gracefully to multi-core CPU if VRAM is insufficient or any OpenCL call returns an error.
3. **Pure-integer deterministic kernels only:** GPU kernels (`aura_entropy_screen`, `aura_ycc_med_2d`, `aura_bwt_bucket_hist`, `aura_gru_batch_matvec`) MUST use strictly integer 32/64-bit arithmetic—zero floating-point operations—so GPU, AVX2/NEON, and scalar CPU produce **bit-identical** results.
4. **Parity tests required:** Every `unsafe` AVX2/NEON intrinsic and GPU kernel wrapper MUST have a `// SAFETY:` block and a `cargo test --release` unit test comparing outputs bit-for-bit against the safe scalar Rust implementation.
5. **Enable GPU only on measured win:** Only route a workload to GPU when the transfer + kernel latency beats multi-core CPU with `0` bytes size difference.
