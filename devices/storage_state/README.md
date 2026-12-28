# Cold PC storage checkpoints

The `osemu_storage_state` package encodes a 2,048-byte little-endian
OSST v1 controller record. PIIX supports an empty primary or a raw
or sparse ATA master. Its secondary may be empty, a second ATA master
or an ATAPI CD/DVD drive with or without media. These combinations
include an empty bus and a CD-only boot.

Call `storage_state.save` with the IDE controller, SATA controller,
optical SATA controller, disc length in bytes and a mutable output
slice of exactly `storage_state.SIZE` bytes. Call `restore` with
mutable controllers and a read-only input slice. Both return a boolean
and leave the output or target unchanged on failure.

Prepare the same device topology before restoring, including PIIX
`fixed_ports`, SATA address width and the original disc. The enclosing
checkpoint binds the actual media contents, RAM and integrity of the
record. It also owns the board's pending interrupt synchronization
flag. OSST alone cannot distinguish images of equal length.

Bytes 0–63 identify the format, topology and expected medium sizes.
Bytes 64–239 embed a full [OSCD v1 record](../ide/optical_state.omg)
including PIIX registers and the ATAPI task file. Its decoder checks
partial packets, transfer position, byte limits and outstanding
metadata replies before publishing the state. Bytes 256–831 and
832–1407 hold the [primary and secondary ATA task files](task_file.omg).
Absent drive slots and unused bytes must be zero. Restore validates
the entire canonical encoding before committing the decoded fields.

## Saving and rebinding media

Freeze the machine between CPU steps. Save the controller record
and the following backing data together. Do all restore work on a
private candidate machine before publishing it.

- For a raw primary, copy the full `@disk.drive.media[..]` slice.
  When `disk.second in |ide|::Secondary::Disk`, the second drive
  is `disk.second.data` and its backing is `@disk.second.data.media[..]`.
  Reattach private writable copies with `ide.attach`, `ide.attach_pair`
  or `ide.attach_cd` before restoring OSST.
- For sparse storage, the media slice contains an index and page
  arena. Save the [OSAD stream](../ata_stream/) so unallocated slots
  and stale reclaimed pages stay out of the snapshot. For up to
  2,047 slots, allocate `stream.measure(@disk.drive)` bytes and use
  `stream.save`. Rebind with `stream.restore` into a fresh arena
  sized by `sparse.required(sectors, capacity)`. For larger budgets
  use [paged](../ata_stream/paged.omg), verify all records and
  padding, then install the completed cursor's layout. Keep the same
  capacity and allocation count. OSST separately restores the
  sticky exhaustion flag.
- For the PIIX optical drive bind `disk.cd.media` to the same read-only
  disc before restoring. Pass its length as `disc_bytes`.

The task file includes the command phase, interrupt latch, current
LBA, count and word cursor. Only a pending PIO write serializes data,
and only the words received so far. A partial sparse read rebuilds
its sector from the restored medium. The [tests](tests.omg) resume
both channels during transfers, finish a sector after 255 words,
and round-trip a sparse read with separate OSAD and OSST records.

```
omega build --compare-tests devices/storage_state/build.omg
```
