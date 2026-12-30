# Sparse primary ATA disks

The reset runner can present a blank 1–2,047 GiB primary disk
with a separately bounded write budget. Use `--sparse=GIB[,MIB]` or
`--sparse-out=GIB[,MIB]` after any RAM, frame or shell option, before
`--cdrom` or `--secondary`. A final path after VARS supplies a
previously exported OSAD image. Omit it for a blank disk. The size
must match on every load. At 128 GiB and above the PIIX drive
advertises [LBA48](../ata/#extended-addressing). AHCI already supports
extended addressing at every disk size.

- `--sparse=GIB[,MIB]` keeps the primary private for the duration of the run.
  Add `--disk-out=NEW.osad` immediately after this option to save it
  while leaving stdout available for frames, serial or raw VARS.
- `--sparse-out=GIB[,MIB]` writes one complete OSAD image to stdout. Serial
  output and diagnostics go to stderr. If `--frame=STEPS,EVENT...`
  is present, the schedule and limit still apply and the disk replaces
  the picture on stdout.
- Without either flag the existing primary path is a raw image.
  The runner never guesses disk formats.

The optional second number sets how many MiB of distinct 64 KiB pages
the guest may write. Its range is 1–65,536 MiB, capped by the logical
disk size. Each MiB buys 16 pages. Omit it for the original limit of
2,047 pages, or 128 MiB minus 64 KiB. Filling the arena aborts the
offending ATA command and causes status 2 with no export.

For example, `--sparse-out=64,4096` presents 64 GiB and permits up to
4 GiB of allocated pages. Restoring a smaller-budget disk with this
flag expands its budget. A saved budget larger than the requested
limit fails before reserving the arena, even if most pages are empty.
With the second number omitted the runner preserves an imported
budget up to the original limit.

**Host memory pressure is real.** The runner reserves the chosen
budget plus four bytes per logical page (4 MiB for a 64 GiB disk,
just under 128 MiB at the largest size)
and 16 bytes of private bookkeeping. On macOS, host pages become
resident as they are touched. Other hosts may charge the whole
reservation immediately. Importing or writing many pages can exhaust
host RAM and swap, particularly alongside guest RAM and the private
copy of an optical image. Choose a budget your host can sustain.
Output can reach 68,727,867,392 bytes at the largest budget.

The saved state includes only complete primary sectors. It excludes
in-flight words, the secondary disk, VARS, CPU and RAM. Always use
a different output path. A successful export preserves the guest stop
status, including status 1 for a step limit or guest fault. Check the
stop reason and discard incomplete output on status 2.
To preserve the firmware store too, combine `--vars-out=NEW.fd` with
`--sparse-out` as in the [two-boot example](../../firmware/flash/#save-variables-with-a-disk).
Use [osad-raw](../../tools/osad-raw/) to exchange disks with QEMU.

## Save a sparse disk beside a checkpoint

By default a checkpoint packs disk pages into the 8 GiB OSFC file.
To keep those pages outside it, put `--save-osad=NEW.osad` immediately
after `--sparse` on a cold boot with a checkpoint action. Redirect
stdout to a new OSFC. Keep both files together and check for status 0.
The named destination must be new. An interrupted save can leave
incomplete files. Shell redirection can overwrite an existing checkpoint.

On resume give `--load-osad=ORIGINAL.osad` after the run options and
before any CD. The runner takes geometry and budget from the disk,
checks it against the saved state and keeps edits private. Add
`--save-osad=NEW.osad` immediately after the input disk to save a new
pair. Omitting the output disk on a checkpoint action repacks the
primary into the OSFC if it fits. A packed input cannot take a
replacement disk. The [desktop](../../apps/desktop/#keep-a-sparse-primary-disk-outside-the-checkpoint)
reads and writes the same pairs.

These commands use the [APIC Alpine disc](../fw_cfg/#check-the-pci-interrupt-route-under-linux)
and a blank 64 GiB guest disk with a 16 GiB allocation budget.
They write only two pages. Choose a smaller budget for a smaller host.

```
build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --ahci-cd-msi --smp=2 --steps=8000000000 \
  '--save-shell=b=/bin/busybox; $b mkdir -p /proc /sys /dev; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; echo EXTERNAL-$((6*7)) | $b dd of=/dev/sda bs=512 seek=134217727; $b sync' \
  --sparse=64,16384 --save-osad=build/disk.osad --cdrom build/apic.iso "$VARS" \
  < "$CODE" > build/disk.osfc 2> build/disk.log
build/reset/osemu_reset --ram=4096 --load --steps=300000000 \
  '--save-shell=echo 3 >/proc/sys/vm/drop_caches; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C; echo MORE-$((7*7)) | $b dd of=/dev/sda bs=512 seek=1; $b sync' \
  --load-osad=build/disk.osad --save-osad=build/more.osad --cdrom build/apic.iso \
  < build/disk.osfc > build/more.osfc 2> build/more.log
build/reset/osemu_reset --ram=4096 --load --steps=300000000 \
  '--shell=echo 3 >/proc/sys/vm/drop_caches; $b dd if=/dev/sda bs=512 skip=1 count=1 | $b hexdump -C' \
  --load-osad=build/more.osad --cdrom build/apic.iso < build/more.osfc
```

After dropping the guest page cache Alpine read `EXTERNAL-42` from
the last sector on the first restore and `MORE-49` from sector 1 on
the second. Resuming the second pair for 10,000 steps in the desktop
and reset runner produced byte-identical OSFC and OSAD outputs.

## Export a resumed disk for a cold boot

Use `--disk-out=NEW.osad` after `--sparse=GIB,MIB` for a packed OSFC
or after `--load-osad=ORIGINAL.osad` for a detached one. This saves the
updated primary without writing another RAM image. Use `--vars-out`
before `--load` to collect the updated UEFI store on stdout. With this
flag the serial transcript and diagnostics share stderr. Give each
output a new path.

```
build/reset/osemu_reset --ram=4096 --vars-out --load --steps=300000000 \
  '--shell=sync' --load-osad=build/more.osad --disk-out=build/synced.osad \
  --map-iso build/apic.iso < build/more.osfc > build/synced.fd 2> build/synced.log
```

Wait for the process to finish and check its status. Status 1 can
still export a disk stopped mid-write at the instruction budget.
For an installed system, wait for the guest to finish flushing its
filesystems before using the disk. Choose `--save-osad` and a checkpoint
action instead if the next run should resume the guest in place.

On a packed Alpine checkpoint with an AHCI primary, the guest wrote
`RESUMED-121` at sector 134,217,727 and synced. The exported OSAD
contained the marker and the 528 KiB VARS matched the input store.
The two-core ROM test below also produced identical disk and VARS
bytes from the packed and external forms. The runner refused an
existing destination, mismatched geometry and a simultaneous
checkpoint and disk-only export.

### Keep the disk when an installer powers off

Use `--save-until=STEPS` with `--save-osad=NEW.osad` when the
guest may shut down during a checkpoint interval. It accepts the
same scheduled inputs as `--save-at`. Use fresh output names and
check the exit status before using either file.

* On success with a nonempty OSFC, resume from that OSFC and its
  matching OSAD. Execution reached the requested step budget.
* On success with empty stdout, the guest powered off through ACPI
  at or before the boundary. Only the primary disk was exported.
  Boot it from reset. Check the installed guest separately, since
  a power-off event by itself cannot confirm installation success.
* For a strict checkpoint, keep using `--save-at`. Early power-off
  fails that request and does not publish a detached disk.

Exercise the boundary with the [persistence ROM](../../apps/desktop/#check-persistence-across-two-firmware-boots).

```sh
omega run tools/smoke-rom/build.omg -- --persist > build/persist.rom
R=build/reset/osemu_reset
"$R" --ram=64 --sparse=1,4 --disk-out=build/direct.osad \
  < build/persist.rom > build/direct.serial
"$R" --ram=64 --save-until=15974 --sparse=1,4 --save-osad=build/cut.osad \
  < build/persist.rom > build/cut.osfc
test -s build/cut.osfc
"$R" --ram=64 --load --save-until=1 --load-osad=build/cut.osad \
  --save-osad=build/end.osad --map-osfc=build/cut.osfc > build/end.osfc
test ! -s build/end.osfc
cmp build/direct.osad build/end.osad
```

The Linux x86-64 runner matched the direct disk at limits 15,975
and 25,000 and after a one-step restore through stdin or mapping.
The cut at 15,974 matched `--save-at` byte for byte on both outputs,
as did `10000,5000:serial:71`. All four power-offs reported 1,640
retired instructions. A refused input, an early strict stop, a missing
or existing destination, `--disk-out`, a malformed count, a late event
and a conflicting `--steps` each returned 2 with no new disk or OSFC.

## Increase the write budget of a saved disk

When loading a packed OSFC, use `--sparse=GIB,MIB` after the run
options to reserve more space for an existing sparse primary. Both
numbers are required. Keep the logical size unchanged and specify at
least the old allocation budget. The runner validates and restores
the original disk and controller before enabling the additional slots.
No guest partition or filesystem needs resizing. Add `--save-osad`
to split a packed input into a new pair.

For example, resume a 64 GiB installer disk with a 16 GiB write budget.
Use the saved RAM size and original disc. The one step advances the
guest before saving. Wait for successful completion before opening
the output disk. Its export follows the OSFC write.

```
build/reset/osemu_reset --ram=4096 --load --save-at=1 \
  --sparse=64,16384 --save-osad=build/larger.osad --cdrom "$ISO" \
  < build/menu.osfc > build/larger.osfc 2> build/larger.log
```

Detached inputs still require the exact original OSAD. If the packed
state fits in 8 GiB, repack first by saving without `--save-osad`.
In the Alpine example above, repacking and increasing the budget to
32 GiB preserved the `MORE-49` sector after dropping caches. On the
two-core `--ipi-tick` ROM, growing a 1 GiB primary from a 1 MiB to a
256 MiB budget at step 30,000 produced the same pair at step 47,001
as booting with that larger budget. Shrinking or changing the geometry
returned 2 with empty stdout.

## Capture the installer display and both writable images

Use the [Alpine menu ISO](../../docs/reset-frame.md) as `$MENU` and
the first disk from the two-boot example. Give all three outputs new
paths. The runner refuses existing named destinations and creates
each exclusively. Shell redirection of stdout remains the caller's
responsibility. The outputs are separate writes. Discard all on status 2.

```
build/reset/osemu_reset --vars-out=build/menu.fd \
  '--frame=1300000000+1650000000,1300000000:key:90:0:1,1304000000:key:90:0:0' \
  --sparse=64,256 --disk-out=build/menu.osad --cdrom "$MENU" \
  "$VARS" build/a.osad < "$CODE" > build/menu.ppm 2> build/menu.log
cmp build/a.osad build/menu.osad
```

This run stopped at the requested limit with status 1. The two PPM
images occupied 6,144,032 bytes and matched the disc-only run. The
68,096-byte OSAD disk retained its last-sector marker. The new VARS
file contained 540,672 bytes.

## Test a large round trip

The optional [smoke ROM](../../tools/smoke-rom/) mode `--ata-bulk`
writes a sector in each of 2,049 pages using synchronous PIO, then
flushes the disk. Only run it inside OsEmu with a disposable disk.
The ordinary smoke ROM does no disk I/O. Use a firmware VARS template
as `$VARS` for the import step.

```
omega build --build-dir build/reset apps/reset/build.omg
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --ata-bulk > build/bulk.rom
omega run --target windows_x86_64 tools/smoke-rom/build.omg > build/smoke.rom
build/reset/osemu_reset --sparse-out=64,256 < build/bulk.rom > build/bulk.osad
build/reset/osemu_reset --sparse-out=64,256 "$VARS" build/bulk.osad \
  < build/smoke.rom > build/reloaded.osad
cmp build/bulk.osad build/reloaded.osad
```

Both outputs measured 134,302,208 bytes. SHA-256 was
`7efd28b9f2c6e7dac6f486218ee4602b68c90db28a5cb7131c197708f2ff4dd4`.
Repeating the bulk write with `--sparse-out=64` exhausted the default
2,047 slots, returned status 2 and wrote zero bytes to stdout.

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
disk byte for byte. Repeating the second Alpine boot with
`--sparse=64,4096` preserved the marker and reported 65,536 slots
with one page allocated.

## Cross the 28-bit boundary

Use [the APIC-enabled Alpine ISO](../fw_cfg/#check-the-pci-interrupt-route-under-linux)
as `build/apic.iso`. A blank 256 GiB disk has a 16 MiB page index.
Allow 4 MiB for written pages. Write the last sector, drop the guest
page cache and check that stripping the top address bit would select
a different, still empty sector.

```
build/reset/osemu_reset --ram=512 \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b cat /sys/block/sda/size; if [ -b /dev/sda ]; then echo LBA-$((6*8)) | $b dd of=/dev/sda bs=512 seek=536870911; $b sync; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/sda bs=512 skip=536870911 count=1 | $b hexdump -C; $b dd if=/dev/sda bs=512 skip=268435455 count=1 | $b hexdump -C; fi; $b poweroff -fn' \
  --sparse-out=256,4 --cdrom build/apic.iso "$VARS" \
  < "$CODE" > build/piix.osad 2> build/piix.log
build/reset/osemu_reset --ram=512 --ahci-cd-msi \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b cat /sys/block/sda/size; if [ -b /dev/sda ]; then $b dd if=/dev/sda bs=512 skip=536870911 count=1 | $b hexdump -C; fi; $b poweroff -fn' \
  --sparse-out=256,4 --cdrom build/apic.iso "$VARS" build/piix.osad \
  < "$CODE" > build/sata.osad 2> build/sata.log
cmp build/piix.osad build/sata.osad
```

OVMF saw `LastBlock : 1FFFFFFF`. Linux reported ATA-6, LBA48 and
536,870,912 sectors through PIIX. The first read returned `LBA-48` and
LF. The second read returned only zeroes. The AHCI boot read the same
marker with six successful disk commands and zero errors. Both exports
were 68,096 bytes with SHA-256
`31928c2036635428ef1a5ade797d23029ee932a7e4bf81ecae3da62468c67061`.
The [raw converter](../../tools/osad-raw/) also reproduced this image
byte for byte through a 274,877,906,944-byte sparse raw file at
`--from-raw=4`.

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

The [whole-image codec](stream.omg) supports the original 2,047-slot
limit. Use `measure` for the exact output size, `save` to encode,
`inspect` to validate and `restore` to rebuild a fresh controller.
The [paged codec](paged.omg) supports 1,048,576 slots. Both use the
same bytes on disk and check geometry, capacity, length, ordering,
padding and checksum. FNV detects accidental corruption and provides
no authenticity guarantee. The format contains no host addresses.

The [reset loader](../../apps/reset/primary.omg) reads a regular file's
header and checks geometry and file length before reserving space.
It stages one 65,544-byte record at a time into a private zeroed
arena. A failed check discards the arena before the guest starts.
The [exporter](../../apps/reset/disk.omg) hashes the committed pages
in logical order, then emits the header and those same borrowed pages.
It uses a 128 KiB slot bitmap to detect duplicate mappings. Neither
operation requires a second complete copy of the disk.

```
omega build --compare-tests devices/ata/build.omg
omega build --compare-tests devices/ide/build.omg
omega build --compare-tests devices/ata_stream/build.omg
omega build --compare-tests apps/reset/scanout/build.omg
```
