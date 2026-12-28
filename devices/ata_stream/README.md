# Sparse primary ATA disks

The reset runner can present a blank 1–127 GiB LBA28 primary disk
without allocating its full logical size. Use `--sparse=GIB` or
`--sparse-out=GIB` after any RAM, frame or shell option, before
`--cdrom` or `--secondary`. A final path after VARS supplies a
previously exported OSAD image. Omit it for a blank disk. The size
must match on every load.

- `--sparse=GIB` keeps the primary private for the duration of the run.
- `--sparse-out=GIB` writes one complete OSAD image to stdout. Serial
  output and diagnostics go to stderr. If `--frame=STEPS,EVENT...`
  is present, the schedule and limit still apply and the disk replaces
  the picture on stdout.
- Without either flag the existing primary path is a raw image.
  The runner never guesses disk formats.

The guest sees a large logical disk with a **bounded write budget**.
The runner allows 2,047 distinct 64 KiB pages, or 128 MiB minus 64 KiB,
plus a four-byte mapping per logical page. A 64 GiB disk needs 4 MiB
for that index. Filling the arena aborts the offending ATA command and
causes status 2 with no export. This profile supports sparse probes
and small workloads. A full OS installation can exceed its budget.

The saved state includes only complete primary sectors. It excludes
in-flight words, the secondary disk, VARS, CPU and RAM. Always use
a different output path. A successful export preserves the guest stop
status, including status 1 for a step limit or guest fault. Check the
stop reason and discard incomplete output on status 2.

## Reproduce a high-LBA write

Use the Alpine ISO, firmware pair and GRUB tool from the
[cold framebuffer guide](../../docs/reset-frame.md). The original
probe used this 137-byte configuration in `build/bridge.cfg` with LF
line endings and a final newline. `pci=nocrs` lets this kernel use the
legacy IDE ports even on firmware builds with missing ACPI bridge
windows.

```text
linux /boot/vmlinuz-virt console=ttyS0 earlyprintk=serial nokaslr noapic nosmp pci=nocrs rdinit=/bin/sh
initrd /boot/initramfs-virt
boot
```

```
omega build --build-dir build/reset apps/reset/build.omg
build/grub/grub_config "$ISO" < build/bridge.cfg > build/bridge.iso
build/reset/osemu_reset \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b cat /proc/partitions; if [ -b /dev/sda ]; then echo OSEMU-64 | $b dd of=/dev/sda bs=512 seek=134217727; $b sync; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C; fi; echo DONE' \
  --sparse-out=64 --cdrom build/bridge.iso "$VARS" \
  < "$CODE" > build/first.osad 2> build/first.log
build/reset/osemu_reset \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C' \
  --sparse=64 --cdrom build/bridge.iso "$VARS" build/first.osad \
  < "$CODE" > build/second.serial 2> build/second.log
```

The guest's `/dev/sda` is the emulated primary. OVMF reported
`LastBlock : 7FFFFFF` and Alpine reported 134,217,728 sectors. Look
for `4f 53 45 4d 55 2d 36 34 0a` at offset zero of the final sector.
Both boots returned to the shell prompt and showed those bytes. The
first run exported exactly one allocated page. Its 68,096-byte image
had SHA-256 `42dfbba57c9881caeb6330169a9f9d1ef118c2d7505f12f3c0183975dc678adf`.
An independent boot of the no-write smoke ROM re-exported the same
disk byte for byte.

## OSAD version 1

All numbers are little-endian. The 2,048-byte header and final
sector padding let the existing bounded image reader load the stream.

| Offset | Field |
| --- | --- |
| 0 | FNV-1a 64-bit checksum of bytes 8 through the end, including padding |
| 8 | Four ASCII bytes `OSAD` |
| 12 | Version 1 as u16 |
| 14 | Header length 2048 as u16 |
| 16 | Logical 512-byte sector count as u32 |
| 20 | Physical slot budget as u32 |
| 24 | Allocated page count as u32 |
| 28 | Page length 65536 as u32 |
| 32–2047 | Zero |

Each record contains a u64 logical page number followed by exactly
65,536 payload bytes. Records are strictly ascending. Allocated pages
of zeros are retained so a restore has the same remaining capacity.
Any bytes beyond the last sector of a partial page must be zero. Pad
the complete file with zero bytes to the next 512-byte boundary.

The [codec](stream.omg) validates header, geometry, capacity, length,
ordering, padding and checksum before it initializes the target. FNV
detects accidental corruption and provides no authenticity guarantee.
The format contains no host addresses. Use `measure` for the exact
output size, `save` to encode, `inspect` to validate and `restore` to
rebuild a fresh controller on a caller-owned arena.

```
omega build --compare-tests devices/ata/build.omg
omega build --compare-tests devices/ide/build.omg
omega build --compare-tests devices/ata_stream/build.omg
omega build --compare-tests apps/reset/scanout/build.omg
```
