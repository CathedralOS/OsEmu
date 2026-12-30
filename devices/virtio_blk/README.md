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
  128-byte I/O range starting at C000h for new writable PCI disks.
  Read-only disks and older checkpoints retain a 64-byte range.
  Both PCI command enables reset off.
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
| 38h, 3Ch, 40h | 4 | DISCARD limits in sectors (32768), ranges (1) and sector alignment (1) |
| 44h, 48h | 4 | WRITE_ZEROES limits in sectors (32768) and ranges (1) |
| 4Ch | 1 | WRITE_ZEROES may unmap on a sparse disk (1), raw disk (0) |

The advertised [block features](https://github.com/torvalds/linux/blob/master/include/uapi/linux/virtio_blk.h)
are SIZE_MAX, SEG_MAX, BLK_SIZE, FLUSH and optionally RO. Writable PCI
adapters with a 128-byte BAR also offer DISCARD and WRITE_ZEROES.
All transport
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
before advancing the 16-bit used index. Without EVENT_IDX the available flag
NO_INTERRUPT suppresses a normal completion interrupt.

Range and direction errors return IOERR. Unknown operations return
UNSUPP. A structural error such as an invalid guest address, queue
alias, cycle, duplicate in-flight descriptor or missing writable status
stops queue processing, sets NEEDS_RESET and raises the configuration
interrupt. The malformed request does not transfer data or publish a
completion. Earlier completions remain visible. Reset status to zero
before reinitializing the device.

### PCI event indices and disk replay

PCI also offers EVENT_IDX (bit 29). The [shared ring helper](ring.omg)
checks the guest's 16-bit `used_event` after each completion in a batch.
The requested entry completes when the old used index matches that
threshold. A request stays pending until acknowledged. The controller
writes the next available index to `avail_event` for the next kick.
Without negotiation, only NO_INTERRUPT affects normal interrupts.
The event words stay in guest RAM and the selected bit stays in the
existing controller record. MMIO retains its previous feature set.

Use the [Alpine ISO kernel and initramfs](../../docs/net.md#compare-virtio-ring-events-on-alpine)
in a fresh directory `D`. Use a disposable 2 MiB image. The commands
below **overwrite the first MiB of the guest disk**. Keep the test disk
private to the runner and use snapshot mode on QEMU.

```sh
omega build --build-dir "$D/linux" apps/linux/build.omg
L=$D/linux/osemu_linux
dd if="$D/vmlinuz-virt" of="$D/test.raw" bs=1M count=2
setup='b=/bin/busybox; $b mkdir -p /usr/bin /usr/sbin; $b --install -s; mount -t proc proc /proc; mount -t sysfs sysfs /sys; mount -t devtmpfs devtmpfs /dev; modprobe virtio_blk; cat /sys/block/vda/device/features; dd if=/dev/vda bs=4096 count=256 | sha256sum; dd if=/dev/zero of=/dev/vda bs=4096 count=256; sync; echo 3 >/proc/sys/vm/drop_caches; cat /sys/block/vda/stat'
readback='cat /sys/block/vda/device/features; dd if=/dev/vda bs=4096 count=256 | sha256sum; dd if=/dev/vda bs=4096 skip=256 count=256 | sha256sum; cat /sys/block/vda/stat; cat /proc/interrupts'
"$L" "--save-virtio-shell=$setup" "$D/initramfs-virt" "$D/test.raw" \
  <"$D/vmlinuz-virt" >"$D/disk.osvb" 2>"$D/save.log"
for n in 1 2; do
  "$L" "--load-virtio-shell=$readback" <"$D/disk.osvb" \
    >"$D/$n.out" 2>"$D/$n.log"
done
cmp "$D/1.out" "$D/2.out"
cmp "$D/1.log" "$D/2.log"
printf '%s\n' "$setup" "$readback"
"$QEMU" -machine pc,accel=tcg,smm=off -cpu max -m 512M -nodefaults \
  -monitor none -display none -serial stdio -no-reboot \
  -kernel "$D/vmlinuz-virt" -initrd "$D/initramfs-virt" \
  -append 'console=ttyS0 earlyprintk=serial,ttyS0,115200 nokaslr noapic nosmp rdinit=/bin/sh' \
  -drive if=none,id=d,format=raw,snapshot=on,file="$D/test.raw" \
  -device virtio-blk-pci,drive=d,disable-modern=on,event_idx=on,vectors=0,queue-size=128,indirect_desc=off
```

At QEMU's prompt paste each printed line, waiting for the prompt in
between. Finish with `poweroff -f`. Both Linux runs negotiated bit
29 (character 30 in sysfs). The OsEmu direct entry logged the absence
of an ACPI RSDP and continued on the legacy PIC. IRQ counts were 40
on OsEmu and 39 on TCG. QEMU offers other block features too. Compare
the following guest SHA-256 results after sync and dropping caches.

| Region | OsEmu and QEMU TCG 10.0.13 |
| --- | --- |
| First MiB before | `01b9268ff00069af0a41cfb549cc34e77a0d03b778a7029e6583144d31158eeb` |
| First MiB after | `30e14955ebf1352266dc2ff8067e68104607e750abb9d3b36582b8af909fcb58` |
| Second MiB after | `706157bbd0a62d7d5322bc8fb20e566d05c1c306c2880fb39c48e4900ae391c0` |

With Silicon 9ceb192 and Omega 67a11e155d7, the two restores matched
byte for byte. Repeat the save with OsEmu 39c4f23. The old and new
runners produced identical output and logs on restoring that checkpoint.
The restored driver retained its earlier feature word without bit 29.

### Discard and write zeroes

After negotiation, each operation accepts a single 16-byte range of
1 to 32,768 sectors. It may span multiple readable descriptors.
DISCARD clears sectors and releases whole sparse pages through the
[ATA discard engine](../ata/trim.omg). WRITE_ZEROES with UNMAP does
the same. With UNMAP clear it writes actual zeroes, including to
unallocated pages, after verifying the full range fits in the arena.
Partial-page discards preserve neighboring sectors. Neither operation
is a secure erase. An unnegotiated command or unknown flag returns
UNSUPP. Bad direction, length or sector bounds return IOERR.

Use the [APIC Alpine ISO](../fw_cfg/#check-the-pci-interrupt-route-under-linux)
and a private copy of the [256 GiB PIIX fixture](../ata_stream/#cross-the-28-bit-boundary).
Start with the same firmware and paths as the
[cold reboot lab](../../machines/cold_checkpoint/#reuse-a-sparse-disk-from-piix).

```
build/reset/osemu_reset --ram=512 --virtio-blk \
  '--save-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_blk; $b cat /sys/block/vda/queue/discard_max_bytes /sys/block/vda/queue/write_zeroes_max_bytes; $b dd if=/dev/vda bs=512 skip=536870911 count=1 | $b hexdump -C; $b cat /sys/block/vda/stat' \
  --sparse=256,4 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd build/piix.osad \
  </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/ranges.osfc 2>build/ranges.log
build/reset/osemu_reset --ram=512 --load \
  '--shell=$b blkdiscard -o 274877841408 -l 65536 /dev/vda && echo DISCARD-$((9*9)); $b sync; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/vda bs=512 skip=536870911 count=1 | $b hexdump -C; $b cat /sys/block/vda/stat; $b poweroff -fn' \
  --cdrom build/apic.iso <build/ranges.osfc
```

Alpine reported both limits as 16,777,216 bytes and read `LBA-48`
from the last sector. Restoring the 156,112,744-byte checkpoint let
Linux discard the final 128 sectors. It printed `DISCARD-81`, counted
one discard of 128 sectors, read zeroes after dropping caches and
powered off through ACPI. The queue advanced from 2 to 4.

A separate direct Linux test placed a small Omega executable on a
disposable 33-sector raw image. Alpine copied the program into its
initramfs and ran it against a guest-opened file descriptor for the
private disk. The [Linux BLKZEROOUT ioctl](https://github.com/torvalds/linux/blob/master/include/uapi/linux/fs.h)
for one sector returned success. The guest dropped caches and read
512 zero bytes in place of the ELF header. The device tests separately
issue WRITE_ZEROES requests with and without UNMAP.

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

Use `mmio::attach_view(empty, view)` to expose immutable media. Pass
a zero-length mutable slice and a nonempty view of whole sectors.
The device advertises read-only storage and copies successful reads
directly into guest RAM. It rejects writes even after a transport
reset. The caller keeps the view alive throughout device use.

The ARM64 firmware board opts into larger read descriptors with
`write_profile`. The read-only disk and absence of a negotiated
`VIRTIO_BLK_F_SIZE_MAX` are both required. EDK2 reads the Alpine
EFI loader in a single 1,424-sector transfer. Ubuntu's EFI loader
reads GRUB in one 4,752-sector transfer. Each read descriptor may
contain up to 4 MiB and the total remains bounded at 126 × 64 KiB.
The default MMIO and direct-entry PCI paths retain their 64 KiB descriptor limit.
Queue separation, direction, status and guest RAM checks still run
before any payload write.

## Read a large loader from PCI

The cold PC also opts into firmware-sized reads, using the PCI
`write_profile` entry point. When `VIRTIO_BLK_F_SIZE_MAX` is absent
from the negotiated features, OVMF can read a whole EFI executable
in a single descriptor. The maximum is the existing request bound
of 126 × 64 KiB (8,257,536 bytes). The device still enforces 64 KiB
on every guest-to-disk descriptor and on reads after negotiating
`SIZE_MAX`. A reset clears the negotiated features.

Use the [boot-order lab](../fw_cfg/#choose-the-disk-or-cd-for-a-cold-boot)
firmware, CD and Cathedral disk.

```
build/reset/osemu_reset --ram=256 --virtio-blk --boot=disk --steps=1800000000 \
  --cdrom build/apic.iso "$VARS" build/cathedral.raw < "$CODE" \
  > build/virtio-efi.serial 2> build/virtio-efi.log
```

With the 5,221,888-byte Cathedral loader, the old descriptor limit
stopped queue progress at sequence 29 and set status 47h. In the
bounded PCI firmware profile, OVMF started `UEFI Misc Device` at
`PciRoot(0x0)/Pci(0x3,0x0)`. Cathedral reached `Ring-3 fault ok`
and exited through debug port F4h.

## Sparse MMIO target

Use `mmio::attach_target(arena, layout)` for a second writable block
device. Initialize the arena with `sparse::create` or restore a checked
OSAD stream. The reported capacity is the logical sector count. The
arena must be exactly `sparse::required(layout.sectors, layout.capacity)`
bytes. An invalid layout produces an empty socket.

The second disk has its own queue and returns `OSEMU-VIRTIO-BLK-002`
to GET_ID. Status reset preserves allocated pages. A write that cannot
fit returns an I/O error before changing the addressed sectors. The
firmware profile applies its larger read limit to this device as well.
Use `mmio::attach` for the original flat image and serial number.

## Scope and checks

This profile omits modern PCI capabilities, MSI-X, indirect or packed
descriptors, multiple queues and IOMMU translation.
The MMIO profile omits EVENT_IDX, DISCARD and WRITE_ZEROES. Both transports
perform all disk work synchronously.

Run `omega build --compare-tests devices/virtio_blk/build.omg` from
OsEmu. The tests perform a PCI probe, boot-sector read, scatter/gather
write and read, GET_ID and FLUSH batch, interrupt suppression and
acknowledgement, 16-bit queue wrap and recovery from malformed requests.
They also exercise MMIO reset, interrupt acknowledgement and malformed
DMA to a nonzero RAM bank. For real guests see the [ARM64 disk
lab](../../docs/arm64.md#alpine-root-disk) and [x86 Ubuntu
Base](../../README.md#ubuntu-base).
