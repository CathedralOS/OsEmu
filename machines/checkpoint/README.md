# RAM-backed PC checkpoints

Use `checkpoint.omg` at a `pc.step` boundary with a single contiguous
RAM bank. The caller owns the buffers. No host handles or pointers are
serialized.

1. Call `measure(@ram)` while paused. Zero indicates an unsupported bank.
2. Allocate exactly that many bytes. Call
   `save(@board, @ram, step, @mutable output[..])`. Keep the result only
   when it returns `Status::Ok`.
3. Initialize a receiving PC with the same CPU profile and RAM geometry.
   Call `restore(@mutable board, @mutable ram, @input[..])`. On success
   use the returned step to resume external input scheduling. On failure
   both board and RAM are unchanged.

The caller must also retain any host-side state, including queued inputs
and output positions. Only the direct-entry and direct Linux RAM boards
are covered. Do not use this to resume a separate EFI service adapter,
disk controller or a reset-mode CPU.

## Version 1

All header fields are little-endian 64-bit values. The checksum is FNV-1a
over every byte after the first eight. It detects accidental corruption
and provides no authentication.

| Byte offset | Field |
| --- | --- |
| 0 | Checksum |
| 8 | Four bytes `OSCP`, 16-bit version 1, 16-bit header length 64 |
| 16 | Physical RAM base |
| 24 | RAM length in bytes, a positive multiple of 4096 up to 4 GiB |
| 32 | Caller-supplied step number |
| 40 | Active clock phase from 0 through 63 |
| 48 | Silicon x86 record length |
| 56 | [Port and PCI record](../../devices/CHECKPOINT.md) length |
| 64 | CPU record, device record and sparse RAM records in order |

Each RAM record contains an eight-byte bank-relative offset followed by
4096 bytes. Offsets must be aligned, strictly increasing and in bounds.
Only nonzero pages are stored. Restore clears all omitted pages.

The tests resume across a UART read with a pending clock edge, compare
the next transmission and full recaptured bytes, acknowledge a restored
interrupt and reject damaged records even after recomputing the outer
checksum.
