# Secondary ISA ATA

[The controller](ata.omg) models one master with a borrowed writable
raw image or a sparse arena. The [PC adapter](../../machines/pc/storage.omg) adds
the disk to a single CPU step. The caller supplies the same drive on
each step and owns the disk contents independently of guest RAM.

Use `ata.attach` with a whole number of 512-byte sectors, at least four
and fewer than 2²⁸. An absent or invalid image returns status zero. This
profile follows Cathedral's [data disk identity](https://github.com/CathedralOS/Cathedral/blob/fcfec05182eb4f98b3d646d950f62b2b2030bed8/source/platform/drivers/ata-pio/identify.omg)
and [PIO transfer contract](https://github.com/CathedralOS/Cathedral/blob/fcfec05182eb4f98b3d646d950f62b2b2030bed8/source/kernel/arch/board/pc/disk.omg).

| Port | Width | Behavior |
| --- | --- | --- |
| `0x170` | Word | 256 little-endian transfers per sector |
| `0x171–0x176` | Byte | Error, count, address registers and drive selection |
| `0x177` | Byte | Command or status. Reading status acknowledges the disk interrupt |
| `0x376` | Byte | Software reset, interrupt masking or alternate status. Reading keeps the interrupt pending |

The board feeds the interrupt pin to IRQ15 after each handled transfer.
The controller implements IDENTIFY DEVICE, READ SECTORS, WRITE SECTORS
and FLUSH CACHE. The count byte encodes 1–256 sectors, with zero selecting
256. The complete sector range must fit before the first transfer. A write
updates the image only after word 256. Reset or an interrupted command
discards the unfinished sector and preserves earlier complete sectors.

SET MULTIPLE MODE (C6h) accepts one sector per block or zero to
disable. Larger blocks abort. IDENTIFY word 47 advertises the limit
and word 59 reports the current selection. When enabled, READ and
WRITE MULTIPLE (C4h and C5h) and their extended forms (29h and 39h)
use the same one-sector DRQ and interrupt boundaries as ordinary PIO.
Reset clears the selection. The [FreeBSD installer](../../docs/freebsd-disk.md)
negotiates this setting during discovery even when it later uses DMA.

READ VERIFY SECTORS (40h and 41h) and READ VERIFY SECTORS EXT (42h)
validate the same sector ranges without transferring a data word.
An accepted command wakes a parked drive, advances the address,
clears the count and signals completion with DRQ clear. A bad range
or an invalid sparse slot returns IDNF. Unallocated pages read as
zeros, so verifying them requires no free slots. This also covers
an unaligned 65,536-sector verification that touches 513 pages.
See the [Linux SCSI VERIFY translation](https://github.com/torvalds/linux/blob/master/drivers/ata/libata-scsi.c#L1369-L1448)
and [QEMU command table](https://github.com/qemu/qemu/blob/master/hw/ide/core.c#L2015-L2017).

STANDBY IMMEDIATE (E0h) parks a disk. IDLE IMMEDIATE (E1h, features
zero) or an accepted media transfer wakes it. CHECK POWER MODE (E5h)
reports 00h in the sector count while parked and FFh otherwise.
IDENTIFY, flush, software reset and a rejected range or capacity
check preserve the power state. There is no synthetic spin-up delay.

## Cylinder, head and sector addressing

Clear drive/head bit 6 to use [CHS](geometry.omg) on the ISA master
or either PIIX disk. READ SECTORS (20h or 21h), WRITE SECTORS (30h
or 31h), READ VERIFY and the optional PIIX DMA commands accept this
form. Extended commands require LBA. The controller checks the cylinder,
zero-based head, one-based sector and full transfer span before starting.
Crossing a track advances the head, then the cylinder after the last head.

IDENTIFY words 1, 3 and 6 report the nominal geometry. A disk of at
least 1,008 sectors uses 16 heads and 63 sectors per track. Smaller
images use as many full 63-sector tracks as fit, or one shorter track.
The CHS region covers whole cylinders within the first 16,514,064
sectors, up to 65,535 cylinders. LBA retains access to any tail.
No partition table or host disk geometry enters this calculation.

INITIALIZE DEVICE PARAMETERS (91h) selects 1–16 heads via the low
drive/head nibble plus one and 1–255 sectors per track via the count
register. Word 53 bit 0 validates the current geometry in words 54–56
and its capacity in words 57–58. A zero count or a geometry without
a full cylinder fails with ABRT and clears this validity bit. Media
access then returns IDNF, including LBA requests, until a supported
translation or reset restores access. These rules follow
[ATA/ATAPI-4 §8.16](https://1-2-8.net/mwva/karas/ATAPI.PDF#page=125).

The [boot-sector probe](../../tools/chs-probe/) checks a read through
a cylinder boundary and changes translation before the next read.

## SMART health data

Fresh disks support SMART on both PIO channels and [AHCI](../ahci/).
Bit 0 of IDENTIFY word 82 reports support. The same bit in word 85
shows whether SMART is enabled. Issue command B0h with cylinder
bytes 4Fh and C2h and select the operation in the features register.

| Feature | Operation |
| --- | --- |
| D0h | Read one 512-byte SMART data page |
| D1h | Read one 512-byte attribute threshold page |
| D2h | Enable autosave with sector count F1h or disable with 00h |
| D8h, D9h | Enable or disable SMART |
| DAh | Return 4Fh and C2h for a healthy disk |

The [shared implementation](smart.omg) follows
[T13/1321D sections 6.14 and 8.41](https://www.seagate.com/support/disc/manuals/ata/d1153r17.pdf#page=206)
and uses [QEMU's SMART handler](https://github.com/qemu/qemu/blob/v11.0.0/hw/ide/core.c#L1790-L1888)
as a reference for the attribute pages. Each page has a zero byte sum
modulo 256. The virtual disk has zero reallocated, pending and
uncorrectable sectors and zero interface CRC errors. These fixed values
describe only the emulated disk. No host sensors are read. Error logs,
self-tests and offline data collection are unavailable. Unsupported
subcommands, invalid signatures and requests other than ENABLE while
disabled return ABRT.

SMART starts enabled with autosave off. Both settings survive controller
resets and [OSST checkpoints](../storage_state/). A fresh attachment of
a raw or OSAD image starts a new drive with default settings. SMART
operations preserve standby and never write the backing.

## Extended addressing

READ SECTORS EXT (24h), WRITE SECTORS EXT (34h) and FLUSH CACHE EXT
(EAh) are available on either backing. Smaller disks keep the Cathedral
serial and LBA28 capacity. Disks with more than 268,435,455 sectors advertise
the ATA-6 48-bit addressing feature set, saturate words 60–61 at
`0x0fffffff` and return the full size in words 100–103.

Write the high count and LBA bytes to `0x172–0x175`, then write the low
bytes to those same ports. Extended commands ignore the drive/head
register's low nibble. The 16-bit count selects 1–65,536 sectors, with
zero selecting the maximum. Set device control bit 7 (HOB) to read the
high bank. A task file register write clears HOB. Software reset clears
both banks and cancels the transfer. The [checkpoint](../storage_state/)
retains both banks even during setup. A legacy command cannot cross the
28-bit boundary. The full 48-bit starting address is checked before DRQ,
including high bytes beyond the supported disk geometry.

## Sparse backing

Pass a dedicated mutable arena to `ata.attach`, then initialize it with
`ata.blank(@mutable drive, sectors)` before running the guest. For the
[PIIX4 adapter](../ide/) call `ide.blank_primary` on the controller.
This leaves the secondary ATA disk or ATAPI device in place. Raw callers
keep using the same interface without initialization.

`sparse.required(sectors, slots)` gives the exact byte count for a
chosen physical page budget, or zero for invalid geometry. Each 64 KiB
logical page uses a four-byte entry in a direct index. A zero entry
reads as zeros, even with a reused arena. The first completed sector
write in a page claims and clears one physical slot. A zero-valued
write also counts. There is no implicit reclamation.

The sparse geometry accepts up to 4,294,967,295 sectors (2 TiB minus
512 bytes). Physical backing is capped separately at 2,097,152 slots.
The reset runner and OSAD codec use lower slot limits.

The [AHCI controller](../ahci/#discard-and-flush) can explicitly
release a whole page with ATA TRIM. PIIX and AHCI can reopen the
same OSAD image. The default PIO path does not advertise DMA or TRIM.
The [PIIX bus-master profile](../ide/#bus-master-ide) enables READ
and WRITE DMA, their extended commands, and negotiated transfer modes
through UDMA/33. Pending DMA tasks reject PIO data transfers. The
bus master validates the descriptor table, completes the transfer
and then signals ATA status and INTRQ.

The controller checks an entire command before asserting DRQ. A request
past the logical end returns IDNF. If the command would need more slots
than remain, the drive returns ABRT, latches `layout.exhausted` and
leaves all sectors unchanged. Previously allocated pages can still be
read and overwritten. A software reset preserves the mapping.

See the [sparse disk guide](../ata_stream/) for the portable OSAD stream
and cold boot examples.

Operations complete synchronously. FLUSH CACHE acknowledges completion
to the supplied in-memory image. Persistence across host failure requires
a separate storage provider. The ISA profile omits DMA,
ATAPI, a second device, media latency and write caching. Unsupported
commands set the guest error register. Unsupported access widths and
ports propagate to the caller.

From the OsEmu checkout, run the controller and guest-instruction tests
with the following commands.

```
omega build --compare-tests devices/ata/build.omg
omega build --compare-tests --group StorageTests::run machines/pc/build.omg
```
