# Checkpoint an x86 firmware boot

The Omega reset and desktop runners can save one or two CPUs from the
first step of firmware through the running OS. OSFC v1 supports 64 through
16384 MiB of RAM, the reset runner's 16 MiB VGA card, PIIX and AHCI
including MSI, raw disks and sparse primary storage. Legacy VirtIO
block and [NVMe](../../devices/nvme/) support a raw or sparse
primary and both RAM banks. The
[isolated Ethernet lab](../../docs/net.md#cold-boot-with-a-disk-and-network)
adds an independent VirtIO or [Intel 82540EM](../../devices/e1000/) network adapter. Use the same
OsEmu and Silicon builds when comparing runs.
The guest sees no special save or resume instructions.

Before handoff to the long-mode core, the embedded Silicon processor
record uses version 2. It preserves the segment bases, CS limit, operand
and stack widths, null segments and bootstrap EFER. A new PC reports
the local APIC from reset. Earlier startup images that had it disabled
keep that setting until the long-mode handoff. Restore starts with
an empty instruction cache. A loader expecting a long-mode CPU rejects
this record. After handoff the CPU record uses version 1 as before.
See the [SeaBIOS comparison](../../docs/seabios.md#resume-before-long-mode).

Bit 0 of header byte 91 enables the optional
[WAET](../../devices/fw_cfg/#describe-the-windows-pm-timer). Restore
rebuilds the matching firmware files before checking the saved cursor.
This adds no payload. Guest reset preserves the setting.

The [two-core profile](../../docs/smp.md#resume-both-processors)
uses bit 1 of header byte 91. Zero preserves the original layout.
Setting bit 1 adds a 2,224-byte record after the optional input payload and before
RAM. It contains the AP step count, next turn, current APIC owner,
remaining quantum, AP CPU record and inactive local APIC. The primary
interrupt record contains the active local APIC and shared I/O APIC.
Both processor clocks must match the board clock. Each processor uses
its own version 1 or 2 record. An AP waiting for SIPI uses version 2,
with bit 2 of word 134 set. HLT is a separate CPU flag. A pending
INIT or SIPI must be delivered before saving.
Restore the pair together on a fresh board. Single-CPU loaders reject
this extension. Host input and presentation state remain external.

Bit 2 of byte 91 adds the [UHCI tablet](../../devices/uhci/)'s
80-byte device record after Ethernet and before any audio or CPU extension.
This preserves controller registers, USB frame phase, partially read
descriptors, the guest's configured device address and any pending
report. The frame list, transfer descriptors and queue heads live
in the RAM image. The loader checks the controller shape and state
before restoring RAM. A profile without UHCI adds zero bytes.

Bit 3 requires bit 2. It extends the USB device record by 128 bytes
for the optional boot keyboard on the second port. This includes the
second control transfer, protocol, LEDs, held and last-reported keys,
and up to 64 pending key transitions. The decoder replays those
transitions against the last report to check the held-key set before
accepting a record. A tablet-only board rejects a two-device image.

Bit 4 selects the optional [ACPI serial port table](../../devices/fw_cfg/#advertise-com1-for-serial-console-redirection).
Restore applies the setting before checking the fw_cfg cursor because
the table and linker streams are longer in this configuration. A guest
reboot preserves the setting and resets the cursor.

Bit 5 selects the [HPET namespace device](../../devices/fw_cfg/#cold-firmware-acpi).
The hardware timer is available in both layouts. Adding the device to
the DSDT increases the ACPI table file by 64 bytes. The flag also
selects the corresponding relocation and checksum records. Older
images keep the original firmware stream, even when saved during
a partial read or rebooted after restore.

Bit 6 adds a 224-byte audio record after USB and before the second
CPU or RAM. The first four bytes select [Intel HD Audio](../../devices/hda/)
(`OSHD`) or [Intel AC’97](../../devices/ac97/) (`OSAC`). It saves
ring pointers, codec controls, DMA progress, fractional clocks and
the output digest.
DMA-visible buffers stay in the guest RAM image. Restore checks the
controller shape and validates the record before applying it. The
firmware selector uses the longer ACPI file when this bit is set.
Profiles with no audio hardware retain their existing layout.

The checkpoint contains RAM, video memory, firmware CODE, writable VARS
and, by default, private copies of all attached hard disks.
The external primary option in the
[reset runner](../../devices/ata_stream/#save-a-sparse-disk-beside-a-checkpoint)
and [desktop](../../apps/desktop/#keep-a-sparse-primary-disk-outside-the-checkpoint)
sets bit 7 of byte 91. Only the 2,048-byte OSAD header of the primary
is stored in the disk payload. A secondary disk still follows inline.
The header records geometry, allocation and a checksum covering page
numbers, contents and padding. Restore streams the external file into
private pages and compares its canonical header before restoring RAM.
This saves space in the 8 GiB envelope and avoids an extra in-memory
copy of the OSAD stream. The disk still needs its own host memory
and storage. For [offline disc replacement](../../tools/change-disc/#change-media-with-an-external-primary)
provide the matching OSAD with `--load-osad`.
Keep it private. The ISO is external. Supply the same image at restore.
FNV-1a checksums detect accidental damage or mismatched media and provide
no authentication. Load only trusted files.
Use the [osfc tool](../../tools/osfc/) to inspect the saved CPU profile,
read the disk geometry or recover individual firmware and disk files.

## Reproduce

Use the [Alpine serial ISO](../../docs/reset-frame.md#boot-the-alpine-initramfs-on-the-serial-console)
with `noapic nosmp` removed as in the [I/O APIC lab](../../devices/fw_cfg/#check-the-pci-interrupt-route-under-linux).
Save it as `build/apic.iso`. These examples use the paired Homebrew
QEMU firmware images. Run from the OsEmu root.

```
omega build --compare-tests machines/cold_checkpoint/build.omg
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=512 --tsc-per-pit=128 --save-at=1050000003 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/boot.osfc 2>build/boot.log
build/reset/osemu_reset --ram=512 --load --save-at=50000008 --cdrom build/apic.iso <build/boot.osfc >build/next.osfc 2>build/next.log
build/reset/osemu_reset --ram=512 --load --steps=5000000000 '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; echo RESUME-$((7*6)); $b poweroff -fn' --cdrom build/apic.iso <build/next.osfc
```

`--save-at=N` counts **additional execution attempts** from the start
of this invocation. Repeated string operations may stop between elements.
The recorded step is cumulative. Use `--save-at` in place of `--steps`,
serial input or a frame schedule. It sends the binary image to stdout and
all guest text to stderr. Keep the image only for exit status zero.
A stop before the requested step returns status 2.

### Observe a long boot

Place `--progress` after the load, date, reboot or CPU count options,
before `--steps` or a capture action. The default interval is 100
million attempts. Use `--progress=N` for a power of ten from one
million through ten billion. The example below emits five reports.

```
build/reset/osemu_reset --ram=512 --load --progress=10000000 \
  --save-at=50000008 --cdrom build/apic.iso < build/boot.osfc \
  > build/observed.osfc 2> build/observed.log
cmp build/next.osfc build/observed.osfc
```

Each line on stderr shows the cumulative checkpoint step in hexadecimal,
the bootstrap address or long-mode RIP, CR3, clock and retirement count,
and the two AHCI command counts. Attached AHCI and NVMe controllers
also report cumulative read and write bytes. The SATA optical read
counter is separate. NVMe includes an issued command count. For sparse
disks `pages=USED/CAPACITY` shows the number of 64 KiB pages currently
allocated against the disk's write budget. Controller counts reset on
guest reboot while disk allocations survive. The sampling interval starts anew on
resume. The first sample is after one full interval. HALT can advance
the board clock by more than one tick per attempt. Register samples
describe activity but do not establish that a boot was successful.
Use a guest milestone to verify that. Keep reports private and use
separate stdout for a clean UART log when no capture is requested.

On a resumed 512 MiB Alpine shell, 25 one-million-step samples during
the [14-byte serial schedule](../../apps/desktop/#compare-a-scheduled-run)
left the complete checkpoint SHA-256 unchanged.

### Retry an unsupported instruction

Use `--steps=N --save-stop` to capture the first unsupported
instruction or the end of the budget, whichever comes first. An
unsupported instruction prints diagnostics to stderr, including
[the fetch window](../inspect/) even in firmware ROM. The saved step counts that attempt. RIP still
points to the instruction and the next attempt advances device clocks
as usual. Other early exits, including unhandled I/O and shutdown,
do not produce an image. Exit status zero means the checkpoint was
written. Check the log to distinguish the two save conditions.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --bad-rip > build/bad.rom
build/reset/osemu_reset --ram=3074 --save-stop < build/bad.rom > build/stop.osfc 2> build/stop.log
build/reset/osemu_reset --ram=3074 --load --steps=1 < build/stop.osfc
```

The 129,344-byte image at step 14,408 reproduced `0f ff c0` at RIP
0x200004, physical 0x100000004 with 45 retired instructions. The
unchanged CPU returned status 1 on retry. A separate run with
`--save-at=50000` returned 2 and wrote zero bytes. The working
`--bnd` fixture resumed from a 14,400-step budget and emitted `B`.

`--load` follows the RAM option and takes the checkpoint on stdin.
It restores the PIT ratio and clock phase. A programmed HPET adds 64
bytes between VARS and the RAM pages. The 16-bit length at header offset
100 is zero for reset state and for older images. The 16-bit length
at offset 102 is 24 for a VirtIO block adapter, 304 for NVMe with INTx
or MSI, 360 for NVMe with MSI-X and zero for PIIX or AHCI. The NVMe
record preserves BAR placement, interrupt state, admin requests and
queue cursors. The MSI-X extension retains all three table entries,
their masks and pending bits. Queue entries and PRP
lists travel with RAM. The disk stays in the first OSST media slot.
The caller can choose a fresh
`--shell`, `--dialog` or `--frame` plan. Host input schedules, partial
dialog matches and output destinations are outside the record. Time
offsets in a new plan are relative to the resume point.

The test above reached `RESUME-42` and powered off through ACPI S5
after 0x98bb0ee3 retired instructions. A separate `--load --frame=1`
from the first checkpoint produced a 1280×800 PPM. Restoring with
another Alpine ISO of the same length returned status 2.

For an independent comparison, start again at the reset vector.

```
build/reset/osemu_reset --ram=512 --tsc-per-pit=128 --save-at=1100000011 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/full.osfc 2>build/full.log
cmp build/full.osfc build/next.osfc
```

The two 86,223,208-byte images matched byte for byte. A second comparison
continued the resumed machine by 1,050,000,020 more steps into the
Linux kernel. Both runs at step 2,150,000,031 produced identical
141,208,600-byte images with SHA-256
`e75c03058dcd39561f375d39b65f81fee70b829655c2f43a4bad2066648c24ff`.
A separate 4 GiB
[high-memory ROM test](../../devices/fw_cfg/#high-memory) saved at step
38,119 with `--tsc-per-pit=1024`. Restoring its 133,448-byte checkpoint
emitted `B` and retired 0x4000037 instructions before the debug exit.

### Check offsets above 4 GiB

The 5 GiB ROM writes to physical 0x17ffffff8. The address packs to
0x13ffffff8 in the RAM allocation. Its final page record therefore
needs all 64 bits of the OSFC offset field.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --wide-cpu > build/wide.rom
build/reset/osemu_reset --ram=5120 --save-at=38119 < build/wide.rom > build/wide.osfc
build/reset/osemu_reset --ram=5120 --load < build/wide.osfc
```

The 133,448-byte image resumed to `B` and the debug exit after
0x4000037 retired instructions. QEMU with `-m 5120M` and the same
3 GiB low bank also emitted `B`. Saving scans the entire RAM bank.
The runner restores only populated pages into new zeroed RAM. On
macOS this restore peaked at 20,185,088 resident bytes. The **8 GiB
limit on serialized size** includes RAM, VRAM, flash and disk data.

## Resume with writable media

For a [Cathedral boot](../../docs/cathedral.md), keep the original raw
disk only on the first invocation.

```
build/reset/osemu_reset --save-at=700000023 /opt/homebrew/share/qemu/edk2-i386-vars.fd build/cathedral.raw </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/cat.osfc 2>build/cat.log
build/reset/osemu_reset --load <build/cat.osfc >build/cat.serial
```

The resumed PIIX run and an independent cold boot produced identical
serial output, passed all 27 Cathedral checks and exited at the same
retirement count of 0x3c1e672d.

For the [ext4 lab](../../devices/ahci/#exercise-trim-in-linux) use a
64 GiB sparse primary with a 256 MiB allocation budget. Reattach the
original ISO on resume. The image supplies the controller configuration,
MSI state and disk allocation budget.

```
build/reset/osemu_reset --ram=512 --ahci-cd-msi --save-at=2400000011 --sparse=64,256 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd build/ext4.osad </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/sata.osfc 2>build/sata.log
build/reset/osemu_reset --ram=512 --load '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b modprobe ext4; $b mkdir -p /mnt; if $b mount -t ext4 /dev/sda /mnt; then $b cat /mnt/controller /mnt/new; $b wc -c /mnt/padding; echo DISK-$((6*7)) >/mnt/resume; $b sync; $b cat /mnt/resume; $b umount /mnt; echo UNMOUNT-$?; fi; $b cat /proc/interrupts | $b grep ahci' --cdrom build/apic.iso <build/sata.osfc
```

The 152,293,000-byte image held 56 allocated disk pages. Alpine read
`FILE-72` and `QUEUE-32`, reported 3,145,728 bytes for the padding file,
wrote and read `DISK-42` and unmounted successfully. The guest and host
agreed on 61 MSI messages. The controller recorded no errors.

The complete OSFC file must fit in 8 GiB. A sparse disk can be much
larger because only allocated pages are included. Use a raw disk for
the optional secondary drive. A CD and secondary disk share one slot.
Omit independent `--disk-out` and `--vars-out` exports when saving.

## Stop on serial output

To continue from a prompt or menu that is already on screen, use
`--load` with `--send` or `--save-send`. The first line goes to COM1
immediately, followed by a carriage return. An empty line presses
Enter. The next line is a literal response to wait for. Optional
additional pairs continue the conversation. End with a nonempty
wait of up to 128 bytes. Choose a match that cannot occur in the
command echo. The save form captures the machine at the final match.

```
build/reset/osemu_reset --ram=512 --load --steps=20000000 \
  $'--save-send=echo $((6*7))\n~ # ' --cdrom build/apic.iso \
  <build/prompt.osfc >build/sent.osfc 2>build/sent.log
build/reset/osemu_reset --ram=512 --load --steps=20000000 \
  $'--send=echo $((9*9))\n81' --cdrom build/apic.iso <build/sent.osfc
```

From the Alpine initramfs prompt this printed `42` and the prompt in
the log. The second command printed `81` on stdout. A send without a
wait returned 2 with zero checkpoint bytes. Use the step schedule
for individual bytes without an automatic carriage return.

`--save-dialog` waits for the last match in an ordinary serial dialog.
`--save-shell` sends a command at the root prompt and saves when the
prompt returns. Both accept a preceding `--steps` budget. On a timeout,
shutdown or reset before the match the runner returns 2 without a
checkpoint. Redirect stdout to a new file and keep stderr as the log.

```
build/reset/osemu_reset --ram=512 --load --steps=800000000 '--save-dialog=~ # ' --cdrom build/apic.iso <build/sata.osfc >build/prompt.osfc 2>build/prompt.log
build/reset/osemu_reset --ram=512 --load '--save-shell=b=/bin/busybox; echo READY-$((7*6))' --cdrom build/apic.iso <build/prompt.osfc >build/ready.osfc 2>build/ready.log
build/reset/osemu_reset --ram=512 --load '--shell=$b echo NEXT-$((8*9))' --cdrom build/apic.iso <build/ready.osfc
```

The runner recognizes the saved UART tail, so a fresh shell command
starts immediately at an existing prompt. A new dialog waits for new
output. In the SATA lab the first command matched at step 0xa0417b60.
The image was identical to a separate `--save-at=288645973` run from
`sata.osfc`. A 200-step wait for `NEVER` returned 2 with empty stdout.

Repeating the ext4 lab above with `--save-shell` in place of `--shell`
saved the unmounted guest at step 0xb9901996. A new `--shell` reused
the guest variable `b`, mounted the filesystem and read `DISK-42` from
`/mnt/resume` without the original disk file.

## Select the CPU before boot

Choose the CPU profile at boot. Both PC runners read it from the
checkpoint on resume. An explicit v2 request must match the saved CPU.
Fresh `--cpu=x86-64-v2` boots also enable RDTSCP. This is an additional
CPU feature with its own saved flag. Older v2 checkpoints keep it off.
The two cores must agree on support, but each has a separate TSC_AUX
register. A board reset clears the registers and retains the feature.
The [inspection tool](../../tools/osfc/) prints `rdtscp=1` when enabled.

The two-core Alpine APIC boot with this profile reported `rdtscp` twice
in `/proc/cpuinfo`, selected the TSC clock source and returned to the
shell across a save at step `0x9de1dcf2`. A previous v2 SATA checkpoint
also resumed without gaining the new feature.

```
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --ahci-cd-msi --tsc-per-pit=1024 '--save-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b grep flags /proc/cpuinfo; echo V2-$((7*6))' --sparse=64,256 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd build/ext4.osad </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/v2.osfc 2>build/v2.log
build/reset/osemu_reset --ram=512 --load '--shell=$b uname -mr; echo NEXT-$((8*9))' --cdrom build/apic.iso <build/v2.osfc
```

Alpine reported `pni ssse3 cx16 sse4_1 sse4_2 popcnt lahf_lm` and
`V2-42`. It resumed at step 0xae6e39ad, printed `6.12.51-0-virt x86_64`
and `NEXT-72`. Requesting v2 for the default-profile SATA image was
rejected with status 2 before any disk commands.

## Split an input schedule across checkpoints

Append the same [PS/2 events](../../docs/reset-frame.md#send-ps2-input)
as in a frame run to a single `--save-at` boundary. The runner refuses
multiple frame times, events outside the interval and input rejected
by the guest controller. The next invocation starts with an empty host
schedule and the saved device FIFOs.

This comparison used a 4096 MiB Ubuntu Server 24.04.4 guest with the
v2 CPU, SATA MSI and a 64 GiB sparse disk. We saved `mouse.osfc` at
the serial match `as /devices/platform/i8042/serio1/input` during
initialization of the Explorer mouse. Supply the same ISO on each run.

```
build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --load '--save-at=22000000,10000000:wheel:-1:24,13000000:wheel:1:0' --cdrom system.iso <mouse.osfc >whole.osfc
build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --load '--save-at=10000001,10000000:wheel:-1:24' --cdrom system.iso <mouse.osfc >split.osfc
build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --load '--save-at=11999999,2999999:wheel:1:0' --cdrom system.iso <split.osfc >resume.osfc
cmp whole.osfc resume.osfc
```

The split came one step after the first event. Both runs reached step
0x1947ce19e with identical 462,336,336-byte images, SHA-256
`b1f106555ef9a694b5d80bd4efc7dc147253c7e047f3f152c7c2e4ec33334322`.
A separate Alpine guest without wheel negotiation rejected a scroll at
step zero, returned 2 and emitted no image.

## Cold VirtIO block

Use `--virtio-blk` after the optional RAM and CPU selections with a raw
primary disk of 4 or more sectors up to 128 MiB, or with
[`--sparse` storage](../../devices/ata_stream/). PCI slot 00:03.0
owns the disk and uses INTA on IRQ11. The PIIX primary appears empty.
PIIX can still host a secondary disk or the boot CD. The transport
supports queues and buffers above 4 GiB. Use `--load` without a
controller option to resume.

This example uses the same APIC Alpine ISO and QEMU firmware paths
as above. The smoke ROM serves as a disposable disk. The guest writes
only to its private copy. Keep the checkpoint to preserve that copy.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg > build/smoke.rom
build/reset/osemu_reset --ram=512 --virtio-blk \
  '--save-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_blk; $b cat /proc/partitions; if [ -b /dev/vda ]; then echo VIRTIO-$((7*6)) | $b dd of=/dev/vda bs=512 seek=23; $b sync; fi; $b cat /proc/interrupts' \
  --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd build/smoke.rom \
  </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/virtio.osfc 2>build/virtio-save.log
build/reset/osemu_reset --ram=512 --load \
  '--shell=b=/bin/busybox; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/vda bs=512 skip=23 count=1 | $b hexdump -C; $b cat /proc/interrupts; $b poweroff -fn' \
  --cdrom build/apic.iso <build/virtio.osfc >build/virtio.serial 2>build/virtio-resume.log
```

OVMF found PCI device `1af4:1001` and reported `VirtioBlkInit` with
128 blocks of 512 bytes. Alpine attached `vda` and saved at queue
sequence 3. A fresh process restored the transport, page tables, HPET
and private disk. The guest dropped its cache, read `VIRTIO-42` and
LF from sector 23, and powered off through ACPI S5. Queue sequence
and the guest's IRQ11 count both advanced from 3 to 4.

With `--ram=4096` on both invocations, Linux placed the queue at
physical page frame `0x100a80`, byte address `0x100a80000` above the
PCI hole. The 230,802,984-byte OSFC restored that exact queue, the
read still returned `VIRTIO-42`, and sequence and IRQ count again
advanced from 3 to 4 before ACPI shutdown.

### Reuse a sparse disk from PIIX

Start with the [256 GiB PIIX disk](../../devices/ata_stream/#cross-the-28-bit-boundary)
at `build/piix.osad`. The guest checks its last sector, writes a
different marker 128 GiB earlier and synchronizes before the checkpoint.

```
build/reset/osemu_reset --ram=4096 --virtio-blk \
  '--save-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_blk; $b cat /sys/block/vda/size; if [ -b /dev/vda ]; then $b dd if=/dev/vda bs=512 skip=536870911 count=1 | $b hexdump -C; echo SPARSE-$((7*6)) | $b dd of=/dev/vda bs=512 seek=268435455; $b sync; fi; $b cat /proc/interrupts' \
  --sparse=256,4 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd build/piix.osad \
  </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/sparse.osfc 2>build/sparse.log
build/reset/osemu_reset --ram=4096 --load \
  '--shell=b=/bin/busybox; echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/vda bs=512 skip=268435455 count=1 | $b hexdump -C; $b dd if=/dev/vda bs=512 skip=536870911 count=1 | $b hexdump -C; $b cat /proc/interrupts; $b poweroff -fn' \
  --cdrom build/apic.iso <build/sparse.osfc
```

OVMF and Alpine each found 536,870,912 sectors. Two of the 64 available
64 KiB slots were in use. The 230,760,272-byte checkpoint restored
queue PFN `0x101004`. After dropping caches, Alpine read `SPARSE-42` and
`LBA-48`, advanced both the queue sequence and IRQ11 count from 4 to 6
and powered off through ACPI.

To verify a complete guest reset, return to the first checkpoint.
The saved shell submits the reboot command, then the runner waits for
the next kernel's prompt before saving again.

```
build/reset/osemu_reset --ram=4096 --load --reboot --steps=6500000000 \
  '--save-shell=/bin/busybox reboot -fn' --cdrom build/apic.iso \
  <build/sparse.osfc >build/rebooted.osfc 2>build/rebooted.log
build/reset/osemu_reset --ram=4096 --load \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_blk; $b dd if=/dev/vda bs=512 skip=268435455 count=1 | $b hexdump -C; $b dd if=/dev/vda bs=512 skip=536870911 count=1 | $b hexdump -C; $b cat /proc/interrupts; $b poweroff -fn' \
  --cdrom build/apic.iso <build/rebooted.osfc
```

The second OVMF boot reached the Alpine shell with the queue disabled.
After restoring that 237,769,904-byte checkpoint, the new Linux
driver selected PFN `0x101a60` and read both markers before powering
off. These measurements used the original 64-byte VirtIO BAR.
[New adapters](../../devices/virtio_blk/#discard-and-write-zeroes)
have a 128-byte BAR. The runner also resumed the original checkpoint
after this change and read `SPARSE-42` with discard disabled.

## Record layout

Integers are little endian. The 128-byte header contains the checksum
over bytes 8 through EOF, magic and version, absolute step, backing
sizes, ISO fingerprint, RAM payload size, fw_cfg cursor, PIT state,
flash command, pending device synchronization and the disk payload
length at offset 112. The low 40 bits at offset 120 hold the last five
COM1 output bytes, newest byte first. Bytes 125 through 127 hold the
optional Ethernet record length. Zero selects no NIC and 56 selects
the original VirtIO layout. A length of 920 selects the Intel 82540EM
and includes three 64-bit counters followed by its 896-byte OSEN v1
controller record. Packet buffers remain in guest RAM. Records follow
in this order.

| Bytes | Contents |
| ---: | --- |
| 2048 | Silicon x86 processor and TLB |
| 688 | [Port devices and chipset](../../devices/CHECKPOINT.md) |
| 304 | Local APIC and I/O APIC including timer divider, pins and remote IRR |
| 1144 | VGA PCI, DISPI and legacy registers, latches and palette |
| 2048 | [OSST storage controllers](../../devices/storage_state/) |
| Variable | Firmware CODE, then VARS |
| 0 or 64 | [HPET](../../devices/hpet/checkpoint.omg) |
| 0, 24, 304 or 360 | [VirtIO PCI transport](../../devices/virtio_blk/state.omg) or [NVMe transport](../../devices/nvme/checkpoint.omg) |
| 0, 56 or 920 | [Isolated Ethernet](../pc/net_state.omg), PCI state, both queues and frame counters |
| Variable | Sparse RAM and VRAM page streams |
| Variable | Raw or OSAD primary followed by any raw secondary disk |

The synchronous peer drains every transmit FIFO before checkpoint
boundaries. A nonempty FIFO is rejected. Queue buffers and the guest's
ARP cache remain in guest RAM.

The next active slice recomputes the fetch aperture, A20 and PAM
mapping. Decoded host cache entries are never deserialized. Restore
checks all page streams and device candidates before publishing state.
Call `restore_fresh` with private disk backing and discard it on failure.
Use `restore_zeroed` only with private disks and new, zero-filled
RAM. The in-place API and `restore_fresh` clear omitted RAM pages.
Task file checks can need bytes from the restored media. The original
in-place `restore` interface accepts diskless machines only.
