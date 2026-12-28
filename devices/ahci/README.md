# SATA controller

The direct Linux runner can present a private writable disk through
AHCI. Use `--ahci-shell=COMMAND INITRD DISK.raw` for a serial shell
or `--ahci=KERNEL_ARGUMENTS INITRD DISK.raw` for an explicit kernel
command line. The raw image must contain 4–262,144 complete 512-byte
sectors. Writes disappear on exit. This profile has no checkpoint mode.

## Check guest DMA

Use the full `boot/vmlinuz-virt` and `boot/initramfs-virt` from the
[Alpine 3.22.2 virt x86-64 ISO](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/alpine-virt-3.22.2-x86_64.iso).
The full initramfs includes `sd_mod.ko`. An image stripped of this
module can still recognize the controller without creating `/dev/sda`.
Set `$KERNEL` and `$INITRD` to the two extracted files.

```
omega build --build-dir build/linux-ahci apps/linux/build.omg
omega run --target windows_x86_64 tools/smoke-rom/build.omg > build/smoke.rom
build/linux-ahci/osemu_linux \
  '--ahci-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b cat /proc/partitions; if [ -b /dev/sda ]; then echo AHCI42 | $b dd of=/dev/sda bs=512 seek=23; $b sync; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/sda bs=512 skip=23 count=1 | $b hexdump -C; fi; echo DONE' \
  "$INITRD" build/smoke.rom < "$KERNEL" > build/ahci.serial 2> build/ahci.log
```

Here the 64 KiB smoke ROM supplies disposable disk contents. Linux
6.12.51-0-virt entered directly, identified `OsEmu SATA Disk`, set
UDMA/133 and attached a 128-sector disk with `NCQ (depth 32)`.
After writing sector 23,
syncing and dropping the guest page cache, the read returned
`41 48 43 49 34 32 0a`. The run completed seven commands with zero
errors, 12,288 storage bytes read and 4,096 written. The last
command was READ FPDMA QUEUED (60h). The first two
IDENTIFY replies are excluded from the storage byte count. Verify the
hex dump and the counters since a shell prompt alone proves neither
disk discovery nor DMA. The original host image stayed unchanged.

## Boot through OVMF

