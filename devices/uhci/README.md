# PIIX4 UHCI and USB tablet

The opt-in controller supplies one full-speed USB HID pointer on port 1.
Port 2 stays empty. `uhci.cold(true)` creates the function. The default,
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
* `checkpoint` stores 80 bytes for an attached controller, including
  interrupted control requests, idle interval, pending input, interrupt
  causes and clock phase. The caller seals RAM and the record together.

## Scope

Frame traversal uses the first 10 bits of FRNUM, follows TD and queue
head links, and respects depth-first continuation. At most 256 links
run per frame. Reclamation loops use that budget and increment
`host.limited`. Bad DMA spans halt with HSE and malformed active tokens
with HCPE. Earlier completed TDs remain committed. The model does not
simulate bus bit stuffing, toggle retransmission, cable timing, SMI,
remote wakeup, hotplug, hubs, or isochronous devices. It supports
endpoint zero and interrupt IN 81h. Unsupported control requests stall.
There is no USB keyboard or boot mouse protocol. The FFFF:0001 USB
identity is private to the emulator.

The register layout, schedule and completion behavior follow sections
2–4 of Intel's [UHCI design guide, revision 1.1](https://netwinder.oregonstate.edu/pub/misc/docs/29765002-usb-uhci%20design%20guide.pdf).
The tablet uses standard requests from chapter 9 of the
[USB specification](https://www.usb.org/document-library/usb-20-specification)
and report descriptors, GET_REPORT and idle requests from chapters 6–7
of [USB HID 1.11](https://www.usb.org/sites/default/files/documents/hid1_11.pdf).

Run `omega build --compare-tests devices/uhci/build.omg` for native and
Psi coverage of enumeration, polling, clock phase, checkpoint recovery,
DMA bounds, reclamation, retries, interrupts and malformed requests.
