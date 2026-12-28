# PIIX4 UHCI, USB tablet and keyboard

The opt-in controller supplies one full-speed USB HID pointer on port 1.
Port 2 stays empty unless a USB keyboard is explicitly attached.
`uhci.cold(true)` creates the tablet profile. Call
`uhci.pair(true, true)` to attach both devices. The default,
`uhci.cold(false)`, consumes no checkpoint bytes. No host USB, pointer
capture or real time is involved.

The PCI function is 00:01.2, 8086:7112, class/revision 0C030001h, INTD.
BAR4 maps 32 I/O bytes, initially C0A0h. The guest must enable I/O
space and bus mastering. QEMU 11.0.2 with
`-machine pc,usb=off -device piix4-usb-uhci,addr=01.2,id=usb -device usb-tablet,bus=usb.0`
gave the same function, BAR index, pin, initial halted status 0020h,
port words 0083h and 0080h, and SOFMOD 40h in a stopped monitor probe.

## Driving the controller

* Use `config_read` and `config_write` for selected PCI cycles, and
  `claims`, `read`, `write` for regular port I/O. Sample `interrupt`
  after each operation and frame. USBINT tracks IOC and short-packet
  enables separately. Status bits 0 through 4 clear on writing ones.
* `deadline` reports whole PIT clocks to the next frame, or zero if
  stopped. `advance` accepts at most that many while running. Pass only
  contiguous physical low RAM starting at zero. A 12 MHz rational clock
  preserves fractional frame phase as SOFMOD changes.
* `point` accepts absolute X/Y from 0 through 32767, a three-bit button
  mask (left, right, middle) and a wheel delta from −127 through 127.
  The six-byte report carries buttons, little-endian X and Y, then
  signed relative wheel. Polls coalesce positions to the latest sample
  and saturate accumulated wheel movement. Allow a poll between press
  and release when scripting a click.
* `hid` takes a keyboard usage and a down/up flag. Usages 4 through
  101 and modifier usages E0h through E7h are accepted. Duplicate edges
  are idempotent. Up to 64 transitions can wait for polling before the
  call refuses another change. No PS/2 input is generated.
* `checkpoint` stores 80 bytes for the tablet-only controller, including
  interrupted control requests, idle interval, pending input, interrupt
  causes and clock phase. The keyboard adds 128 bytes. The caller seals
  RAM and the record together.

## Scope

Frame traversal uses the first 10 bits of FRNUM, follows TD and queue
head links, and respects depth-first continuation. At most 256 links
run per frame. Reclamation loops use that budget and increment
`host.limited`. Bad DMA spans halt with HSE and malformed active tokens
with HCPE. Earlier completed TDs remain committed. The model does not
simulate bus bit stuffing, toggle retransmission, cable timing, SMI,
remote wakeup, hotplug, hubs, or isochronous devices. It supports
endpoint zero and interrupt IN 81h. Unsupported control requests stall.
The tablet has no boot mouse protocol. The FFFF:0001 tablet and
FFFF:0002 keyboard identities are private to the emulator.

