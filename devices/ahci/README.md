# Single-port SATA controller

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
UDMA/133 and attached a 128-sector disk. After writing sector 23,
syncing and dropping the guest page cache, the read returned
`41 48 43 49 34 32 0a`. The run completed seven commands with zero
errors, 12,288 storage bytes read and 4,096 written. The first two
IDENTIFY replies are excluded from the storage byte count. Verify the
hex dump and the counters since a shell prompt alone proves neither
disk discovery nor DMA. The original host image stayed unchanged.

## Device model

The [PCI and MMIO model](ahci.omg) implements the register layout
and command structures of [AHCI 1.3.1](https://www.intel.la/content/dam/www/public/us/en/documents/technical-specifications/serial-ata-ahci-spec-rev1-3-1.pdf).
The [Linux bus](../../machines/pc/sata.omg) exposes PCI function
`00:03.0`, device `8086:2922`, class `010601`, with a relocatable
4 KiB BAR5 at `0xfebf0000` and INTA wired to IRQ11. Memory decode,
bus mastering and INTx masking follow the PCI command register.
Only aligned 32-bit register accesses are supported.

The [command engine](command.omg) executes non-queued requests
synchronously, in ascending slot order. It supports all 32 slots,
soft reset, COMRESET, IDENTIFY, transfer mode selection, CHECK POWER
MODE, FLUSH CACHE and ordinary or extended READ/WRITE SECTORS and
READ/WRITE DMA. Each issued command updates the transferred-byte
count and reports completion through the port registers and received
FIS area. A failed command latches a task file or host bus error.
Stop the engine and clear the error before reusing the slot.

The [transfer engine](transfer.omg) accepts up to 256 physical region
descriptors with 32-bit DMA addresses. It checks all descriptors and
the complete disk range before moving any payload. Each segment must
be word aligned and even in length. The combined byte count must
match the requested transfer. Buffers overlapping the command list,
current command table or received FIS area fail validation. The
controller uses borrowed guest RAM and an [ATA drive](../ata/) with
either raw or sparse backing. Extended requests still fit within the
existing drive geometry. Sparse writes check the whole page budget
before committing the first sector.

The profile omits NCQ, ATAPI, MSI, power transitions, hotplug,
port multipliers and 64-bit DMA. Linux can log a link power management
warning and keep the port at full power. These checks cover direct
Linux entry. Windows and firmware-driven SATA boot remain unverified.

```
omega build --compare-tests devices/ahci/build.omg
omega build --compare-tests --group StorageTests::run machines/pc/build.omg
omega build --compare-tests firmware/linux/build.omg
```
