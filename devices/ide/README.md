# PIIX4 compatibility-mode IDE

The [IDE controller](ide.omg) presents PCI device `8086:7111` at
`00:01.1`. It uses the [ATA controller](../ata/README.md) to attach a
writable disk as the primary master. Supply `ide.attach` with a
borrowed raw image of 4 through 2²⁸ − 1 complete 512-byte sectors.
For [extended addressing](../ata/#extended-addressing), call
`ide.blank_primary` with a dedicated sparse arena and a sector count
up to 2³² − 1. Both channels support extended PIO commands. Empty,
short and misaligned images present an empty primary channel.

Use `ide.attach_cd(disk, cd)` to install the optional
[read-only ATAPI drive](../atapi/README.md) as secondary master.
Pass an empty mutable disk slice for an optical-only PC. The CD image
is a shared read-only slice of complete 2048-byte sectors. An empty or
misaligned CD image leaves the drive installed without a medium.
`ide.attach(disk)` keeps the secondary channel empty.

## Board integration

Route configuration-data lanes for `ide.CONFIG_ADDRESS` (`0x80000900`)
to `ide.config_read` and `ide.config_write`. Pass the function-relative
byte offset and the width in bytes. The function accepts aligned byte,
word and dword accesses. The PCI command and both IDE timing registers
reset to zero. Enable command bit 0 and bit 15 of each desired channel's
timing register. [SeaBIOS](https://github.com/coreboot/seabios/blob/master/src/fw/pciinit.c)
programs these registers during PCI setup.

The reset application opts into `fixed_ports` for the
[QEMU PIIX wiring](https://github.com/qemu/qemu/blob/master/hw/ide/piix.c).
In that profile the legacy port ranges and interrupt lines remain connected
independently of the PCI command and timing bits. OVMF probes the primary
drive selector in this configuration. The direct Linux board initializes
the PCI enables instead.

| Channel | IDETIM offset | Data port | Task file | Control / alternate status |
| --- | --- | --- | --- | --- |
| Primary | `40h` | `1F0h` | `1F1h–1F7h` | `3F6h` |
| Secondary | `42h` | `170h` | `171h–177h` | `376h` |

Pass I/O cycles to `ide.read` and `ide.write`. Disabled channels, unknown
ports and unsupported widths leave the cycle unhandled. The task and
control registers accept bytes. The data port accepts words and dwords.
Each dword performs two consecutive word transfers, low word first.
Short ATAPI transfers pad the end of a phase with zeroes. Empty positions
return zero on probes and ignore writes.

After each handled access, including a configuration change, drive IRQ14
from `ide.interrupt` and IRQ15 from `ide.secondary_interrupt`. Each status register
acknowledges only its own interrupt. Reading alternate status preserves
it. Disabling either channel gates its interrupt and preserves the
pending transfer. For SeaBIOS builds that read
[disk translation from CMOS](https://github.com/coreboot/seabios/blob/master/src/block.c),
set bits 1–0 of [CMOS byte 39h](https://github.com/coreboot/seabios/blob/master/src/hw/rtc.h)
to [1 for LBA translation](https://github.com/coreboot/seabios/blob/master/src/block.h).

## Bus-master IDE

Call `ide.offer_dma` once before boot for a PIIX4 with bus mastering.
Both attached ATA masters and the optional [ATAPI drive](../atapi/#packet-protocol)
then support MWDMA0–2 and UDMA0–2. Use `ide.read` and
`ide.write_with_ram` for *all* accesses in this profile. Supply the
contiguous DMA-visible guest RAM at physical address zero. This
controller has a 32-bit address space. Do not include a packed high
memory bank in that slice.

PCI command bit 0 enables BAR4 I/O decode. Bit 2 permits DMA.
The default 16-byte aperture starts at `0xc080` and can be relocated.
An all-ones sizing write to BAR4 reads back `0xfffffff1`.
[SeaBIOS 1.17](https://github.com/coreboot/seabios/blob/rel-1.17.0/src/fw/pciinit.c#L627-L661)
computes the size in 32 bits. Truncating the mask to 16 bits made
SeaBIOS stop during PCI allocation. High address bits survive partial
writes and checkpoints. An address above 65535 decodes no x86 ports.
The primary channel occupies the first eight ports and the secondary
occupies the last eight. The channel registers are as follows.

| Offset | Meaning |
| --- | --- |
| 0 | Bit 0 starts the engine. Bit 3 selects disk to RAM |
| 2 | Bit 0 is active. Write one to clear error and interrupt bits 1 and 2. Bits 5–6 hold software DMA flags |
| 4 | Dword-aligned physical region descriptor table pointer |

The [engine](bus_master.omg) accepts either order of START and the
ATA command. It processes READ DMA (C8h or C9h), WRITE DMA (CAh or CBh), READ DMA
EXT (25h) and WRITE DMA EXT (35h). The [descriptor walk](prd.omg)
checks the complete transfer before copying. Each descriptor holds a
32-bit address and a second dword with a byte count in bits 15:1
and an end marker at bit 31. As in QEMU's
[PIIX DMA walk](https://github.com/qemu/qemu/blob/v10.0.3/hw/ide/pci.c),
mask the count with `0xfffe` before expanding zero to 64 KiB.
This also accepts the full dword length `0x10000` written by
[FreeBSD](https://github.com/freebsd/freebsd-src/blob/releng/15.2/sys/dev/ata/ata-dma.c).
The table must fit
within one 64 KiB window. Each data region must be word-aligned and
fit in 32-bit low RAM. Direct entry also enforces a 64 KiB window
per data region. The cold board's `fixed_ports` compatibility mode
accepts contiguous spans across that boundary. OVMF issued a single
32 KiB read at guest address `0x1bf08600` during disk probing.

ATA regions must total the exact request. Optical commands may return
a short response such as a 36-byte INQUIRY in a 96-byte buffer.
The controller validates the entire buffer, writes just the returned
words, and pads an odd final byte with zero. In either mode the buffer
is limited to 32 MiB and may never touch the descriptor table.
Invalid descriptors, wrong direction or a disabled bus master leave
RAM and disk data unchanged. The bus-master interrupt latch and ATA
interrupt acknowledgement are independent.

### Direct Linux check

Use the [Alpine virt kernel and full initramfs](../ahci/#check-guest-dma)
for `$KERNEL` and `$INITRD`. The runner attaches a private writable
copy of the 64 KiB smoke ROM as a disposable disk. It discards changes
on exit. Use `--piix-dma=KERNEL_ARGUMENTS` for an explicit command
line or `--piix-dma-shell=COMMAND` to enter the initramfs shell.

```
omega build --build-dir build/linux-dma apps/linux/build.omg
omega run --target windows_x86_64 tools/smoke-rom/build.omg > build/smoke.rom
build/linux-dma/osemu_linux \
  '--piix-dma-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b cat /proc/partitions; if [ -b /dev/sda ]; then echo MASTER-$((6*7)) | $b dd of=/dev/sda bs=512 seek=23; $b sync; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/sda bs=512 skip=23 count=1 | $b hexdump -C; fi; echo DONE' \
  "$INITRD" build/smoke.rom < "$KERNEL" > build/dma.serial 2> build/dma.log
```

Alpine reported `ata_piix`, UDMA/33, bus-master ports `0xc080` and
`0xc088`, and IRQs 14 and 15. After a write to sector 23, sync and
page cache drop, the guest read back `MASTER-42` and LF. The controller
transferred 12,288 bytes to memory and 4,096 bytes to disk with zero
errors. The UDMA control and timing register was `0x00020001`.

### Cold Linux check

Place `--piix-dma` after the optional RAM and CPU options on a fresh
boot. Keep the normal PIIX media arguments. On `--load`, the saved
[OSST controller state](../storage_state/#piix-dma-recovery) selects
the adapter. Use the firmware, APIC Alpine ISO and 256 GiB sparse disk
with the final-sector marker from the
[extended addressing check](../ata_stream/#cross-the-28-bit-boundary).

```
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=512 --piix-dma --save-at=2400000011 \
  --sparse=256,4 --cdrom build/apic.iso "$VARS" build/piix.osad \
  < "$CODE" > build/dma.osfc 2> build/dma-save.log
build/reset/osemu_reset --ram=512 --load \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b modprobe sr_mod; $b cat /proc/partitions; $b dd if=/dev/sr0 bs=2048 skip=16 count=1 | $b hexdump -C | $b head -3; if [ -b /dev/sda ]; then $b dd if=/dev/sda bs=512 skip=536870911 count=1 | $b hexdump -C; echo MASTER-$((6*7)) | $b dd of=/dev/sda bs=512 seek=536870911; $b sync; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/sda bs=512 skip=536870911 count=1 | $b hexdump -C; fi; $b poweroff -fn' \
  --cdrom build/apic.iso < build/dma.osfc > build/dma.serial 2> build/dma-resume.log
```

OVMF assigned ports `0xc000` and `0xc008`. Alpine reported UDMA/33
on both drives before the checkpoint. The resumed guest read `CD001`
at optical block 16 and `LBA-48` in disk sector 536,870,911. After
sync and cache eviction it read back `MASTER-42` and entered ACPI S5.
In this run the counters including firmware were 94,318 bytes read,
4,096 written and zero errors. The timing dword was `0x02020005`.
The write stayed in the guest's private disk.

With [AC’97](../ac97/) enabled, OVMF and SeaBIOS both assigned
`0xc140` and `0xc148` to the two IDE channels. See the
[SeaBIOS DMA run](../../docs/seabios.md#bus-master-ide) for the
firmware setup and checkpoint check.

## Scope and checks

The default PIO-only profile leaves programming-interface bit 7 clear and exposes
no bus-master BAR, DMA or UDMA controls. IDETIM and SIDETIM retain writable
timing bits without introducing transfer latency. Both PIO and DMA
disk transfers use the [ATA CHS translator](../ata/#cylinder-head-and-sector-addressing)
when drive/head bit 6 is clear. Native PCI IDE mode and host persistence
are outside this implementation. See the
[Intel PIIX4 data sheet](https://0x04.net/~mwk/doc/intel/82371ab.pdf#page=89)
for function 1 register definitions.

Run `omega build --compare-tests devices/ide/build.omg` from OsEmu.
The tests exercise PCI enumeration and channel gating, firmware-style
drive detection, reset, interrupt acknowledgement, mixed-width reads of
a synthetic boot sector, bounds errors, atomic sector writes, optical-only
access to a primary volume descriptor and independent IRQ14/IRQ15 delivery.
