# Archive & CLI Reference (Format 2.0)

Bato uses a **single implicit strongest mode**—there are no compression level flags (`-1..-9`) or quality profiles.

## Single-File & Stream Commands
- `bato [-c] [FILE] [-o PATH] [-f]` — Compress file (or stdin `-`) to output (or stdout `-`).
- `bato -d [FILE] [-o PATH] [-f]` — Decompress and verify CRC32C + SHA-256.
- `bato -t FILE` — Verify stream/archive integrity without writing output.
- `bato -i FILE` — Inspect container format, geometry, checksums, and codec breakdown.

## Directory Archive Commands
- `bato archive DIRECTORY [-o ARCHIVE] [-f] [--indexed] [--password-file FILE] [--protect MEMBER ...] [--split-size BYTES [--parity | --parity-volumes N]]`
- `bato extract ARCHIVE [MEMBER ...] [--index INDEX] [-o DIRECTORY] [-f] [--password-file FILE | --public-only]`
- `bato add ARCHIVE PATH ... [-f]` — Atomically add or update archive members.
- `bato remove ARCHIVE MEMBER ...` — Atomically remove archive members.
- `bato list ARCHIVE [--json] [--password-file FILE | --public-only]` — Zero-scratch catalog listing (no payload extraction or `TMPDIR` needed).
- `bato diff ARCHIVE ARCHIVE_OR_DIRECTORY [--json]` — Compare added, removed, type-changed, and SHA-256 content-changed entries.

## Recovery, Split Parity & Checkpointing
- `bato recovery-index ARCHIVE -o INDEX` — Generate an authenticated `BAR2` external salvage index.
- `bato recover ARCHIVE --index INDEX -o DIRECTORY` — Salvage intact files from a damaged archive while rejecting tampered indices.
- `bato health ARCHIVE [--json]` — Inspect split volumes and Reed-Solomon parity health (`healthy`, `degraded`, `repairable`, `unrecoverable`).
- `bato repair-split ARCHIVE -o PATH` — Reconstruct missing or corrupt split parts using GF(256) Reed-Solomon parity volumes.
- `bato ... --checkpoint DIR [--pause-file FILE] [--pause-after-segments N] [--progress]` / `--resume DIR` / `bato job-status DIR` — Crash-safe, `flock`-locked resumable segment jobs.

## Geometry, Hardware & Diagnostics
- `--segment-size BYTES` (`64 KiB`..`1 GiB`, power of 2), `--chunk-size BYTES` (`4 KiB`..`1 MiB`, power of 2)
- `--threads N` (`0` = all cores), `--memory-budget auto|BYTES` (default `90%` usable RAM)
- `--compute auto|cpu|gpu`, `--gpu-info`, `--stats`, `--timing`, `--version`, `--help`