The register layout, schedule and completion behavior follow sections
2–4 of Intel's [UHCI design guide, revision 1.1](https://netwinder.oregonstate.edu/pub/misc/docs/29765002-usb-uhci%20design%20guide.pdf).
The tablet uses standard requests from chapter 9 of the
[USB specification](https://www.usb.org/document-library/usb-20-specification)
and report descriptors, GET_REPORT and idle requests from chapters 6–7
of [USB HID 1.11](https://www.usb.org/sites/default/files/documents/hid1_11.pdf).

The keyboard implements boot and report protocols with the same
eight-byte input format. The first byte holds modifiers, followed by
a reserved byte and six usage codes. Pressing a seventh non-modifier
fills those six bytes with ErrorRollOver until six or fewer keys remain.
The default idle interval is 500 ms. SET_IDLE can select change-only
reporting. SET_REPORT stages one LED byte and publishes its low five
bits at the status handshake. These behaviors follow chapters 7 and
appendices B and F of the [HID class specification](https://www.usb.org/sites/default/files/documents/hid1_11.pdf).

Run `omega build --compare-tests devices/uhci/build.omg` for native and
Psi coverage of enumeration, polling, clock phase, checkpoint recovery,
DMA bounds, reclamation, retries, interrupts and malformed requests.

## Read pointer reports from Linux

This cold boot used the [Alpine 3.22.2 serial CD with APIC interrupts](../fw_cfg/#check-the-pci-interrupt-route-under-linux)
and Homebrew's OVMF pair on macOS arm64. The initramfs includes UHCI
and HID modules. Boot to its BusyBox shell, load the drivers, then stop
at a marker immediately before a blocking read of `/dev/hidraw0`.
Use fresh output paths. The first wait string includes the space after
the prompt. Keep both literal line breaks in the dialog argument.

```
FW=/opt/homebrew/share/qemu
CODE="$FW/edk2-x86_64-code.fd"
VARS="$FW/edk2-i386-vars.fd"
PROMPT='~ # '
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --tablet \
  --progress --steps=5000000000 \
  "--save-dialog=$PROMPT"'
b=/bin/busybox; $b mkdir -p /proc /sys /dev; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe uhci-hcd; $b modprobe usbhid; $b modprobe hid-generic; $b sleep 2; $b ls -l /dev/hidraw0; $b cat /proc/bus/input/devices; echo HIDRAW-$((6*7)); $b dd if=/dev/hidraw0 bs=6 count=3 | $b hexdump -C; $b grep uhci /proc/interrupts
HIDRAW-42' --cdrom build/apic.iso "$VARS" < "$CODE" \
  > build/hid.osfc 2> build/hidboot.log
build/reset/osemu_reset --ram=512 --load \
  '--save-at=120000000,20000000:point:4660:258:1:-2,40000000:point:32767:0:0:1,60000000:point:111:222:2:0' \
  --cdrom build/apic.iso < build/hid.osfc \
  > build/point.osfc 2> build/point.log
```

OVMF selected configuration 1 after reading the 34-byte configuration
descriptor. Linux 6.12.51-0-virt reported `OsEmu USB Tablet` on
`0000:00:01.2`, `hidraw0`, `REL=900` and `ABS=3`. The 159,212,992-byte
checkpoint restored its USB profile automatically. In `point.log`
Linux reported 29 interrupts on GSI 5 and returned three six-byte reports.

| Guest bytes in order | X | Y | Buttons | Wheel |
| --- | ---: | ---: | --- | ---: |
| `01 34 12 02 01 fe` | 4660 | 258 | Left | −2 |
| `00 ff 7f 00 00 01` | 32767 | 0 | Released | +1 |
| `02 6f 00 de 00 00` | 111 | 222 | Right | 0 |

The second capture stopped at step `0xade26e2f`. Starting from the
same image, the headless schedule, desktop OSIN recording and desktop
replay all produced a 159,225,304-byte checkpoint with SHA-256
`ca5ae0cdfd1f046d4c4043cd58d5ee20170e152ac55d7b515b1d07b0a4c21b7b`.
The counts and digest are from this run. Scheduled input offsets are
relative to the resume point.

## Read keyboard reports from Linux

Use the same CD and firmware variables as above. Add `--usb-kbd` after
`--tablet`. This time the guest opens `hidraw1`, since the tablet uses
`hidraw0`. The `hid` event takes a decimal HID usage and a down flag.
The existing `key` event continues to target the PS/2 keyboard.

```
PROMPT='~ # '
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --tablet --usb-kbd \
  --progress --steps=5000000000 \
  "--save-dialog=$PROMPT"'
b=/bin/busybox; $b mkdir -p /proc /sys /dev; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe uhci-hcd; $b modprobe usbhid; $b modprobe hid-generic; $b sleep 2; $b ls -l /dev/hidraw1; $b cat /proc/bus/input/devices; echo KEYBOARD-$((6*7)); $b dd if=/dev/hidraw1 bs=8 count=4 | $b hexdump -C; $b grep uhci /proc/interrupts
KEYBOARD-42' --cdrom build/apic.iso "$VARS" < "$CODE" \
  > build/kbd.osfc 2> build/kbdboot.log
build/reset/osemu_reset --ram=512 --load \
  '--save-at=120000000,20000000:hid:225:1,40000000:hid:4:1,60000000:hid:4:0,80000000:hid:225:0' \
  --cdrom build/apic.iso < build/kbd.osfc \
  > build/kbdnext.osfc 2> build/kbdnext.log
```

OVMF enumerated the second device at address 2. Linux reported
`OsEmu USB Keyboard`, `FFFF:0002`, `sysrq kbd` and `LED=1f`. A
162,525,048-byte checkpoint at step `0xa84d2757` resumed before the
guest read. Linux reported 55 interrupts on GSI 5 and returned all
four reports in order.

| Event | Bytes from `/dev/hidraw1` |
| --- | --- |
| Left Shift down | `02 00 00 00 00 00 00 00` |
| A down | `02 00 04 00 00 00 00 00` |
| A up | `02 00 00 00 00 00 00 00` |
| Left Shift up | `00 00 00 00 00 00 00 00` |

The second cold boot with the public CLI reproduced the same
162,525,048-byte starting checkpoint. The headless schedule, desktop
OSIN recording and desktop replay all produced a 162,549,672-byte
checkpoint at step `0xaf743557` with SHA-256
`34c9db6d3927fb54aa877aa5213ee15bdbed4473a8d996226bfdbb3683dfce3b`.
