# Legacy VirtIO block device

`osemu_virtio_blk` provides a synchronous PIO transport for one
sector-addressed disk. It uses a split queue in guest RAM and has no
host I/O or clock dependencies. The initial target is the x86 Linux
[legacy PCI driver](https://github.com/torvalds/linux/blob/master/drivers/virtio/virtio_pci_legacy.c)
with the [legacy register layout](https://github.com/torvalds/linux/blob/master/include/uapi/linux/virtio_pci.h).

## Board integration

Import `{osemu_virtio_blk}/virtio_blk.omg`. Call
`attach(@mutable disk[..], read_only)` once and retain the returned
`Drive` across steps. Both modes borrow a mutable slice of caller-owned
storage. Pass a private image for each writable instance. Read-only mode
advertises the RO bit and rejects guest writes independently of feature
negotiation. The disk must contain one or more complete 512-byte sectors.
An invalid length presents an absent function.

For a sparse PCI disk allocate the exact byte count returned by
[`sparse.required`](../ata/sparse.omg). Pass the arena to `attach` and
set `drive.layout` from `sparse.create` or a validated
[OSAD import](../ata_stream/) before any guest accesses. Preserve that
layout alongside the arena. The guest sees the logical sector count,
reads zeroes in holes and cannot access the page index. The controller
checks all touched slots and reserves space for the full write before
changing any sector. A full arena returns IOERR and sets
`layout.exhausted` if another slot is needed. Reads and overwrites of
allocated pages still work. The cold PC stores the updated layout with
its disk. The direct OSVB checkpoint and ARM64 MMIO path use raw disks.

- Route PCI configuration addresses for 00:03.0 (`CONFIG_ADDRESS`
  80001800h) to `config_read` and `config_write`. Pass the byte offset
  within the function and the access width in bytes. The device ID is
  1AF4:1001, revision 0, with subsystem 1AF4:0002. BAR0 is a relocatable
  64-byte I/O range starting at C000h. Both PCI command enables reset off.
- Check `claims(@drive, port, width)` before dispatch. Use
  `read(@mutable drive, port, width)` for a `Read { handled, value }`
  result. Use `write(@mutable drive, @mutable ram[..], port, width, value)`
  for writes. The supplied contiguous RAM starts at physical address
  zero. DMA uses this slice directly, so the caller must supply only
  guest RAM and keep it disjoint from the disk.
- For packed RAM banks, call `write_mapped` with a
  [Banks](ring.omg) value. A zero `high` and `low_end` use the ordinary
  single bank at `origin`. Otherwise the first physical interval runs
  from `origin` up to `low_end`, followed in the backing by a second
  physical interval starting at `high`. Every descriptor and the entire
  queue must fit in a single bank. One request can use both banks
  through separate descriptors. The [cold PC check](../../machines/cold_checkpoint/#cold-virtio-block)
  resumes an Alpine queue above 4 GiB and verifies IRQ11 delivery.
- Drive legacy INTA on IRQ11 from `interrupt(@drive)` after accesses.
  PCI command bit 10 masks the pin. Reading the ISR acknowledges pending
  requests. The interrupt-line byte is a programmable PCI routing hint.
  The board owns the physical wiring.

## Guest protocol

Enable I/O and bus mastering with PCI command 0005h. Write status zero
to reset the transport. The legacy sequence sets ACKNOWLEDGE and DRIVER,
negotiates features, programs queue zero and then sets DRIVER_OK. The
device processes notifications only when the driver is ready and bus
mastering is enabled. Status reset leaves PCI setup and disk contents intact.

| BAR0 offset | Width | Register |
| --- | --- | --- |
| 00h, 04h | 4 | Offered and accepted 32-bit features |
| 08h | 4 | Queue page frame number, zero disables the queue |
| 0Ch, 0Eh | 2 | Queue size and selector. Only queue 0 exists |
| 10h | 2 | Notify queue by index |
| 12h, 13h | 1 | Status and read-to-clear ISR |
| 14h | 8 | Capacity in 512-byte sectors, read with byte, word or dword accesses |
| 1Ch, 20h | 4 | Maximum segment bytes (65536) and data segments (126) |
| 28h | 4 | Logical block size (512 bytes) |

The advertised [block features](https://github.com/torvalds/linux/blob/master/include/uapi/linux/virtio_blk.h)
are SIZE_MAX, SEG_MAX, BLK_SIZE, FLUSH and optionally RO. All transport
and queue fields use x86 little-endian order. The descriptor table starts
at PFN × 4096, the available ring at +0800h and the used ring at +1000h.
The [legacy split queue](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html)
holds 128 direct descriptors and occupies 5126 bytes including event
fields. The driver supplies a separate 16-byte readable header, zero
or more data descriptors and a final one-byte writable status.

IN and OUT transfer whole sectors across scatter/gather buffers. GET_ID
returns a fixed 20-byte serial. FLUSH acknowledges synchronous writes to
the supplied image. Persistence beyond the image belongs to the caller.
Each completion publishes its used length, including the status byte,
before advancing the 16-bit used index. Available flag NO_INTERRUPT
suppresses a normal completion interrupt.

Range and direction errors return IOERR. Unknown operations return
UNSUPP. A structural error such as an invalid guest address, queue
alias, cycle, duplicate in-flight descriptor or missing writable status
stops queue processing, sets NEEDS_RESET and raises the configuration
interrupt. The malformed request does not transfer data or publish a
completion. Earlier completions remain visible. Reset status to zero
before reinitializing the device.

## MMIO transport

The [ARM64 board](../../machines/virt/board.omg) routes the 512-byte
window at 0x0A000000 to [MMIO version 1](mmio.omg) and connects its
level interrupt to GIC SPI 16. Use 32-bit register accesses, 4 KiB
guest pages, 4 KiB ring alignment and a single 128-entry queue. Linux
sets the page size before resetting device status. The reset clears
queue state and negotiated features and retains the page size.

Both transports use the same request engine. The MMIO caller supplies
the RAM bank's physical origin. Queue PFNs and descriptor addresses are
guest physical addresses. The engine rejects addresses below the bank
and validates offsets against the full span before any DMA.

The ARM64 firmware board opts into larger read descriptors with
`write_profile`. The read-only disk and absence of a negotiated
`VIRTIO_BLK_F_SIZE_MAX` are both required. EDK2 reads the Alpine
EFI loader in a single 1,424-sector transfer. Ubuntu's EFI loader
reads GRUB in one 4,752-sector transfer. Each read descriptor may
contain up to 4 MiB and the total remains bounded at 126 × 64 KiB.
The default MMIO and PCI paths retain their 64 KiB descriptor limit.
Queue separation, direction, status and guest RAM checks still run
before any payload write.

## Scope and checks

This profile omits modern PCI capabilities, MSI-X, indirect or packed
descriptors, EVENT_IDX, multiple queues, discard, write-zeroes and IOMMU
translation. It does not emulate a delayed storage backend.

Run `omega build --compare-tests devices/virtio_blk/build.omg` from
OsEmu. The tests perform a PCI probe, boot-sector read, scatter/gather
write and read, GET_ID and FLUSH batch, interrupt suppression and
acknowledgement, 16-bit queue wrap and recovery from malformed requests.
They also exercise MMIO reset, interrupt acknowledgement and malformed
DMA to a nonzero RAM bank. For real guests see the [ARM64 disk
lab](../../docs/arm64.md#alpine-root-disk) and [x86 Ubuntu
Base](../../README.md#ubuntu-base).
