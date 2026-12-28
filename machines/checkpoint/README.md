# RAM-backed PC checkpoints

Use `checkpoint.omg` at a `pc.step` boundary with a single contiguous
RAM bank. The caller owns the buffers. No host handles or pointers are
serialized.

1. Call `measure(@ram)` while paused. Zero indicates an unsupported bank.
2. Allocate exactly that many bytes. Call
   `save(@board, @ram, step, @mutable output[..])`. Keep the result only
   when it returns `Status::Ok`.
3. Initialize a receiving PC with the same CPU profile and RAM geometry.
   Call `restore(@mutable board, @mutable ram, @input[..])`. On success
   use the returned step to resume external input scheduling. On failure
   both board and RAM are unchanged.

The caller must also retain any host-side state, including queued inputs
and output positions. Only the direct-entry and direct Linux RAM boards
are covered. Do not use this to resume a separate EFI service adapter,
disk controller or a reset-mode CPU.

## Version 1

All header fields are little-endian 64-bit values. The checksum is FNV-1a
over every byte after the first eight. It detects accidental corruption
and provides no authentication.

| Byte offset | Field |
| --- | --- |
| 0 | Checksum |
| 8 | Four bytes `OSCP`, 16-bit version 1, 16-bit header length 64 |
| 16 | Physical RAM base |
| 24 | RAM length in bytes, a positive multiple of 4096 up to 4 GiB |
| 32 | Caller-supplied step number |
| 40 | Active clock phase from 0 through 63 |
| 48 | Silicon x86 record length |
| 56 | [Port and PCI record](../../devices/CHECKPOINT.md) length |
| 64 | CPU record, device record and sparse RAM records in order |

Each RAM record contains an eight-byte bank-relative offset followed by
4096 bytes. Offsets must be aligned, strictly increasing and in bounds.
Only nonzero pages are stored. Restore clears all omitted pages.

## Optical checkpoints

[OSCD v1](optical.omg) wraps one OSCP with the
[PIIX optical controller](../../devices/ide/optical_state.omg). Its
primary ATA channel has no disk. The read-only ISO stays external.
This supports [direct Casper entry](../../docs/ubuntu-iso.md#resume-a-live-boot).
Cold OVMF, SATA and writable primary disks have additional machine state
outside this format.
For byte-identical replay, pin the runner as well as the disc. The
format stores guest state and leaves subsequent instruction and device
behavior to the running build. See the [two Ubuntu comparisons](../../docs/ubuntu-iso.md#resume-a-live-boot).

| Byte offset | Little-endian field |
| --- | --- |
| 0 | FNV-1a over the remainder of this file |
| 8 | Four bytes `OSCD`, 16-bit version 1 and 16-bit header length 64 |
| 16 | Optical controller record length, 176 bytes |
| 24 | Inner OSCP length |
| 32 | ISO size in bytes |
| 40 | FNV-1a of all ISO bytes |
| 48 | Last five COM1 output bytes, most recent in the low byte |
| 56 | Reserved zero |
| 64 | Optical controller state |
| 240 | OSCP, including the absolute step number |

Restore checks the media identity and controller before committing the
PC state. An invalid inner OSCP restores the previous task file. Checksums
detect accidental changes. Only load trusted snapshots. As with guest
RAM, treat these files as private.

The CLI test saved a direct Alpine kernel with a CD after one attempt.
Resuming to attempt 20,000 produced a byte-identical OSCD to executing
20,000 attempts without interruption. Swapping the disc for a same-size
copy with different GRUB contents produced status 2 and zero output.

## Direct Linux time

The RAM, PIIX, VirtIO and SATA execution paths count one timestamp tick
per attempt. An interrupt and a single REP element each cost one tick.
Completing a port input costs no extra tick. A halted i440FX guest skips
to the next requested PIT edge, counting the remaining fraction of its
first PIT clock. This uses the same 64 ticks per PIT clock as the
[cold PC](../../devices/fw_cfg/#virtual-clocks-on-the-cold-pc).

OSCP stores the phase and the CPU record separately. The latter keeps
the offset from retired instructions to timestamp ticks at word 127.
Older version 1 images restore a zero offset and continue from their
original timestamp. Resume preserves the saved guest clock even when
the caller's step number differs. The same rule applies inside the
[VirtIO disk checkpoint](../virtio_checkpoint/).

To check a resumed clock on Alpine, save the root prompt from the
[direct Linux runner](../../README.md#enter-a-linux-x86-64-bzimage).

```
build/linux-app/osemu_linux --save-shell initramfs-virt < vmlinuz-virt > build/shell.oscp
build/linux-app/osemu_linux \
  '--load-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b cat /sys/devices/system/clocksource/clocksource0/current_clocksource; $b cat /proc/uptime; $b sleep 1; $b cat /proc/uptime; echo OSEMU-$((11*11)); $b uname -a' \
  < build/shell.oscp
```

Two fresh processes loading the same Alpine 3.22.2 image printed identical
serial output. The selected clocksource was `tsc`. Uptime advanced from
11.52 to 12.56 seconds and idle time advanced from 0.00 to 0.99 seconds.
Two restores of a separate VirtIO snapshot read the saved marker from
sector 57, each advancing from 12.13 to 13.16 seconds. An earlier
Alpine OSCP and Ubuntu 24.04.4 OSVB with zero timestamp offsets also
resumed to working shells.

## Tests

The tests resume across a UART read with a pending clock edge, compare
the next transmission and full recaptured bytes, acknowledge a restored
interrupt and reject damaged records even after recomputing the outer
checksum. A second test pauses inside REP STOSB, resumes with different
slice sizes and compares both the RDTSC result and the full checkpoint.
