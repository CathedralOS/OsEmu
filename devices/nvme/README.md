# PCI NVMe

The controller owns registers and cursors for one namespace. Callers
provide RAM and an [ATA drive](../ata/) for each doorbell. The drive
supplies 512-byte sectors in raw or OSAD storage. Its ATA task file stays
idle. There is no host file access, clock or background I/O.

```
omega build --compare-tests devices/nvme/build.omg
```

## Bus contract

- Use `nvme::reset(msi)` to create a `state::Device`. An all-zero device
  denotes an absent controller. Expose PCI 1b36:0010 at 00:03.0, class
  010802, using `config_read` and `config_write`. This slot is shared
  with the alternative AHCI and VirtIO disk profiles.
- BAR0/BAR1 form one 16 KiB, 64-bit, non-prefetchable aperture. Check
  `claims` on accesses outside RAM. `read` and `write` take dword offsets
  in bytes. Split a 64-bit register access into its two dwords.
- Supply a stable physical address translator to `write::<Map>`. It
  returns the packed offset of a complete span or `prp::INVALID`.
  Use `prp::flat` for a single contiguous bank starting at zero.
- Sample `interrupt` after configuration and register writes for INTA
  on IRQ 11. With one LAPIC, `poll_msi` returns its pending vector or
  zero. For multiple LAPICs, use `pending` with the shared [MSI
  capability](../msi/) and route each edge once. Enabling MSI suppresses
  INTx. A pending completion survives vector masking.
