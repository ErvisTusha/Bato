# Context-Mixing (CM) Engine

[← Wiki Index](index.md)

The CM engine lives in [src/core/cm/](../../src/core/cm/mod.rs). It is pure Rust and strictly **integer-only**, enforced in CI by the `cm_sources_are_integer_only` unit test (rejecting `f32`/`f64`, float literals, and float exponents).

## Format & Normative Primer

- **Version window:** Writes format `1.25`; decodes `1.22..=1.25` ([src/core/types.rs](../../src/core/types.rs), [tests/supported_versions.rs](../../tests/supported_versions.rs), [docs/format.md](../format.md)).
- **Primer:** [src/core/cm/primer.bin](../../src/core/cm/primer.bin) (104,049 bytes, SHA-256 `add44b9a887b2d00ac973cf83b35f5f78ed2a42b265cdd22cd463ea63ee3bb20`) is normative. Unless chunk bit 6 is set (tested for segments `<= 16 MiB`), encoder and decoder train fresh segment models byte-for-byte on the primer before coding segment bytes.

## Three-Stage Predictor Ensemble

Implemented in [src/core/cm/predictor/mod.rs](../../src/core/cm/predictor/mod.rs) with one shared probability/update model for encoder and decoder:

```mermaid
flowchart LR
    Front["predictor/front.rs: Front (context models, ISSE, match, record)"] --> Mixing["predictor/mixing.rs: Mixing (3 layer-1 mixers + 4 experts + final mixer)"]
    Mixing --> Calibration["predictor/calibration.rs: Calibration (8 chained APM stages)"]
    Calibration --> Coder["coder.rs: Arithmetic coder"]
```

- **Serial vs. pipelined encode:** Decoders run `Front -> Mixing -> Calibration` bit-by-bit. Encoders know all bits ahead of time and can use [predictor/pipeline.rs](../../src/core/cm/predictor/pipeline.rs) (`Stages::Pipelined`, `BATCH_BITS = 256`, `BATCHES = 3` bounded `sync_channel`s) to run the three stages on separate threads with **bit-exact** identical probabilities.
- **SIMD kernels:** [src/core/cm/simd.rs](../../src/core/cm/simd.rs) provides `Dispatch::Native` (runtime-checked AVX2 on `x86_64`) and `Dispatch::Scalar`, tested for exact bit-level parity.

## Component Map (`src/core/cm/`)

| Area | Files | Role |
| :--- | :--- | :--- |
| **Segment & fast trials** | [segment.rs](../../src/core/cm/segment.rs), [fast.rs](../../src/core/cm/fast.rs), [descriptor.rs](../../src/core/cm/descriptor.rs), [primer_cache.rs](../../src/core/cm/primer_cache.rs), [raw_noise.rs](../../src/core/cm/raw_noise.rs) | Exact framed byte-cost competition (`2..=7` vs `0..=1`), shared trained primer reuse across compatible small segments, fast incompressible/raw shortcut |
| **Context models** | `models/` ([order.rs](../../src/core/cm/models/order.rs), [word.rs](../../src/core/cm/models/word.rs), [matcher.rs](../../src/core/cm/models/matcher.rs), [record.rs](../../src/core/cm/models/record.rs), [neighbors.rs](../../src/core/cm/models/neighbors.rs), [stride.rs](../../src/core/cm/models/stride.rs), [rows.rs](../../src/core/cm/models/rows.rs)) | Order contexts, word/text models, 4-way associative match, periodic record, 2D/stride & row experts |
| **Probability & mixing** | [context_map.rs](../../src/core/cm/context_map.rs), [table.rs](../../src/core/cm/table.rs), [state.rs](../../src/core/cm/state.rs), [adapt.rs](../../src/core/cm/adapt.rs), [isse.rs](../../src/core/cm/isse.rs), [mixer.rs](../../src/core/cm/mixer.rs), [apm.rs](../../src/core/cm/apm.rs), [logistic.rs](../../src/core/cm/logistic.rs), [hash.rs](../../src/core/cm/hash.rs) | Bit-history state tables, ISSE chains, integer logistic squash/stretch, log-odds mixers, 8-stage APM |
| **Entropy & coding** | [coder.rs](../../src/core/cm/coder.rs), [huffman.rs](../../src/core/cm/huffman.rs), [ans.rs](../../src/core/cm/ans.rs), [varint.rs](../../src/core/cm/varint.rs) | Arithmetic coding, canonical static Huffman (length-limited <= 15 bits), ANS, LEB128 varints |
| **Transforms & specialized blocks** | [filters.rs](../../src/core/cm/filters.rs), [x86.rs](../../src/core/cm/x86.rs), [lz.rs](../../src/core/cm/lz.rs), [spatial.rs](../../src/core/cm/spatial.rs), [numbers.rs](../../src/core/cm/numbers.rs), [fragments.rs](../../src/core/cm/fragments.rs), `deflate/` | Delta/byte-shuffle filters, x86 call/jmp/RIP transform, LZ77 literal/copy, 2D spatial, contextual digit runs, fragment coding, DEFLATE recompression (`deflate/{mod,container,predict,recipe}.rs`) |
| **Profiling** | [profile.rs](../../src/core/cm/profile.rs) | Per-stage timing and bit attribution behind `bato --timing` |

## Profiling & Ablation

- **Step timing:** `bato --timing <input>` prints encode/decode stage breakdowns.
- **Step ablation:** `python3 scripts/ablate.py` measures size cost vs. time share for model steps before keeping or adding predictor stages.
