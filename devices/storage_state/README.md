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
and backing data together. Do all restore work on a private candidate
machine before publishing it.

[payload.omg](payload.omg) encodes writable media as a contiguous
suffix with no extra prefix. Each channel contributes raw bytes, one
complete padded [OSAD stream](../ata_stream/), or zero bytes if absent.
The primary comes first. Neither the optical disc nor any host path is
stored here. A diskless machine uses an empty suffix.

1. Call `payload.measure(@disk)` and reject `payload.INVALID`. Allocate
   exactly that many bytes and call `payload.save(@disk, @mutable out)`.
   Check both save results and include the controller record and payload
   in the enclosing checksum. Raw images rely on that checksum.
2. On load, verify the enclosing checksum and call `payload.header(osst)`
   on the exact 2,048-byte controller record. Require `valid`. The
   returned `size` is the total suffix length. Its `first` and `second`
   descriptors report `bytes` for writable backing and `length` for
   encoded data. Check allocation limits before reserving either arena.
   An empty sparse image can encode a 68,853,694,464-byte arena in a
   2,048-byte header. Raw lengths are exact. Larger sparse buffers retain
   the saved slot limit.
3. Use `payload.validate(osst, src)` for standalone preflight. It
   checks the total length and both sparse streams, including geometry,
   record order, checksums and zero padding. Header inspection alone
   only validates allocation metadata and topology.
4. Attach fresh private slices using the topology below. Set
   `fixed_ports` and configure the SATA controllers to match the header.
   Call `payload.restore(@mutable disk, osst, src)`. This repeats the
   preflight before writing either channel and reconstructs the sparse
   indexes directly in the target arenas. Then call `storage_state.restore`
   to validate all task files, restore any in-flight read or partial write,
   and apply the sticky sparse exhaustion flag. Reject the candidate on
   failure of either operation.

For an enclosing format that streams the media separately, the same
binding rules apply.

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
LBA or CHS address, count and word cursor. Only a pending PIO write serializes data,
and only the words received so far. A partial sparse read rebuilds
its sector from the restored medium. The [tests](tests.omg) resume
both channels during transfers, finish a sector after 255 words,
and round-trip a sparse read with separate OSAD and OSST records.

ATA slot byte 11 marks an active extended transfer. Byte 12 holds the
high sector count and bytes 13–15 hold LBA bits 24–47. This preserves
the high register bank during setup and the high-order byte selector
in device control. Earlier OSST records decode with the extended flag
clear and zero high registers. Restore checks the complete remaining
range and rejects an extended flag on an idle or IDENTIFY task.
Slot byte 56 preserves PIIX standby. A parked PIO disk can be idle
or transferring IDENTIFY or SMART data. SATA stores standby in its port.

ATA slot byte 58 holds three [SMART](../ata/#smart-health-data) flags.
Bit 0 means present, bit 1 means enabled and bit 2 records autosave.
Zero preserves the original disk profile in older records. Phase 4
represents a partial SMART page read. Restore checks the signature,
feature, cursor and enable state before regenerating the exact page.
The raw image and OSAD format are unchanged.

ATA slot bytes 59 and 60 hold the current sectors per track and head
count, respectively. Both zero means reset state, including a legacy
save in the middle of IDENTIFY. Two FFh bytes preserve a failed
INITIALIZE DEVICE PARAMETERS command. Restore rejects invalid
geometry, an active CHS request without a usable translation and a
remaining span past the last full cylinder. The unused PIIX task file
of an AHCI disk must retain zeroes in these fields.

ATA slot byte 61 records SET MULTIPLE MODE. Zero disables multiple
commands, including for older records. One enables a single sector
per block. The same PIO phases and staging bytes apply. Other values
are invalid, and reset or inactive task files require zero.

## SATA recovery

The SATA records retain PCI and port registers, queued tags, error
log, counters, disk standby, packet medium state and MSI programming
and latch. Port byte 18 holds standby for an attached disk. An optical
port cannot use this bit.

Port zero holds the [SATA index and data interface](../ahci/#sata-index-and-data-ports).
Relative bytes 168–171 store PCI BAR4 including its I/O indicator.
Bytes 172–175 store the aligned index into the 4 KiB AHCI aperture.
Zero in both fields restores the original MMIO-only profile. That
profile rejects PCI I/O enable. The second port has no independent
BAR4 or index. Invalid fields reject the entire record.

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

## PIIX DMA recovery

OSST byte 23 identifies the optional [bus-master adapter](../ide/#bus-master-ide).
Call `ide.offer_dma` before restoring the payload if
`payload.header(osst).dma` is set. This topology excludes SATA. Its
PCI enable, BAR and timing occupy bytes 1920–1935. Bytes 1924–1927
retain the 32-bit, 16-byte-aligned BAR4 address, including the high
bits during a sizing probe. A zero high word preserves earlier
in-range port assignments. Bytes 1936–1967
and 1968–1999 contain the two channel registers, descriptor pointers
and counters. ATA slot byte 57 distinguishes a pending DMA request
from a PIO transfer. The standalone OSCD record excludes bus mastering.

Inside OSST, embedded OSCD bytes 89 and 90 preserve the optical
drive's DMA capability and selected transfer mode. A zero pair keeps
an earlier PIO-only optical drive attached to a DMA-capable PIIX.
The secondary engine records optical reads in whole words, including
the pad byte on odd replies, and accepts no optical writes.
The [optical validator](../ide/optical_state.omg) replays an active
packet against the bound disc size and saved medium state before
accepting a waiting reply. START resumes that reply exactly once.

The controller waits for START or the ATA command. Once both have
arrived the transfer is synchronous. Restore rejects a state with
both sides waiting on one channel or any partially transferred DMA
sector. A descriptor table stays in guest RAM and is checked on
the next transfer. Restore itself never processes descriptors.
The [test](tests.omg) captures both channels waiting in opposite
orders, rejects malformed pointers and resumes both transfers.

```
omega build --compare-tests devices/storage_state/build.omg
```