- Use `nvme::reset_msix()` for three independent MSI-X vectors. This
  variant offers INTx until the guest enables MSI-X. PCI capability
  0x50 locates the 48-byte table at BAR0+0x2000 and the read-only
  pending-bit array at BAR0+0x3000. All three vectors start masked.
  The admin queue uses vector 0. Each I/O completion queue selects
  one vector from 0 to 2 at creation. Several completions from one
  doorbell can share an edge. Function and vector masks retain
  pending bits even when a guest polls the queue. This follows the
  [NVMe interrupt model](https://nvmexpress.org/wp-content/uploads/NVM-Express-1_4c-2021.06.28-Ratified.pdf)
  and [QEMU mask handling](https://github.com/qemu/qemu/blob/master/hw/pci/msix.c).
- Call `take_msix` once per vector after PCI configuration, table or
  doorbell writes. Route the returned message through the same LAPIC
  destination checks as MSI when its `present` field is true. Invalid
  encodings never write to guest RAM. Disabling bus mastering defers
  delivery. INTMS and INTMC writes have no effect while MSI-X is enabled.
- Get Features 09h returns the selected vector index and its coalescing
  disable bit. Set Features 09h checks association with an existing
  I/O completion queue. Controller reset clears the settings. This
  implementation keeps the global delay and threshold at zero.

## Scope

This is a bounded subset of the
[NVM Express base specification](https://nvmexpress.org/wp-content/uploads/NVM-Express-1_4c-2021.06.28-Ratified.pdf).
The version register reports 1.3. Admin commands cover Identify, a
single error entry, basic health and firmware logs, current features,
one outstanding asynchronous event request, and creation and deletion
of two paired I/O queues. The namespace is fixed. There are no hotplug
events. Abort reports no command aborted. A reset drops outstanding
requests. The model supports the two queue pairs used by
[EDK II](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Bus/Pci/NvmExpressDxe/NvmExpressHci.c).
It answers the [Linux 6.8 NVM command-set controller probe](https://github.com/torvalds/linux/blob/v6.8/drivers/nvme/host/core.c#L2821-L2837)
with the supported Verify, Dataset Management and Write Zeroes limits.

The Commands Supported and Effects log at ID 05h reports the implemented
admin and NVM opcodes. As in [QEMU](https://github.com/qemu/qemu/blob/master/hw/nvme/ctrl.c),
the logical block content change bit is set for Flush, Write, Write Zeroes
and Dataset Management. Microsoft documents this log as part of
[StorNVMe pass-through](https://learn.microsoft.com/en-us/windows/win32/fileio/working-with-nvme-devices#supporting-the-command-effects-log)
and maps [SCSI Verify to NVMe Verify](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/stornvme-scsi-translation-support).
These interfaces have been tested with Linux. Windows boot remains unverified.

Submission and completion queues must be contiguous, page-aligned,
disjoint and 2 to 256 entries long. The controller consumes ready
commands synchronously and reserves one completion slot to distinguish
full from empty. Returning space through the CQ head doorbell resumes a
blocked SQ. Invalid doorbell indices or a doorbell with bus mastering
disabled set the fatal status bit. Reset by clearing CC.EN.

Read and Write support 64-bit PRPs, qword-aligned PRP lists, a 4 KiB
page size and up to 128 KiB per command. The entire DMA plan is resolved
before copying any bytes. Data must avoid the live queues. Writes also
preflight the complete sparse allocation. Capacity failures leave the
medium unchanged. The disk is write-through, so FUA has the same effect
as ordinary Write and Flush completes in issue order. There is no
volatile cache, SGL, namespace management or format.

Compare reads up to 128 KiB from the disk and compares it to the entire
PRP buffer without writing either one. A difference returns Compare
Failure. Verify reads up to 128 KiB without DMA to the host. It detects
unreadable media mappings. The backing store has no independent integrity
metadata to detect changes to readable bytes. Both commands count toward
the SMART data units read. Fused commands are unsupported.

Dataset Management accepts up to 64 ranges of 1 to 32,768 sectors each.
The controller reads the complete descriptor list through the PRPs and
checks every range before changing the disk. It accepts read and write
hints. Only the deallocate attribute changes data. The shared
[media compactor](../ata/trim.omg) merges overlapping or adjacent
ranges, releases fully covered sparse pages and clears partial pages.
Deallocated sectors read as zeroes. Raw disks retain their size.
Counts over the advertised descriptor or range limits return Command
Size Limit Exceeded, as defined for [Dataset Management](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.2-2025.08.01-Ratified.pdf#page=47).
An invalid attribute bit or zero-length range returns Invalid Field.

Write Zeroes accepts 1 to 256 sectors without a DMA buffer. When DEAC
is set it can release pages as above. Otherwise the controller checks
space for every page before materializing zeroes in holes. An exhausted
arena returns Capacity Exceeded. The SMART data units written counter
excludes Write Zeroes as specified in the
[SMART health log](https://nvmexpress.org/wp-content/uploads/NVM-Express-1_4c-2021.06.28-Ratified.pdf).

The tests cover the 33-fragment limit, chained and malformed lists,
high memory, completion wrap and backpressure, PCI gating, MSI masking,
error logs, reset, queue removal, sparse exhaustion, a split descriptor
list, rejected ranges and reclaiming a whole page from 64 ranges.

## PCI power and function reset

The MSI or MSI-X capability at 50h links to the PCIe endpoint at 80h.
With INTx alone, the PCI capability list starts at 80h. The endpoint
links to Power Management 1.2 at 60h. These offsets follow
[QEMU's NVMe controller](https://github.com/qemu/qemu/blob/v11.0.0/hw/nvme/ctrl.c#L8333-L8393)
for PM and PCIe. OsEmu retains the existing MSI and MSI-X location.
The emulated link is fixed at Gen1 x1 with a 128-byte maximum payload.
The PC still uses configuration mechanism 1 with a 256-byte header.
It has no PCIe extended capabilities, link training or ASPM.

The [power management register](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/ns-wdm-_pci_pmcsr)
at 64h reads 08h in D0 and 0Bh in D3hot. D1 and D2 requests are
ignored. In D3hot the PCI header remains accessible. BAR decoding,
DMA and interrupt delivery stop. No_Soft_Reset preserves the controller
and its pending completions across a return to D0. This PCI state is
independent of [NVMe operational and idle states](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/power-management-for-storage-hardware-devices-nvme).

Writing bit 15 of Device Control at 88h invokes a synchronous
[function-level reset](https://github.com/torvalds/linux/blob/v6.12/drivers/pci/pci.c#L4257-L4301)
in D0. It clears the PCI command, BAR, interrupt line, MSI or MSI-X
state and all controller queues. The driver must reprogram the function.
The namespace and lifetime I/O counters survive. No outstanding SQ entry
executes during reset.

## Snapshot

`checkpoint::measure` returns the exact transport length required by
`checkpoint::save` and `checkpoint::restore`. INTx and MSI use the
original 304-byte record. MSI-X uses a 360-byte record that includes
the table, masks, pending bits and queue vector assignments.
Transport byte 19 uses bits 7 and 6 for endpoint presence and D3hot.
Little-endian 16-bit Device Control and Link Control occupy offsets
220 and 222. Older records with these fields zero restore their
original capability list, including across a guest reboot.
Supply the same translator as for doorbells, the
packed RAM length, and the packed offset where the high bank starts
(RAM length for a single bank). Keep RAM and disk data separately.
The record retains the PCI and interrupt configuration, error log,
pending event request, queue mappings, phase and cursors. Restore
checks bounds, queue overlap, bank boundaries and reserved fields
before replacing the controller. A full CQ resumes its blocked SQ on
the next valid acknowledgment.

## Cold PC

Use `--nvme` for INTx, `--nvme-msi` for a single MSI vector or
`--nvme-msix` for three MSI-X vectors in the [reset](../../apps/reset/)
or [desktop](../../apps/desktop/) app.
The controller replaces the primary disk at PCI 00:03.0. An optional
CD remains on the PIIX secondary channel. Attach a raw disk or
[sparse image](../ata_stream/). Omit the controller flag on resume.
`osfc --info` reports the saved profile as `storage=nvme`,
`storage=nvme-msi` or `storage=nvme-msix`.

### Restore a suspended PCI function

Prepare the [serial Alpine ISO with APIC](../fw_cfg/#check-the-pci-interrupt-route-under-linux)
as `build/apic.iso`. This test writes a marker into the first sector
of a **new blank sparse disk**. Keep the ISO unchanged. The first boot
unbinds Linux's NVMe driver, writes the PMCSR low byte via sysfs and
saves the machine in D3hot. The second reads back that byte, returns
to D0, requests FLR and rebinds the driver.

```
omega build --build-dir build/reset apps/reset/build.omg
FW=/opt/homebrew/share/qemu
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --nvme-msix --boot=cd --steps=12000000000 \
  '--save-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; a=0000:00:03.0; p=/sys/bus/pci/devices/$a; $b cat $p/reset_method; $b hexdump -C -n160 $p/config; $b modprobe nvme; $b sleep 1; $b cat $p/power_state /proc/partitions; echo NVME-PM-FLR >/dev/nvme0n1; $b sync; echo $a >$p/driver/unbind; echo UNBIND-$?; $b printf "\003" | $b dd of=$p/config bs=1 seek=100 count=1 2>/dev/null; $b hexdump -C -s96 -n8 $p/config' \
  --sparse=64,8 --map-iso build/apic.iso "$FW/edk2-i386-vars.fd" \
  <"$FW/edk2-x86_64-code.fd" >build/pm.osfc 2>build/pm.log
build/reset/osemu_reset --ram=512 --load --steps=600000000 \
  $'--send=$b hexdump -C -s96 -n8 $p/config; $b printf "\\000" | $b dd of=$p/config bs=1 seek=100 count=1 2>/dev/null; $b hexdump -C -s96 -n8 $p/config; echo 1 >$p/reset; echo FLR-$?; echo $a >/sys/bus/pci/drivers/nvme/bind; echo BIND-$?; $b sleep 1; $b cat $p/power_state /proc/partitions; $b dd if=/dev/nvme0n1 bs=16 count=1 2>/dev/null |$b hexdump -C; echo END-$((9*19))\nEND-171' \
  --map-iso build/apic.iso <build/pm.osfc
```

Alpine 3.22.2 reported `flr` in `reset_method`. The 156,486,544-byte
checkpoint retained PMCSR 0Bh. Resume read 08h after the D0 request,
printed `FLR-0` and `BIND-0`, then recovered `NVME-PM-FLR` from the
64 GiB disk. The controller reported 43 commands, zero errors and 27
MSI-X messages. Linux's [quirk for PCI ID 1b36:0010](https://github.com/torvalds/linux/blob/v6.12/drivers/nvme/host/pci.c#L3235-L3236)
also printed a warning about ignoring namespace identifiers.

A QEMU 11.0.2 `pc` reference run with its NVMe device and Alpine's
netboot kernel gave the same PMCSR values and `flr` reset method.
Writing the FLR bit directly cleared the PCI command, BAR and IRQ
line there. On OsEmu a separate OVMF boot with `--nvme-msi` reached
Cathedral's `Ring-3 fault ok` after 81 storage commands with no errors.
These tests cover Linux and firmware behavior. Windows Setup remains
untested.

### Reproduce the firmware handoff

Build the [Cathedral ESP](../../tools/esp/) as `build/cathedral.raw`
and prepare [Alpine with APIC](../fw_cfg/#check-the-pci-interrupt-route-under-linux)
as `build/apic.iso`. Keep the ISO unchanged for every resume. With
both devices present, `--boot=disk` asks OVMF to try NVMe first.

```
omega build --build-dir build/reset apps/reset/build.omg
omega build --build-dir build/desktop apps/desktop/build.omg
FW=/opt/homebrew/share/qemu
CODE="$FW/edk2-x86_64-code.fd"
VARS="$FW/edk2-i386-vars.fd"
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --nvme-msi --boot=disk \
  --save-at=830000000 --map-iso build/apic.iso "$VARS" build/cathedral.raw \
  < "$CODE" > build/fw.osfc 2> build/fw.log
build/reset/osemu_reset --ram=512 --load --steps=1000000000 \
  '--dialog=Ring-3 fault ok' --map-iso build/apic.iso < build/fw.osfc
```

On Homebrew QEMU 11.0.2 firmware, OVMF chose Boot0002 on
`Pci(0x3,0x0)/NVMe(0x1,...)` and assigned BAR0 at 0x800000000.
The snapshot recorded 78 commands and no errors. Resume reached
`Ring-3 syscall ok` and `Ring-3 fault ok`. A hidden native desktop
boot produced identical checkpoint bytes. Both runners also matched
after 12 million more steps from this snapshot.

```
build/desktop/osemu_desktop --hidden --steps=830000000 --save --map-iso \
  --boot --ram=512 --cpu=x86-64-v2 --nvme-msi --boot=disk \
  --cdrom=build/apic.iso --disk=build/cathedral.raw "$CODE" "$VARS" > build/gui.osfc
cmp build/fw.osfc build/gui.osfc
build/reset/osemu_reset --ram=512 --load --save-at=12000000 \
  --map-iso build/apic.iso < build/fw.osfc > build/control.osfc
build/desktop/osemu_desktop --hidden --steps=12000000 --save --map-iso \
  build/fw.osfc build/apic.iso > build/window.osfc
cmp build/control.osfc build/window.osfc
```

### Exercise a sparse disk from Ubuntu

The command counts below were recorded before advertising the
Commands Supported and Effects log. A guest probing it can submit
an additional command.

Prepare a [private Ubuntu Server 24.04.4 ISO](../../docs/ubuntu-iso.md#cold-boot-into-the-initramfs)
as `build/nvme.iso` with these GRUB lines and a trailing LF.

```text
linux /casper/vmlinuz console=ttyS0 nokaslr nosmp rdinit=/bin/sh ---
initrd /casper/initrd
boot
```

The command below creates a blank 64 GiB namespace with room for
8 MiB of allocated pages. The guest attaches a loop device at the
final sector, writes a marker, synchronizes, drops its page cache
and reads the marker back. Run it only on the blank test disk.

```
build/reset/osemu_reset --ram=4096 --nvme-msi --boot=cd --steps=30000000000 \
  '--shell=b=/bin/busybox; $b uname -mr; $b mkdir -p /proc /sys /dev; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; /sbin/modprobe nvme; /sbin/modprobe loop; $b sleep 2; $b cat /proc/partitions; if [ -b /dev/nvme0n1 ]; then if /sbin/losetup -o 68719476224 /dev/loop0 /dev/nvme0n1; then echo NVME-$((24*7)) > /dev/loop0; $b sync; echo 3 > /proc/sys/vm/drop_caches; read -r after < /dev/loop0; echo AFTER-$after; fi; fi; $b cat /proc/interrupts' \
  --sparse=64,8 --map-iso build/nvme.iso "$VARS" < "$CODE" \
  > build/nvme.serial 2> build/nvme.log
```

Linux 6.8.0-100-generic reported `67108864 nvme0n1` in KiB
and `AFTER-NVME-168`. MSI used IRQ 16 with both queues sharing a
vector. The INTx profile used IRQ 11. Linux reassigned the BAR below
4 GiB and applied its [namespace identifier quirk](https://github.com/torvalds/linux/blob/v6.8/drivers/nvme/host/core.c#L1459-L1468).
The mapped ISO run completed 30 NVMe commands with zero errors,
six high-memory transfers, 24 KiB read and 4 KiB written. One 64 KiB
OSAD page was allocated. Check the serial output for the returned
marker and the NVMe diagnostics on stderr for the counters.

### Check discard and zero fill

Use the same test ISO and a **new blank namespace**. This destructive
test takes `blkdiscard` and `od` from the installer’s read-only squashfs.
It writes one marker before each operation and evicts the Linux page
cache before sampling the first 16 bytes again.

```
build/reset/osemu_reset --ram=4096 --nvme-msi --boot=cd --steps=30000000000 \
  '--shell=b=/bin/busybox; $b uname -mr; $b mkdir -p /proc /sys /dev /cdrom /lower; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; /sbin/modprobe nvme; /sbin/modprobe loop; /sbin/modprobe squashfs; $b sleep 2; x=/sys/block/nvme0n1; $b cat $x/queue/discard_max_bytes $x/queue/write_zeroes_max_bytes; $b mount -t iso9660 -o ro /dev/sr0 /cdrom && /sbin/losetup /dev/loop0 /cdrom/casper/ubuntu-server-minimal.squashfs && $b mount -t squashfs -o ro /dev/loop0 /lower && $b mount --bind /dev /lower/dev && { n=/dev/nvme0n1; echo FIRST > $n; $b sync; $b chroot /lower /usr/sbin/blkdiscard -v -f -l 65536 $n; echo 3 > /proc/sys/vm/drop_caches; $b chroot /lower /usr/bin/od -N16 -tx1 $n; echo SECOND > $n; $b sync; $b chroot /lower /usr/sbin/blkdiscard -v -f -z -l 65536 $n; echo 3 > /proc/sys/vm/drop_caches; $b chroot /lower /usr/bin/od -N16 -tx1 $n; $b cat $x/stat; }' \
  --sparse=64,8 --map-iso build/nvme.iso "$VARS" < "$CODE" \
  > build/nvme-ranges.serial 2> build/nvme-ranges.log
```

Linux 6.8.0-100-generic reported discard and zero limits of 16,777,216
and 131,072 bytes. Both operations cleared 65,536 bytes. Both samples
read as zeroes. The controller recorded 35 commands, zero errors and
8,192 written bytes, accounting for the two marker writes. Linux
reported 144 sectors written, including the 128 sectors zeroed with
[Write Zeroes](https://github.com/torvalds/linux/blob/v6.8/drivers/nvme/host/core.c#L847-L868).
One sparse page remained allocated.

### Format, trim and remount ext4

This test creates a 32 MiB filesystem at the start of another blank
64 GiB namespace. It writes a file, trims free space, unmounts,
evicts Linux caches and reads the file after remounting. It uses
only the installer initramfs.

```
build/reset/osemu_reset --ram=4096 --nvme-msi --boot=cd --steps=30000000000 \
  '--shell=b=/bin/busybox; $b mkdir -p /proc /sys /dev /mnt; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; /sbin/modprobe nvme; /sbin/modprobe ext4; $b sleep 2; n=/dev/nvme0n1; /sbin/mkfs.ext4 -F -b 4096 -E discard,lazy_itable_init=0,lazy_journal_init=0 $n 8192 && $b mount -t ext4 $n /mnt && { echo NVME-$((13*17)) > /mnt/proof; $b sync; /bin/fstrim -v /mnt; $b umount /mnt && echo 3 > /proc/sys/vm/drop_caches && $b mount -t ext4 $n /mnt && $b cat /mnt/proof && $b umount /mnt; }; $b cat /sys/block/nvme0n1/stat' \
  --sparse=64,64 --map-iso build/nvme.iso "$VARS" < "$CODE" \
  > build/nvme-ext4.serial 2> build/nvme-ext4.log
```

The same kernel returned `/mnt: 25112576 bytes trimmed` and
`NVME-221`. The controller completed 182 commands without errors and
delivered 160 MSI messages. The final sparse image used 97 pages.

### Exercise one MSI-X vector per queue

Make a second test ISO as above, omitting `nosmp` from its GRUB line.
In the ext4 example replace `--nvme-msi --boot=cd --steps=30000000000`
with `--nvme-msix --boot=cd --smp=2 --steps=50000000000`. Append
` /proc/interrupts` to the guest's final `cat` command.

Ubuntu brought both CPUs online, created two I/O queues and read back
`NVME-221` after trim and remount. Its interrupt snapshot showed the
admin and first I/O queue on CPU 0 and the second I/O queue on CPU 1.

| IRQ | Queue | MSI-X index | CPU 0 | CPU 1 |
| --- | --- | --- | --- | --- |
| 24 | nvme0q0 | 0 | 9 | 0 |
| 25 | nvme0q1 | 1 | 61 | 0 |
| 26 | nvme0q2 | 2 | 0 | 89 |

The controller finished with 184 commands, 162 delivered messages,
zero refusals and zero command errors. These counts include initialization
before Linux starts counting interrupts.

The Cathedral boot and restore comparison above also passed using
`--nvme-msix` in both runners. OVMF polled completions. Its 830 million
step checkpoint and a further 12 million step checkpoint each matched
byte for byte between headless and desktop. Resuming the latter reached
`Ring-3 fault ok`.

### Check the command log and media reads

Use the two-core test ISO without `nosmp` and a fresh blank namespace.
Ubuntu's read-only squashfs contains
[`sg_raw` 1.46](https://github.com/hreinecke/sg3_utils/blob/v1.46/doc/sg_raw.8).
The guest requests 64 bytes starting at log offset 1024, verifies the
first sector and compares it with zeroes. It then writes a marker and
repeats the comparison, which should fail. The temporary command
descriptor in `/dev/cmd` is inside the guest's devtmpfs.

```
build/reset/osemu_reset --ram=4096 --nvme-msix --boot=cd --smp=2 --steps=50000000000 \
  '--shell=b=/bin/busybox; $b mkdir -p /proc /sys /dev /cdrom /lower; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; /sbin/modprobe nvme; /sbin/modprobe loop; /sbin/modprobe squashfs; $b sleep 1; $b mount -t iso9660 -o ro /dev/sr0 /cdrom && /sbin/losetup /dev/loop0 /cdrom/casper/ubuntu-server-minimal.squashfs && $b mount -t squashfs -o ro /dev/loop0 /lower && $b mount --bind /dev /lower/dev; z="00 00 00 00"; q="$z $z"; s="$b chroot /lower /usr/bin/sg_raw -C 2"; n=/dev/nvme0n1; h="00 00 00 01 00 00 00 $q $q"; $s -r 64 $n 02 00 00 00 ff ff ff ff $q $q fe ff ff ff ff ff ff ff $z fe ff ff ff 05 00 0f 00 $z 00 04 00 00 $z $q; $s -N $n 0c $h $q $q $q $q $q; echo 05 $h fd ff ff ff ff ff ff ff $z fd ff ff ff $q $q $q > /dev/cmd; $s -N -s 512 -i /dev/zero -c /dev/cmd $n; echo CHANGED >$n; $b sync; $s -N -s 512 -i /dev/zero -c /dev/cmd $n' \
  --sparse=64,8 --map-iso build/nvme.iso "$VARS" < "$CODE" \
  > build/nvme-log.serial 2> build/nvme-log.log
```

The first 16 NVM opcode dwords matched QEMU, including 3 for opcodes
0, 1, 8 and 9 and 1 for opcodes 2, 5 and 12. Log retrieval, Verify
and the first Compare all reported `NVMe Result=0x0`. The second
Compare reported `Compare failure [0x285]`. OsEmu recorded one error
in 36 commands, queue 2, opcode 5, status 0x4285 including the
Do Not Retry bit.
