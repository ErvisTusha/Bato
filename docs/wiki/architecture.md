# Architecture

[← Wiki Index](index.md)

## Crate & Module Layout

| Path | Responsibility |
| :--- | :--- |
| [src/main.rs](../../src/main.rs) | CLI parsing, library calls, formatted/JSON reporting only |
| [src/lib.rs](../../src/lib.rs) | Public Rust API (`compress*`, `decompress*`, archive & frame helpers) |
| [src/core/mod.rs](../../src/core/mod.rs) | Core module wiring (`gpu` feature-gated with [gpu_cpu.rs](../../src/core/gpu_cpu.rs) CPU fallback) |
| [src/core/types.rs](../../src/core/types.rs) | Format constants (`VERSION_MAJOR=1`, `VERSION_MINOR=25`), geometry defaults, `BatoError` |
| [src/core/frame.rs](../../src/core/frame.rs) | Stream header/footer, segment slicing, streaming encode/decode orchestration |
| [src/core/codec.rs](../../src/core/codec.rs) | Memory admission (`admit`) and ordered segment worker pool (`HOST_RESERVE = 64 MiB`, `STACK_MEMORY = 2 MiB`) |
| [src/core/checksum.rs](../../src/core/checksum.rs) | Castagnoli CRC32C checksums |
| [src/core/memory/](../../src/core/memory/mod.rs) | `MemoryBudget` (`Auto` = `floor(9 * available / 10)`), `HostBudget`, `ManagedVec`, OS probes (`available.rs`) |
| [src/core/safe_fs/](../../src/core/safe_fs/mod.rs) | Traversal/symlink/device guards, portable path validation, staged atomic extraction (`output.rs`) |
| [src/core/jobs.rs](../../src/core/jobs.rs) | Checkpoint/pause/resume job state & sealed streams ([jobs/sealed.rs](../../src/core/jobs/sealed.rs)) |
| [src/core/recovery.rs](../../src/core/recovery.rs) | External salvage index (`recovery-index`) and damaged archive reconstruction (`recover`) |
| [src/core/archive.rs](../../src/core/archive.rs) | Directory catalogue serialization, grouping, managed multi-volume/encrypted operations |
| [src/core/cm/mod.rs](../../src/core/cm/mod.rs) | Integer-only context-mixing engine and independent block coders |
| [src/core/gpu/mod.rs](../../src/core/gpu/mod.rs) | Optional GPU byte-filter scheduler and CUDA/wgpu/native backends |
| [src/core/diagnostics.rs](../../src/core/diagnostics.rs) | `#[cfg(test)]` allocation observer (sole allowed global mutable state) |

## Stream & Segment Execution Flow

```mermaid
flowchart LR
    Input["Input bytes or Directory catalogue"] --> Frame["frame.rs: Header (v1.25) + Segment split (default 64 MiB)"]
    Frame --> Admit["codec.rs: admit() under MemoryBudget (90% RAM, 10% headroom)"]
    Admit --> Pool["Ordered Segment Worker Pool"]
    Pool --> GPU["Optional GPU filters (delta 1/2/4, shuffle 2/4) or CPU fallback"]
    Pool --> CM["cm/segment.rs: Exact byte-cost selection (independent blocks 2..7 vs CM chunks 0..1)"]
    GPU --> CM
    CM --> Checksum["checksum.rs: Block + Stream CRC32C"]
    Checksum --> Output["Out-of-order workers -> Ordered stream / safe_fs staged extraction"]
```

## Resource & Safety Defaults

- **Threads & RAM:** Default `--threads 0` (all CPUs, capped at `MAX_THREADS = 256`) and `--memory-budget auto` (90% of `effective_available_memory()`, preserving 10% headroom).
- **Geometry:** `DEFAULT_SEGMENT_SIZE = 64 MiB`, `DEFAULT_CHUNK_SIZE = 256 KiB` (`MAX_CHUNK_SIZE = 1 MiB`), `DEFAULT_TABLE_LOG2 = 22`, `MIN_AUTO_SEGMENT = 64 KiB` (see [src/core/types.rs](../../src/core/types.rs)).
- **Safe Extraction:** All lengths, segment boundaries, and `DecodeLimits` are validated before allocation; directory extraction runs through `safe_fs/` staging before final placement.

## Refactor Modularity Targets

Per `AGENTS.md`, modules should stay single-purpose and under ~800 lines. Current oversized files where new behavior should extract cohesive submodules rather than adding bulk:
- [src/core/cm/segment.rs](../../src/core/cm/segment.rs) (1,752 lines)
- [src/core/archive.rs](../../src/core/archive.rs) (1,093 lines)
- [src/main.rs](../../src/main.rs) (1,058 lines)
- [src/core/frame.rs](../../src/core/frame.rs) (1,025 lines)
- [src/core/archive/managed.rs](../../src/core/archive/managed.rs) (947 lines)
