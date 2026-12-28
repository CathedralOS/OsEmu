# Cold PC storage checkpoints

The `osemu_storage_state` package encodes a 2,048-byte little-endian
OSST v1 controller record. PIIX supports an empty primary or a raw
or sparse ATA master. Its secondary may be empty, a second ATA master
or an ATAPI CD/DVD drive with or without media. These combinations
include an empty bus and a CD-only boot.

The same record supports AHCI with a primary disk, a SATA optical
drive or both. A SATA disk may accompany a PIIX secondary disk or
CD/DVD drive. A SATA optical drive occupies the only optical path
and excludes a PIIX secondary. Both address widths, INTx and the
optional MSI capability are supported. These are controller codec
capabilities. An enclosing machine checkpoint may support fewer
profiles.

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
Bytes 1408–1663 and 1664–1919 contain the [SATA port records](ports.omg).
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
- A SATA primary uses the same `disk.drive` backing. Construct
  `sata` with `ahci.reset` or `ahci.reset64`, passing whether a disk
  is present. Call `ahci.offer_msi` if the profile exposes MSI. Set
  `optical` with `pair.optical` and bind the optical image separately
  through `system.disc`. For a SATA optical drive, pass the length
  of that image as `disc_bytes`.

The task file includes the command phase, interrupt latch, current
LBA, count and word cursor. Only a pending PIO write serializes data,
and only the words received so far. A partial sparse read rebuilds
its sector from the restored medium. The [tests](tests.omg) resume
both channels during transfers, finish a sector after 255 words,
and round-trip a sparse read with separate OSAD and OSST records.

## SATA recovery

The SATA records retain PCI and port registers, queued tags, error
log, counters, packet medium state and MSI programming and latch.
The command engine runs synchronously. A submitted command can wait
for the FIS receiver or command engine to start. Its descriptors and
received FIS area live in guest RAM. Restore the matching RAM before
advancing the device. The codec never issues DMA. Pending commands
use the normal bounds checks when execution resumes.

The decoder checks alignment, register masks, command engine status,
interrupt consistency between the two ports and the expected device
types. A rejected second port leaves both ports and the PIIX task
files unchanged. Tests resume a queued read, retain the failed tag
on an out-of-range request, avoid repeating a delivered MSI and
preserve the sense data from a failed optical eject.

```
omega build --compare-tests devices/storage_state/build.omg
```
