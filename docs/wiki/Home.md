# Bato Clean-Slate Wiki (`Format 2.0` / Enhanced AURA)

Welcome to the clean-slate **Bato (Format 2.0)** engineering wiki. Every page here documents our original, `MIT OR Apache-2.0` pure-Rust universal lossless archiver built from scratch on the `neon` branch.

## Pages
- [Architecture — Enhanced AURA](Architecture-AURA.md): The asymmetric universal compression pipeline, recursive container unwrapping, media specialists, long-range LZ, `K=8` BWT-KL-rANS, and self-pruning parallel CM+GRU.
- [Zero Trust Security](Zero-Trust-Security.md): Threat model, checked arithmetic, anti-OOM/bomb defenses, CRC32C/SHA-256/AEAD integrity, path/symlink rejection, and atomic staging.
- [Hardware, Multicore & GPU](Hardware-and-GPU.md): Automatic CPU core utilization, 90% RAM/VRAM safety budgets, dynamic OpenCL GPU compute kernels, and scalar/AVX2/GPU bit-identity parity.
- [Archive & CLI Reference](Archive-and-CLI.md): Complete CLI commands, directory archiving, selective extraction, indexed/encrypted envelopes, recovery salvage, split volumes with Reed-Solomon parity, and resumable checkpoints.

## Related Project Documents
- [BLUEPRINT.md](../../BLUEPRINT.md) — Architectural design and roadmap
- [CHANGELOG.md](../../CHANGELOG.md) — Verified milestones
- [HISTORY.md](../../HISTORY.md) — Append-only experiment and decision ledger
- [Format 2.0 Specification](../format.md) — Binary wire layout
- [Benchmark Iterations](../benchmark-iterations.md) — Serialized benchmark trajectory
