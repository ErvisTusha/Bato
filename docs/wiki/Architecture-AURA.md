# Architecture — Enhanced AURA (Bato Format 2.0)

**AURA (Asymmetric Universal Residual Architecture)** shifts discovery and optimization compute onto the encoder (using all CPU cores, RAM, and GPU/VRAM when available) while keeping decompression fast, pure-integer, and bit-identical across hardware and thread counts.

## Pipeline Stages (Single Implicit Mode, 100% Byte-Driven)

1. **Whole-File SHA-256 + Sub-File FastCDC Deduplication (Directories):**
   - Exact duplicate files collapse to one unique object via SHA-256 + byte verification.
   - Large non-container files (`>= 64 KiB`) are split with Gear rolling-hash **FastCDC** (`8–128 KiB` chunks) to deduplicate shared sub-file blocks across mixed directory trees.
2. **Instant GPU / Multi-Core Byte-Entropy Gate:**
   - Screens `64 KiB` blocks via integer entropy & byte-signature inspection.
   - High-entropy incompressible payloads (already-compressed `.mp4`/`.webm`/`.ogg`, encrypted blobs) skip heavy models immediately (`>140 MB/s` decode, minimal fixed header).
3. **Recursive Byte-Driven Container & Media Unwrapping (`depth <= 4`):**
   - Purely byte-driven (never dispatches by extension/MIME) with mandatory encoder-side bit-exact inverse verification before acceptance.
   - Covers PNG (multi-IDAT + all 5 scanline filters), ZIP/Office (`DOCX`/`PPTX`/`XLSX`/`JAR`/`APK`), PDF (all `/FlateDecode` streams including `/Predictor 10..15` & TIFF predictor), gzip/zlib, BMP/PPM/PGM, raw Y4M video (temporal inter-frame deltas), and x86/x64 bijective `E8`/`E9`/`0F 8x` branch filtering.
   - Recursively unwraps nested PNGs, JPEGs, BMPs, WAVs, XMLs, and zlib streams found inside ZIP/Office/PDF containers into homogeneous solid pools.
4. **Fast Media Specialists:**
   - **2D Adaptive Image Codec:** Wrap-free `(G, R-G, B-G, [A])` decorrelation + 4-predictor ensemble (MED, ClampedGrad, Avg, Planar) + JPEG-LS quantized-gradient bias correction + adaptive range coding.
   - **Lossless Baseline JPEG (`SOF0`) Recompressor:** Bit-exact Huffman/DCT coefficient recompression with 2D MED DC prediction and band/neighbor-conditioned AC coding.
   - **16-Bit PCM WAV Audio:** Mid-Side stereo decorrelation + integer Q12 order-4 Gradient Adaptive Lattice (GAL) predictor.
   - **2D Bilevel Spatial Coder:** Detects PBM `P4` and periodic 1bpp fax rasters (`ptt5`), using a 16-bit causal neighborhood `StateMap`.
5. **Global Long-Range LZ (`64–256 MiB` RAM-Scaled) + Multi-Core Fast Core (`BWT-KL-rANS`):**
   - Long-range cross-file match elimination closes the multi-megabyte solid-dictionary gap on large executable/Node/PHP/IDE directory trees.
   - Cost-gated reversible statistical BPE/token grammar + linear-time `SA-IS` cyclic BWT with `K=8` parallel inverse-BWT checkpoints + adaptive 4-tier WFC/MTF-2 + RLE0 + Information-Bottleneck (`KL`) clustered 8-lane AVX2 SIMD rANS.
6. **Asymmetric Self-Pruning Parallel Precision Core (`CM + GRU`):**
   - Engaged strictly when it beats the fast core on measured byte size: Order `0..7` 4-way 64B-aligned CMs + 4-stage ISSE + 4B/8B Match + O(1) Period `2..=512` Record + Word/Delimiter + Sparse + pure-integer AVX2/GPU GRU (`H=32`).
   - One-pass prefix analysis emits a 16-bit active-model header mask so dead sub-models cost zero decode cycles, parallelized across deterministic independent segments.
