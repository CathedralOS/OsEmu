# Direct Linux checkpoints with VirtIO storage

`osemu_virtio_checkpoint` captures one [legacy virtio-blk drive](../../devices/virtio_blk/)
together with the [RAM-backed PC](../checkpoint/). It includes every disk
sector, even for read-only media, so the source image is unnecessary on
resume. Private guest writes never go back to the original host file.
The format is separate from OSCP and uses OSCP internally.

## Linux runner

Build the runner from the OsEmu checkout. The examples use the
[Alpine netboot pair and generated root disk](../../tools/rootfs/).
Use fresh output paths. Redirection truncates existing files before the
runner starts. Keep a capture only when the process exits successfully.

```
omega build --build-dir build/linux-app apps/linux/build.omg
build/linux-app/osemu_linux '--save-root-shell=cat /etc/alpine-release' build/linux/initramfs-virt build/rootfs/alpine.squashfs < build/linux/vmlinuz-virt > build/root.osvb
build/linux-app/osemu_linux '--load-virtio-shell=grep /dev/vda /proc/mounts' < build/root.osvb
```

`--save-root-shell=COMMAND` waits for Alpine's normal initramfs to mount
the read-only SquashFS root before starting the shell. To start in the
initramfs with a private writable drive instead, use
`--save-virtio-shell=COMMAND`. The guest must load any required drivers.

```
build/linux-app/osemu_linux '--save-virtio-shell=/bin/busybox uname -r' build/linux/initramfs-virt build/rootfs/alpine.squashfs < build/linux/vmlinuz-virt > build/drive.osvb
build/linux-app/osemu_linux '--load-virtio-shell=/bin/busybox uname -m' < build/drive.osvb
```

Both save modes send a nonempty command at the first matching shell
prompt and save at the next prompt. The prompt indicates the command
returned, without checking its exit status. Guest serial output and
diagnostics go to stderr. Only the binary checkpoint goes to stdout.
The runner accepts an initramfs and one sector-aligned disk from 2 KiB
through 128 MiB.

`--load-virtio-shell=COMMAND` takes only the capture on stdin. The runner
restores the disk's original mode, sends the new command and writes serial
output to stdout until the prompt returns. Each invocation starts from
the same saved state. Disk changes belong to that process's private copy.

The existing `--save-shell` mode captures at the first prompt before
input, with no attached storage. Use `--load-shell=COMMAND` for those
OSCP images. The runner rejects mismatched formats.

## Caller contract

Pause at a `virtio.step` boundary. The device handles notifications
synchronously, so each request is either waiting in guest RAM or already
completed. Keep the PC, drive and RAM unchanged until the save finishes.

1. Call `measure(@ram, @drive)` for the exact size. Zero means unsupported
   memory, controller or media. Allocate an independent output buffer.
2. Call `save(@board, @ram, @drive, step, @mutable output[..])`.
   Keep only `Status::Ok` output.
3. To receive an image, `limit(ram_size)` gives the maximum input length for
   a supported RAM size. Call `inspect(@input[..])`. On `Status::Ok` use
   `ram_bytes`, `media_bytes` and `read_only` to provision the receiver.
   This validates the envelope and leaves full PC validation to restore.
4. Initialize a compatible PC profile and zero-based RAM. Attach a drive
   with a separate private buffer of exactly `media_bytes` and the recorded
   read-only mode. Call
   `restore(@mutable board, @mutable ram, @mutable drive, @input[..])`.
   On success, resume at the returned `step`. On failure, all three
   destinations remain unchanged. A `Machine` error has an additional
   `machine_status` from the embedded OSCP decoder.

RAM must satisfy the OSCP limits. The disk must have 1 to 262,144 whole
512-byte sectors (at most 128 MiB). This package has no host services.
External command cursors and serial output positions remain with the
caller. Treat snapshots as private guest memory and disk contents.

## OSVB version 1

All fields are little-endian. The 64-byte header precedes the raw disk,
then the complete OSCP record. No padding or optional records are allowed.

| Offset | Bytes | Value |
| --- | --- | --- |
| 0 | 8 | FNV-1a checksum |
| 8 | 4 | ASCII `OSVB` |
| 12 | 2 | Version 1 |
| 14 | 2 | Header size 64 |
| 16 | 8 | OSCP record size |
| 24 | 8 | Raw disk length |
| 32 | 4 | PCI command register |
| 36 | 4 | I/O BAR |
| 40 | 4 | Negotiated guest features |
| 44 | 4 | Queue page frame number |
| 48 | 2 | Queue selector |
| 50 | 2 | Next available descriptor sequence |
| 52 | 1 | PCI interrupt line register |
| 53 | 1 | Device status |
| 54 | 1 | Pending ISR bits |
| 55 | 1 | Bit 0 read-only, bit 1 broken queue, bit 2 wide I/O BAR, remaining bits zero |
| 56 | 8 | Guest RAM length |

The checksum covers the bytes from offset 8 through the disk and the
first eight bytes of OSCP. Those eight bytes are OSCP's own checksum over
its remaining contents. This detects accidental damage and mismatched
record pairs. It provides no authentication.

The decoder checks guest-writable register masks, queue activation and
the RAM limits for an operational ring. A broken ring can contain an
out-of-range page frame after a failed guest setup. It stays inactive
until reset. Interrupt state lives in the drive's ISR and in the PC's PIC.
The actual descriptors, available and used rings remain in guest RAM.

Byte 55 is byte 23 of the same transport record used by
[OSFC](../cold_checkpoint/). New writable disks use a 128-byte BAR and
can negotiate [DISCARD and WRITE_ZEROES](../../devices/virtio_blk/#discard-and-write-zeroes).
Earlier images and read-only disks have bit 2 clear. They keep a
64-byte BAR with the original feature mask, even after a device reset.

## Verification

Run `omega build --compare-tests machines/virtio_checkpoint/build.omg`.
Tests cover a queued sector write, a pending interrupt through save and
restore, byte-identical recapture, acknowledge and readback on the next
ring slot, a broken read-only drive, malformed metadata and atomic
rejection of damaged disk and PC records.

The Linux runner booted the [Alpine 3.22.2 netboot pair](../../tools/rootfs/)
to its initramfs shell with a writable in-memory copy of the 8,355,840-byte
disk. The guest loaded virtio_blk, wrote a marker to the first sector,
synced and dropped page caches. At step `0x6161e6f1` the snapshot occupied
115,341,776 bytes. A fresh process restored the marker and read disk
statistics. A second restore wrote and read a different marker. A third
restore reproduced the first serial stream byte for byte. The host source
image still compared equal to the original. A separate `--save-shell`
run reproduced the earlier 106,813,504-byte RAM-only snapshot exactly.

With `--save-root-shell=cat /etc/alpine-release`, the same guest mounted
its read-only root and saved 117,270,656 bytes at step `0x983328eb`.
Two independent restores reported Alpine 3.22.2, a read-only SquashFS
mount at `/` on `/dev/vda` and `1` in `/sys/block/vda/ro`. The serial
streams compared equal.
