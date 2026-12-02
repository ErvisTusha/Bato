# Archives & CLI Surface

[← Wiki Index](index.md)

## Directory Archives & Managed Capabilities

Directory archives set `FLAG_DIRECTORY_ARCHIVE` (`1`) in the stream header ([src/core/types.rs](../../src/core/types.rs)) rather than relying on file suffixes.

| Module | Responsibility |
| :--- | :--- |
| [src/core/archive.rs](../../src/core/archive.rs) | Solid archive creation, extraction, catalogue serialization, duplicate verification |
| [src/core/archive/inventory.rs](../../src/core/archive/inventory.rs) | Input directory tree walking and metadata inventory |
| [src/core/archive/grouping.rs](../../src/core/archive/grouping.rs) | Original byte-window file ordering/grouping across archive members |
| [src/core/archive/fragments.rs](../../src/core/archive/fragments.rs) | Bounded cross-file fragment reuse in native directory archives |
| [src/core/archive/selection.rs](../../src/core/archive/selection.rs) | Selective member filtering (`extract ARCHIVE [MEMBER...]`) |
| [src/core/archive/managed.rs](../../src/core/archive/managed.rs) | Managed archive operations (`add`, `remove`, `list`, `diff`, `health`, split/parity orchestration) |
| [src/core/archive/managed/indexed.rs](../../src/core/archive/managed/indexed.rs) | Embedded archive index (`--indexed`) and indexed extraction (`--index`) |
| [src/core/archive/managed/protection.rs](../../src/core/archive/managed/protection.rs) | Authenticated encryption (`age` / ChaCha20-Poly1305) for full archives (`--password-file`) or selective subtrees (`--protect`) |
| [src/core/archive/managed/inspection.rs](../../src/core/archive/managed/inspection.rs) | Catalogue listing, archive/tree `diff`, and `health` inspection (`--json`) |
| [src/core/archive/managed/volumes.rs](../../src/core/archive/managed/volumes.rs) & [multi.rs](../../src/core/archive/managed/volumes/multi.rs) | Fixed-size volume splitting (`--split-size`), Reed-Solomon parity (`--parity` / `--parity-volumes`), and `repair-split` |
| [src/core/jobs.rs](../../src/core/jobs.rs) & [sealed.rs](../../src/core/jobs/sealed.rs) | Checkpoint/pause/resume (`--checkpoint`, `--pause-file`, `--resume`) |
| [src/core/recovery.rs](../../src/core/recovery.rs) | External salvage index (`recovery-index`) and damaged stream reconstruction (`recover`) |
| [src/core/safe_fs/](../../src/core/safe_fs/mod.rs) | Path traversal/symlink/device safety, portable Windows/POSIX path validation ([docs/format.md](../format.md)), staged atomic writes |

## CLI Command & Flag Reference (`src/main.rs`)

### Stream Commands
- `bato [-c] INPUT [-o OUTPUT]` — Compress single file or stdin stream (default output keeps complete source name + `.bato`).
- `bato -d INPUT [-o OUTPUT]` — Decompress stream.
- `bato -t INPUT` — Verify archive integrity without writing output.
- `bato -i INPUT` — Inspect stream header and layout details.

### Directory Archive & Recovery Commands
- `bato archive DIRECTORY [--indexed] [--password-file FILE] [--protect PATH...] [--split-size BYTES [--parity | --parity-volumes N]] [-o OUTPUT]`
- `bato extract ARCHIVE [MEMBER...] [--index INDEX] [-o DIRECTORY]`
- `bato add ARCHIVE PATH... [--protect PATH...]` / `bato remove ARCHIVE MEMBER...`
- `bato list ARCHIVE [--json] [--password-file FILE | --public-only]`
- `bato diff ARCHIVE ARCHIVE_OR_DIRECTORY [--json]` / `bato health ARCHIVE [--json]`
- `bato repair-split ARCHIVE -o PATH`
- `bato recovery-index ARCHIVE -o INDEX` / `bato recover ARCHIVE --index INDEX -o DIRECTORY`

### Common Execution & Diagnostic Flags
- `-o PATH` (output), `-f` (force overwrite)
- `--threads N` (`0` = all CPUs), `--memory-budget auto|BYTES`
- `--segment-size BYTES` (default 64 MiB), `--chunk-size BYTES` (default 256 KiB)
- `--compute auto|cpu|cuda|hip|level-zero|metal|wgpu` (default `auto`)
- `--stats` (GPU launch & processed filter byte counters), `--timing` (per-stage timing & bit attribution)
