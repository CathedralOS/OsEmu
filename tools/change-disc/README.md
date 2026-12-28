# Change an optical disc in a stopped PC

`change_disc` reads a cold [OSFC checkpoint](../../machines/cold_checkpoint/)
on stdin. It writes a new checkpoint to stdout and diagnostics to
stderr. It supports a PIIX secondary ATAPI drive and AHCI port 1.
Pause at a guest prompt or another point where optical I/O is idle.
Unmount the guest filesystem first. The tool respects the guest's
PREVENT MEDIUM REMOVAL lock.

```
omega build --compare-tests machines/cold_checkpoint/build.omg
omega build --build-dir build/change-disc tools/change-disc/build.omg
omega build --build-dir build/reset apps/reset/build.omg
build/change-disc/change_disc setup.iso drivers.iso <build/setup.osfc >build/drivers.osfc
build/reset/osemu_reset --ram=512 --load --cdrom drivers.iso <build/drivers.osfc
```

Use the original RAM size and CPU profile on resume. Choose distinct
input and output files. Shell redirection truncates an existing
destination before the tool starts. Keep the new image only on exit
status 0. Validation errors return 2 without writing a checkpoint.
An interrupted or failed host write can leave a partial file.

To open the tray without inserting another disc, use the eject form.
The existing disc remains in the open tray, so the same ISO is
required for resume. Guest START STOP UNIT can close the tray again.

```
build/change-disc/change_disc --eject setup.iso <build/setup.osfc >build/open.osfc
build/change-disc/change_disc setup.iso drivers.iso <build/open.osfc >build/inserted.osfc
```

## Use read-only mappings

Put `--map-iso` first to map both discs or to eject a mapped disc.
Each file can be up to 16 GiB. Use stable local files and keep them
unchanged for the whole command. External writes can affect a mapping
and truncating a mapped file can terminate the process. Fingerprinting
still reads each disc in full. Use the runner's `--map-iso` option
when the disc to resume exceeds 8 GiB.

```
build/change-disc/change_disc --map-iso setup.iso drivers.iso <build/setup.osfc >build/drivers.osfc
build/change-disc/change_disc --map-iso --eject drivers.iso <build/drivers.osfc >build/ejected.osfc
```

Mapped exchange and eject produced byte-identical results to the
copying mode with two 65 MiB Alpine discs. Changing from a
[16 GiB padded disc](../../docs/installer-menu.md#check-the-final-sector-above-8-gib)
back to the 65 MiB APIC disc caused one optical check condition.
Linux reported 133,120 sectors of 512 bytes after the first read,
then read the serial kernel command from optical block 8673.

## Change media with an external primary

For an [external disk checkpoint](../../devices/ata_stream/#save-a-sparse-disk-beside-a-checkpoint)
use `--load-osad=FILE` first. This form maps the optical files and
reads the supplied disk into a private arena. The same stability
requirements apply. Keep the original OSAD alongside the new OSFC.
There is no disk output and no change to the guest's write budget.

```
build/change-disc/change_disc --load-osad=build/disk.osad setup.iso drivers.iso \
  <build/setup.osfc >build/drivers.osfc
build/reset/osemu_reset --ram=512 --load --load-osad=build/disk.osad \
  --map-iso drivers.iso <build/drivers.osfc
```

In the Alpine AHCI test a 64 GiB primary held 56 allocated pages.
Both the packed and external forms changed optical discs, resumed for
12,000 steps and produced identical packed checkpoints. A different
OSAD with the same geometry and allocation count failed with status
2 and empty stdout. Omitting a required disk or adding one to a packed
checkpoint also failed.

## Behavior and limits

- The original disc must match both the stored length and fingerprint.
  The replacement can be shorter or longer. Each file must be regular,
  nonempty and contain whole 2,048-byte sectors. Copy mode allows
  up to 8 GiB per image.
- The tool checks the OSFC envelope, page streams and disk payload.
  It restores the primary disk in private scratch space, decodes the
  storage controllers and checks their canonical records. It refuses
  a locked tray, an unfinished packet or DMA transfer, an optical
  interrupt awaiting acknowledgement or an optical reset in progress.
- Insertion reports a polled new-media event and one UNIT ATTENTION
  (sense 06h, ASC 28h). A guest can retry the affected readiness check
  or read. Eject reports removal. No virtual time elapses.
- Only the fixed OSFC prefix changes. The original firmware, RAM,
  VRAM and writable disk payloads pass through byte for byte. Ordinary
  resume still validates the remaining machine state. A checksum
  protects against accidental changes. Use trusted checkpoints.
- The host holds the input checkpoint and both optical images plus
  scratch for the primary drive. A sparse primary reserves its table
  and full page budget in virtual memory. Large images can put the
  host under memory pressure. No guest RAM allocation is required.

For an embedded machine, call [`media.exchange`](../../machines/pc/media.omg)
at a stopped instruction boundary with a borrowed replacement slice,
or an empty slice for eject. The replacement must outlive the machine.
An offline client can use [`disc.prefix`](../../machines/cold_checkpoint/disc.omg)
and append the input bytes starting at `image.FIXED`. Supply a fresh
scratch slice of `image.topology(input).first.bytes` bytes. Leave the
input checkpoint and both discs unchanged for the entire operation.
For an external disk, call `disc.external` with a privately loaded
OSAD arena and its actual layout. The operation verifies the binding
against the checkpoint before publishing the new header.

## Linux check

Alpine 3.22.2 with Linux 6.12.51 booted under OVMF from a
[serial GRUB configuration](../../docs/reset-frame.md#boot-the-alpine-initramfs-on-the-serial-console).
The original and stock Alpine images were both 68,157,440 bytes.
Sector 8673 began with `linux /boot/` on the serial image and
`set timeout=1` on the stock image. The following read inside the
guest identified which one was attached.

```
/bin/busybox dd if=/dev/sr0 bs=2048 skip=8673 count=1 | /bin/busybox hexdump -C | /bin/busybox head -3
```

The AHCI MSI checkpoint resumed with the stock bytes, one optical
check condition during media change and a clean S5 shutdown. A PIIX
DMA checkpoint with a sparse 256 GiB primary also resumed after
eject and insertion, read the stock bytes and powered off with zero
DMA errors. Both OSFC suffixes matched the originals. Repeating the
AHCI exchange produced byte-identical output.

Mounting the ISO read-only under Linux locked the tray. Changing
that checkpoint failed with status 2 and empty stdout. The same
happened for an incorrect same-size original, a truncated checkpoint
and a misaligned replacement. Normal resume rejected the old ISO
after a successful exchange. Windows setup remains untested.