The [reset runner](../../apps/reset/main.omg) also accepts `--ahci`
after the optional `--ram=MIB` and before any frame, shell, dialog or
disk options. Supply a primary raw disk after VARS or select a
[sparse primary](../ata_stream/). The primary moves exclusively to
SATA. The PIIX secondary remains available for `--cdrom` or
`--secondary`. To put the disc and optional disk on SATA together,
select [`--ahci-cd`](#optical-port). Omitting both flags keeps PIIX.
To expose one [PCI MSI vector](#message-signaled-interrupts), use
`--ahci-msi` or `--ahci-cd-msi` in place of its corresponding flag.

The [Alpine disk installation](../../docs/alpine-disk.md) follows an
offline setup from CD to a bootable GPT disk. It places both the ESP
and ext4 root above 128 GiB and boots the resulting disk in OsEmu and
QEMU without attaching the original CD.

To check a [Cathedral kernel](../../docs/cathedral.md), set `$CODE`
and `$VARS` to the OVMF firmware pair and `$EFI` to the guest EFI
executable. Use the plain kernel without a user bundle.

```
omega build --build-dir build/reset apps/reset/build.omg
omega build --build-dir build/esp tools/esp/build.omg
build/esp/osemu_esp < "$EFI" > build/boot.raw
build/reset/osemu_reset --ahci "$VARS" build/boot.raw \
  < "$CODE" > build/sata.serial 2> build/sata.log
omega run --target windows_x86_64 tools/boot-check/build.omg -- --cold-ahci < build/sata.serial
```

With the 64 MiB ESP whose SHA-256 is
`b7d29c8d335b26d9345faee981e800d51cc52a2b86242ac0d1658c52e717f92e`,
OVMF chose `Pci(0x3,0x0)/Sata(0x0,0xFFFF,0x0)`. The checker verified
both firmware lines and all 27 Cathedral markers through the ring-3
fault test. With [PCI interrupt routing in ACPI](../fw_cfg/#cold-firmware-acpi)
and the [SMBIOS inventory](../fw_cfg/#smbios-inventory),
the guest exited at `0x3b68cb97` retired instructions with a fresh
[writable flash store](../../firmware/flash/). The controller recorded
72 commands, zero errors and no writes to the ESP. The original
`--cold` checker requires the PIIX path and rejects this transcript.

To exercise SATA alongside ATAPI, use `build/bridge.iso` from the
[Alpine high-LBA recipe](../ata_stream/#reproduce-a-high-lba-write).

```
build/reset/osemu_reset --ahci \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b cat /proc/partitions; if [ -b /dev/sda ]; then echo SATA-COLD | $b dd of=/dev/sda bs=512 seek=134217727; $b sync; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C; fi; echo DONE' \
  --sparse-out=64,256 --cdrom build/bridge.iso "$VARS" \
  < "$CODE" > build/sata.osad 2> build/sata-export.log
```

The firmware booted the PIIX CD. Alpine found 134,217,728 sectors
on the SATA disk, wrote the final sector and read back `SATA-COLD`.
The exported disk contained one allocated page and measured 68,096
bytes. SHA-256 was
`33a2ffcfdb5c3c79ac67539621fe212da00cb3dcc19b7d90d0e1fb3b5b132e00`.

## Restore with 64-bit DMA

On cold boots with more than 3 GiB of RAM, the controller advertises
64-bit DMA. Reboot the exported disk with 4 GiB installed.

```
build/reset/osemu_reset --ram=4096 --ahci \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C' \
  --sparse=64,256 --cdrom build/bridge.iso "$VARS" build/sata.osad \
  < "$CODE" > build/sata-reload.serial 2> build/sata-reload.log
```

The Alpine kernel saw a high RAM bank at `0x100000000–0x13fffffff`
and reported the `64bit` flag. The guest read back `SATA-COLD` from
sector 134,217,727. The log showed two successful disk commands with
payloads above 4 GiB, 8,192 bytes read and zero errors. The
`high transfers` counter excludes IDENTIFY and counts each successful
read, write, discard or log transfer once if any payload descriptor used a
nonzero upper address. A second 4 GiB boot wrote 512 KiB starting at sector
8192, replaced the first nine bytes with `HIGH-DMA` and LF, dropped
the page cache and read the marker back. It recorded five high
transfers with zero errors.

## Device model

The [PCI and MMIO model](ahci.omg) implements the register layout
and command structures of [AHCI 1.3.1](https://www.intel.la/content/dam/www/public/us/en/documents/technical-specifications/serial-ata-ahci-spec-rev1-3-1.pdf).
The [Linux bus](../../machines/pc/sata.omg) exposes PCI function
`00:03.0`, device `8086:2922`, class `010601`, with a relocatable
4 KiB BAR5 at `0xfebf0000` and INTA wired to IRQ11. Memory decode,
bus mastering and INTx masking follow the PCI command register.
Only aligned 32-bit register accesses are supported.

The [command engine](command.omg) executes requests
synchronously, in ascending slot order. It supports all 32 slots,
soft reset, COMRESET, IDENTIFY, transfer mode selection, CHECK POWER
MODE, [SMART](../ata/#smart-health-data), FLUSH CACHE, TRIM and ordinary or extended READ/WRITE SECTORS and
READ/WRITE DMA. Each issued command updates the transferred-byte
count and reports completion through the port registers and received
FIS area. A failed command latches a task file or host bus error.
Stop the engine and clear the error before reusing the slot.

The [transfer engine](transfer.omg) accepts up to 256 physical region
descriptors. Direct Linux and low-memory cold boots use 32-bit DMA.
Cold high-memory boots use 64-bit command lists, received FIS areas,
command tables and payload buffers. The board translates each whole
span through [the PC RAM map](../../machines/pc/physical.omg). A
single span cannot cross the PCI hole, though one scatter/gather
list can mix low and high buffers. It checks all descriptors and
the complete disk range before moving any payload. Each segment must
be word aligned and even in length. The combined byte count must
match the requested transfer. Buffers overlapping the command list,
current command table or received FIS area fail validation. The
controller uses borrowed guest RAM and an [ATA drive](../ata/) with
either raw or sparse backing. Extended requests still fit within the
existing drive geometry. Sparse writes check the whole page budget
before committing the first sector.

### Check SMART through Linux

The SMART data and threshold commands require a read list of exactly
512 bytes. They set PSS and complete with a register FIS. The transferred
byte count includes the page, while disk read statistics exclude it.
Non-data SMART commands require an empty list. RETURN STATUS writes
4Fh and C2h to the LBA mid and high bytes of the register FIS.

An Omega probe inside cold Alpine 3.22.2 used ATA PASS-THROUGH(16)
on a disposable 256 GiB OSAD disk under `--ram=512 --ahci-cd-msi`.
It checked IDENTIFY, RETURN STATUS, the attribute IDs and both page
checksums, enabled autosave, disabled SMART and checked IDENTIFY
again. A 157,216,696-byte OSFC restored with SMART disabled. The
probe re-enabled SMART, repeated the checks and saw the enabled
bit in IDENTIFY. The guest powered down through S5 with 21 SATA
commands, zero errors and zero disk writes. Both passes also worked
in one cold `--piix-dma` boot. Linux warned that the probe's SCSI
ioctl was deprecated. These checks have not run under Windows.

### Verify and force unit access

The [READ VERIFY commands](../ata/) require an empty descriptor
list and a clear write bit. They check the entire range and complete
with a register FIS and zero transferred bytes. WRITE DMA FUA EXT
(3Dh) uses the same 48-bit DMA path and validation as WRITE DMA EXT.
IDENTIFY words 84 and 87 set the
[FUA bit](https://github.com/torvalds/linux/blob/master/include/linux/ata.h#L582-L587)
in the supported and active [command sets](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ata/ns-ata-_identify_device_data).
Successful writes reach the caller's backing before completion.
FUA does not export a file or guarantee durability on the host.

An Alpine 3.22.2 guest under OVMF ran an Omega probe with
`--ram=512 --ahci-cd-msi` and a `--sparse=256,1` disk. It issued
SCSI VERIFY(10) at LBA 0 and 536870911 and used ATA PASS-THROUGH(16)
to write D3h and 7Bh at the ends of that final sector with 3Dh.
The guest defaulted to `libata.fua=0`, so the explicit pass-through
exercised the command even with ordinary SCSI FUA disabled.
READ(10) returned both bytes. After OSFC restore and a guest cache
drop, a fresh block read matched. S5 completed with 512 bytes written,
two allocated pages including the probe and zero AHCI errors.

## Native command queuing

The [queue model](ncq.omg) advertises 32 slots for READ and WRITE
FPDMA QUEUED (60h and 61h). Set the tag in PxSACT before writing
PxCI. The tag in the request must match the command slot. The
[sector count comes from the feature bytes](https://github.com/torvalds/linux/blob/master/drivers/ata/libata-core.c#L711-L736)
and zero means 65,536 sectors. Each command is bounded to 32 MiB and
uses the same DMA and disk preflight checks as an ordinary transfer.
Writes with FUA complete directly in the caller's image.

Multiple issue bits execute in ascending slot order. Each success
writes a DMA Setup FIS and a Set Device Bits FIS, clears its active
tag and sets PxIS.SDBS. The received FIS area retains the last
completion. Read PxSACT to track every outstanding tag. There is no
asynchronous media work, priority scheduling or queued TRIM.

A task file error halts execution and leaves failed and unprocessed
tags active. Stop the command engine to clear PxCI and PxSACT, clear
the error status and restart the engine. READ LOG EXT (2Fh) provides
the directory at address 00h and a [checksummed NCQ error record](https://github.com/torvalds/linux/blob/master/drivers/ata/libata-sata.c#L1380-L1432)
at address 10h. A successful read consumes the record. Controller and
device resets forget it. A host bus error leaves the record alone.
See AHCI 1.3.1 sections 3.3.13, 5.3.13 and 6.2.2.2 for the register
and recovery rules.

Alpine 6.12.51 reported `NCQ (depth 32)` on both direct and cold
boots. A 512 MiB cold boot mounted the [ext4 volume](#exercise-trim-in-linux)
written through PIIX. It read `FILE-72`, wrote a 3 MiB file and a
second file containing `QUEUE-32`, synced, dropped caches and read
the marker and 3,145,728-byte file back. The guest unmounted cleanly
after 88 disk and 12 optical commands with zero errors.

In the [capacity test](#exercise-trim-in-linux) Linux
identified four rejected WRITE FPDMA QUEUED commands by tag, then
disabled queuing and retried twice using WRITE DMA. The guest
reported an I/O error at sector 4224. The controller recorded zero
written bytes on that boot.

## Discard and flush

The disk accepts non-queued DATA SET MANAGEMENT (06h) with the TRIM
feature. IDENTIFY words 69, 105 and 169 advertise deterministic zero
reads, a single 512-byte descriptor block and TRIM support. This
matches the [Linux capability checks](https://github.com/torvalds/linux/blob/master/include/linux/ata.h#L866-L900)
and [non-queued request format](https://github.com/torvalds/linux/blob/master/drivers/ata/libata-scsi.c#L3677-L3700).

The [discard engine](../ata/trim.omg) validates up to 64 ranges before
modifying the disk. Each entry has a little-endian 48-bit starting LBA
and a 16-bit sector count. Zero counts are ignored. The engine merges
overlapping and adjacent ranges and clears only the requested sectors.
Sparse disks release slots for whole 64 KiB pages, including the last
partial page if the command covers all its logical sectors. A partial
discard keeps the slot. Reads from discarded sectors return zero.
The controller reports the 512 descriptor bytes in PRDBC and excludes
them from the storage byte counters.

FLUSH CACHE (E7h) and FLUSH CACHE EXT (EAh) acknowledge writes already
completed in the caller-owned image. The disk has no volatile write
cache. The guest cannot force host persistence. Export an OSAD image
to retain changes after the runner exits.

### Switch controllers between boots

The [raw converter](../../tools/osad-raw/) restored the 64 GiB OSAD
fixture byte for byte. A 512 MiB PIIX boot with the Alpine APIC ISO
read `SATA-COLD` at LBA 134217727, wrote `PIIX-56` there and exported
one page. A fresh `--ahci-cd` boot read `PIIX-56`, wrote `SATA-63` to
the same LBA, synced, dropped the guest page cache and read back the
new marker. It exported one page and reported zero errors on both
links. These tests moved a data disk between controllers. They do
not establish that an installed OS has drivers for both boot devices.

### Exercise TRIM in Linux

Use only a disposable copy of the 64 GiB fixture, a new output file
and [the APIC-enabled Alpine ISO](../fw_cfg/#check-the-pci-interrupt-route-under-linux).
The following guest command discards the last 64 KiB, including the
marker on the final sector. Keep the BusyBox command inside the
quoted `--shell` argument.

```
build/reset/osemu_reset --ram=4096 --ahci-cd \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b cat /sys/block/sda/queue/discard_max_bytes; if [ -b /dev/sda ]; then $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C; $b blkdiscard -o 68719411200 -l 65536 /dev/sda && echo TRIM-$((9*9)); $b sync; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C; $b cat /sys/block/sda/stat; fi' \
  --sparse-out=64,256 --cdrom build/apic.iso "$VARS" build/sata.osad \
  < "$CODE" > build/discarded.osad 2> build/discarded.log
```

Alpine reported a maximum discard of 2,147,450,880 bytes, completed
one discard of 128 sectors and printed `TRIM-81`. After dropping the
cache the last sector contained only zeros. The allocation count
went from one to zero. The 2,048-byte OSAD file matched a blank disk
with the same geometry and capacity byte for byte.

On a 1 GiB disk with a 1 MiB page budget, Alpine filled 16 slots,
discarded a whole page and wrote to a fresh page. The image still
used 16 slots. After a reboot, discarding just 32 KiB of an occupied
page kept the slot. A write to a new page caused a guest I/O error.
The runner reported arena exhaustion, returned status 2 and wrote
zero bytes to stdout. A direct Linux boot on a private raw disk also
discarded just sector 127 and read back zeros there with both markers
in sectors 126 and 128 intact.

A separate Ubuntu 24.04.4 initramfs test placed a marker at 48 MiB
and ran `mkfs.ext4` with discard on the first 256 MiB of a private
disk. The marker disappeared. Linux counted two completed discards
covering 524,296 sectors. After controller reset OsEmu completed 75
disk commands and 24 optical commands with zero errors.

Alpine mounted that ext4 filesystem through PIIX, wrote `FILE-72`
to `/controller`, synced and unmounted it. A fresh Alpine boot with
`--ahci-cd` mounted the exported image, read the file and unmounted
cleanly. Both exports contained seven allocated pages.

## SATA index and data ports

Cold PC builds expose PCI capability `12h` at `A8h`. When MSI is
available it remains first in the list at `50h`. The SATA capability
points into a relocatable 32-byte I/O BAR4, following
[AHCI 1.3.1 sections 2.4 and 10.14](https://www.intel.com/content/dam/www/public/us/en/documents/technical-specifications/serial-ata-ahci-spec-rev1-3-1.pdf)
and the [ICH9 layout in QEMU](https://github.com/qemu/qemu/blob/v11.0.0/hw/ide/ich.c#L141-L155).
Direct Linux keeps the MMIO-only profile.

Enable PCI I/O decoding and use aligned 32-bit accesses. Write the
byte offset of the AHCI register to BAR4 + 16, then read or write
BAR4 + 20. The [index](pair.omg) retains bits 11 through 2 until
changed. The data port uses the same register and DMA engine as
BAR5, including interrupt delivery and the second port when present.
It works with PCI memory decoding disabled. DMA still needs bus
mastering. Host software should use one access mechanism at a time.
The [storage checkpoint](../storage_state/#sata-recovery) preserves
the assigned I/O ports and current selection.

An Alpine 3.22.2 cold boot with `--ram=512 --cpu=x86-64-v2
--ahci-cd-msi --boot=cd` and a `--sparse=64,8` primary assigned
BAR4 at `C000h`. The Linux guest used four-byte transfers to
`/sys/bus/pci/devices/0000:00:03.0/resource4`. Writing `FFFFF00Fh`
at byte 16 selected offset `0Ch` and byte 20 returned `3` for the
two implemented ports. After syncing a disk marker and unbinding
`ahci`, the guest selected `100h`, wrote `8000h` to the command list
base and saved an OSFC. On resume both values remained intact.
Selecting `1A4h` returned the ATAPI signature `EB140101h`. Rebinding
`ahci` found the CD-ROM and the marker on the 64 GiB disk with no
controller errors. The same Linux probe on QEMU ICH9 returned
`3Fh` for six implemented ports and matched the index masking and
command list base readback.

## Message-signaled interrupts

The cold runner offers `--ahci-msi` for a SATA disk and
`--ahci-cd-msi` for the optical pair. The disk and optical ports
share a [single MSI vector](../msi/). IRQ11 remains active until the
guest enables MSI. The original `--ahci` and `--ahci-cd` profiles
keep their IRQ11-only behavior. Direct Linux remains on the PIC.

To verify delivery, use the [Alpine optical boot](#optical-port)
with `--ahci-cd-msi` and add the following guest commands at the
end of the quoted shell argument.

```
$b cat /proc/interrupts | $b grep ahci
$b ls /sys/bus/pci/devices/0000:00:03.0/msi_irqs
```

On a 512 MiB cold boot with the [ext4 data disk](#exercise-trim-in-linux)
Alpine read `FILE-72`, wrote 3 MiB and a new marker file, synced,
dropped caches and read both new files before unmounting. The kernel
counted 67 edge interrupts on IRQ24 for `PCI-MSI-0000:00:03.0`.
The runner reported 67 delivered, zero refused, 55 SATA commands,
12 optical commands and zero errors after controller reset. The
counts describe that run. Filesystem allocation can vary per boot.

### Move MSI delivery between CPUs

Use the [two-core Alpine test image](../fw_cfg/#verify-both-cores-under-alpine-linux)
and its matching firmware pair. This test reads two disjoint 4 MiB
regions of a blank disk. The guest requests CPU1 for the first read
and CPU0 for the second. Linux assigned IRQ24 on this hardware. If
the number under `msi_irqs` changes, adjust the guest paths.

```
build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --ahci-cd-msi \
  --smp=2 --progress --steps=14000000000 \
  '--shell=b=/bin/busybox; $b mkdir -p /proc /sys /dev; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b ls /sys/bus/pci/devices/0000:00:03.0/msi_irqs; $b grep -E "CPU0|ahci" /proc/interrupts; echo 1 > /proc/irq/24/smp_affinity_list; $b dd if=/dev/sda of=/dev/null bs=1M count=4; $b cat /proc/irq/24/effective_affinity_list; $b grep ahci /proc/interrupts; echo 0 > /proc/irq/24/smp_affinity_list; $b dd if=/dev/sda of=/dev/null bs=1M count=4 skip=8; $b cat /proc/irq/24/effective_affinity_list; $b grep ahci /proc/interrupts; echo IRQ-$((7*6))' \
  --sparse=64,8 --cdrom build/apic.iso "$VARS" < "$CODE" \
  > build/msi.serial 2> build/msi.log
```

For the QEMU comparison, start a private blank disk with zero-filled
reads, then enter the same guest commands at the serial prompt.

```
cp "$VARS" build/msi-vars.fd
qemu-system-x86_64 -machine pc -cpu Haswell -accel tcg,thread=single \
  -m 4096M -smp 2,sockets=1,cores=2,threads=1 -display none -net none \
  -no-reboot -monitor none -serial stdio \
  -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file=build/msi-vars.fd \
  -device ich9-ahci,id=sata,bus=pci.0,addr=0x3 \
  -blockdev driver=null-co,node-name=blank,size=68719476736,read-zeroes=on \
  -device ide-hd,bus=sata.0,drive=blank \
  -drive media=cdrom,format=raw,file=build/apic.iso,if=none,id=cd \
  -device ide-cd,bus=sata.1,drive=cd
```

Both guests reported effective CPU 1 after the first read and CPU 0
after the second. Each read returned 4,194,304 bytes. These are the
cumulative IRQ24 counts from the reference runs on macOS arm64.

| Point | OsEmu CPU0 | OsEmu CPU1 | QEMU 11.0.2 CPU0 | QEMU 11.0.2 CPU1 |
| --- | ---: | ---: | ---: | ---: |
| Before the reads | 16 | 0 | 16 | 0 |
| After reading on IRQ target 1 | 17 | 4 | 17 | 32 |
| After reading on IRQ target 0 | 25 | 5 | 49 | 33 |

In both runs the previous target counted one more interrupt after
each request. Check the effective target **after** disk activity.
An earlier probe reading it immediately after each affinity write
still saw the old target. Exact command and interrupt counts vary.
OsEmu reported 30 deliveries, zero refusals, 18 SATA commands and
12 optical commands with no errors. Fifteen disk and eight optical
transfers used high memory. No sparse disk pages were allocated.

#### Repeat the migration from a two-core checkpoint

Stop when Linux reports its processor inventory. This preserves both
processors before the kernel configures the SATA driver.

```
build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --ahci-cd-msi \
  --smp=2 --progress --steps=14000000000 \
  '--save-dialog=smp: Brought up 1 node, 2 CPUs' \
  --sparse=64,8 --cdrom build/apic.iso "$VARS" < "$CODE" \
  > build/irq.osfc 2> build/irqcap.log
build/reset/osemu_reset --ram=4096 --load --progress --steps=14000000000 \
  '--shell=b=/bin/busybox; $b mkdir -p /proc /sys /dev; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b ls /sys/bus/pci/devices/0000:00:03.0/msi_irqs; $b grep -E "CPU0|ahci" /proc/interrupts; echo 1 > /proc/irq/24/smp_affinity_list; $b dd if=/dev/sda of=/dev/null bs=1M count=4; $b cat /proc/irq/24/effective_affinity_list; $b grep ahci /proc/interrupts; echo 0 > /proc/irq/24/smp_affinity_list; $b dd if=/dev/sda of=/dev/null bs=1M count=4 skip=8; $b cat /proc/irq/24/effective_affinity_list; $b grep ahci /proc/interrupts; echo IRQ-$((7*6))' \
  --cdrom build/apic.iso < build/irq.osfc > build/irqresume.serial 2> build/irqresume.log
```

The [OSFC inspector](../../tools/osfc/) reported two cores, x86-64-v2,
AHCI optical MSI and an empty 64 GiB sparse primary in the 183,972,512-byte
image at step 1,916,371,760. The runner restored these settings. Adding
`--smp=2` after `--load` returned 2 with no serial output.

On the build with two-core checkpoint support, the 12,881 bytes from
the resume matched the end of a fresh control boot byte for byte.
Both runs ended at step `0xa9122b99` with `0x227d31af` AP1 steps,
IRQ24 counts of 23 and 5, 28 deliveries and zero refusals. Use the
same build for the control and resume. Compare the serial suffix,
since the earlier UART bytes already appeared during capture.

## Optical port

Use `--ahci-cd` after any `--ram=MIB` and before `--vars-out`,
`--steps`, shell or disk options. It requires `--cdrom IMAGE.iso`.
Supply a primary raw or sparse disk to model an installer with a
target disk. Without a primary, the controller still exposes the
optical port. The PIIX ports have no attached drives in either case.

Use [the APIC-enabled Alpine ISO](../fw_cfg/#check-the-pci-interrupt-route-under-linux)
and the [disk exported above](#boot-through-ovmf).

```
build/reset/osemu_reset --ram=4096 --ahci-cd \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b modprobe sr_mod; $b cat /proc/partitions; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C; $b dd if=/dev/sr0 bs=2048 skip=16 count=1 | $b hexdump -C | $b head -3; $b cat /proc/interrupts' \
  --sparse=64,256 --cdrom build/apic.iso "$VARS" build/sata.osad \
  < "$CODE" > build/optical.serial 2> build/optical.log
```

With fresh writable VARS, OVMF chose `Pci(0x3,0x0)/Sata(0x1,0xFFFF,0x0)`.
Linux reported two implemented ports and UDMA/100 on the optical link.
The reads returned `SATA-COLD` on `sda` and the ISO volume descriptor
`CD001` on `sr0`. After Linux reset the controller, it completed five
disk and 45 optical commands with zero errors, including two disk
and 32 optical transfers above 4 GiB. Linux counted 50 interrupts
through IO-APIC 11 and none on IRQ14 or IRQ15. A 512 MiB boot without
the sparse disk also read the descriptor and counted 45 AHCI interrupts.

### Compare an Ubuntu installer disc with QEMU

Use [Ubuntu Server 24.04.4's serial ISO](../../docs/ubuntu-iso.md#cold-boot-into-the-initramfs)
and a disposable copy of the 64 GiB OSAD fixture above. The test writes
to the guest disk. Run it only on a private disposable image. The
initramfs bypasses automatic module loading, so load `ahci` explicitly.
Ubuntu's small BusyBox lacks `dd` and `hexdump`. A loop device maps
the last 512 bytes of the disk to offset zero for the shell's `read`.

```
build/reset/osemu_reset --ram=4096 --ahci-cd --steps=30000000000 \
  '--shell=b=/bin/busybox; $b uname -mr; $b mkdir -p /proc /sys /dev /cdrom; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b sleep 1; /sbin/modprobe ahci; /sbin/modprobe loop; $b sleep 2; $b cat /proc/partitions; $b cat /proc/modules; $b mount -t iso9660 -o ro /dev/sr0 /cdrom && $b cat /cdrom/.disk/info; echo DISC-$((6*7)); if [ -b /dev/sda ]; then dev=/dev/sda; if /sbin/losetup -o 68719476224 /dev/loop0 /dev/sda; then dev=/dev/loop0; read -r before < $dev; echo BEFORE-$before; fi; echo SATA-$((24*7)) > $dev; $b sync; echo 3 > /proc/sys/vm/drop_caches; read -r after < $dev; echo AFTER-$after; fi; $b cat /proc/interrupts' \
  --sparse=64,256 --cdrom serial.iso "$VARS" build/sata.osad \
  < "$CODE" > build/ubuntu-sata.serial 2> build/ubuntu-sata.log
```

To compare the same guest on QEMU, [convert the disk to raw](../../tools/osad-raw/)
and use a private copy of the same firmware variable store. At the
serial prompt, enter the command inside the `--shell=` argument above.

```
qemu-system-x86_64 -machine pc,max-ram-below-4g=3G -accel tcg \
  -cpu Haswell -smp 1 -m 4096M -nodefaults -display none \
  -serial mon:stdio -nic none -no-reboot \
  -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file="$PRIVATE_VARS" \
  -device VGA,addr=0x2 -device ich9-ahci,id=sata,addr=0x3 \
  -drive if=none,id=target,file=build/sata.raw,format=raw,snapshot=on \
  -device ide-hd,drive=target,bus=sata.0 \
  -drive if=none,id=iso,file=serial.iso,media=cdrom,readonly=on,format=raw \
  -device ide-cd,drive=iso,bus=sata.1,bootindex=1
```

Both OsEmu and QEMU 11.0.2 reported `6.8.0-100-generic x86_64`,
67,108,864 KiB on `sda` and 3,325,654 KiB on `sr0`. Both mounted the
ISO, printed the Ubuntu Server release label and `DISC-42`, then printed
`BEFORE-SATA-COLD` and `AFTER-SATA-168` across the write, sync and
page-cache drop. OsEmu completed nine SATA commands and 47 optical
commands after the controller reset, with zero errors. All 56 interrupts
arrived on IRQ11 through the PIC. QEMU exposed six ports and used
MSI and NCQ. This exercises the Ubuntu initramfs and both drives.
It does not install Ubuntu or test Windows.

### Port implementation

The optional [port pair](pair.omg) exposes one PCI function with two
implemented ports. Port 0 is the existing disk and can have an empty
link. Port 1 identifies as an ATAPI CD-ROM. Each port has its own
command and received-FIS buffers, interrupt mask and status. Clearing
one port's interrupt leaves the other pending. The PCI command register,
host reset and global interrupt enable apply to both.

The [packet engine](packet.omg) accepts 12-byte commands from the ACMD
field and borrows a read-only disc. It shares the [MMC command set](../atapi/#command-coverage)
with the PIIX optical device. ATAPI identification reports DMA support.
The host can request more bytes than an inquiry returns. The controller
validates all PRDs, copies only the reply, and reports the exact byte
count in the command header. A failed DMA cannot consume saved sense or
change the tray. See the [OVMF command table setup](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Bus/Ata/AtaAtapiPassThru/AhciMode.c#L498-L525)
and [QEMU optical identification](https://github.com/qemu/qemu/blob/master/hw/ide/core.c#L237-L279).

The disk accepts STANDBY IMMEDIATE (E0h), IDLE IMMEDIATE (E1h) and
CHECK POWER MODE (E5h). A queued or ordinary data transfer wakes a
standby disk immediately. IDENTIFY and host controller reset preserve
the mode. The [storage checkpoint](../storage_state/) carries it in
byte 18 of the AHCI port record. The [Linux ATA command definitions](https://github.com/torvalds/linux/blob/master/include/linux/ata.h)
give the command codes.

Resuming the [ext4 shell checkpoint](../../machines/cold_checkpoint/#stop-on-serial-output)
and issuing `$b poweroff -fn` after remount, readback and unmount
completed E0h and reached ACPI S5. The controller counted 59 disk
commands, 12 optical commands, 71 MSI deliveries and zero errors.

The profile omits MSI-X, link power transitions,
hotplug and port multipliers. Linux can log a link power management
warning and keep the port at full power. Windows remains unverified.

```
omega build --compare-tests devices/ahci/build.omg
omega build --compare-tests --group StorageTests::run machines/pc/build.omg
omega build --compare-tests --group BusTests::run machines/pc/build.omg
omega build --compare-tests apps/reset/scanout/build.omg
omega build --compare-tests tools/boot-check/build.omg
omega build --compare-tests firmware/linux/build.omg
```
