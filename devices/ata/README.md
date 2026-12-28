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
| `0x171–0x176` | Byte | Error, count, LBA28 address and drive selection |
| `0x177` | Byte | Command or status. Reading status acknowledges the disk interrupt |
| `0x376` | Byte | Software reset, interrupt masking or alternate status. Reading keeps the interrupt pending |

The board feeds the interrupt pin to IRQ15 after each handled transfer.
The controller implements IDENTIFY DEVICE, READ SECTORS, WRITE SECTORS
and FLUSH CACHE. The count byte encodes 1–256 sectors, with zero selecting
256. The complete LBA range must fit before the first transfer. A write
updates the image only after word 256. Reset or an interrupted command
discards the unfinished sector and preserves earlier complete sectors.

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

The [AHCI controller](../ahci/#discard-and-flush) can explicitly
release a whole page with ATA TRIM. PIIX and AHCI can reopen the
same OSAD image. The PIO path does not advertise DMA or TRIM.

The controller checks an entire command before asserting DRQ. A request
past the logical end returns IDNF. If the command would need more slots
than remain, the drive returns ABRT, latches `layout.exhausted` and
leaves all sectors unchanged. Previously allocated pages can still be
read and overwritten. A software reset preserves the mapping.

See the [sparse disk guide](../ata_stream/) for the portable OSAD stream
and cold boot examples.

Operations complete synchronously. FLUSH CACHE acknowledges completion
to the supplied in-memory image. Persistence across host failure requires
a separate storage provider. The current profile omits CHS, DMA, LBA48,
ATAPI, a second device, media latency and write caching. Unsupported
commands set the guest error register. Unsupported access widths and
ports propagate to the caller.

From the OsEmu checkout, run the controller and guest-instruction tests
with the following commands.

```
omega build --compare-tests devices/ata/build.omg
omega build --compare-tests --group StorageTests::run machines/pc/build.omg
```
