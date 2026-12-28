# Secondary ISA ATA

[The controller](ata.omg) models one secondary master with a borrowed,
writable raw image. The [PC adapter](../../machines/pc/storage.omg) adds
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
