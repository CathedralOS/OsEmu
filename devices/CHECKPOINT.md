# PC port device checkpoint

`{osemu_devices}/checkpoint.omg` saves and restores a `ports.Devices` and
`pci.Bus` pair. Supply a slice of exactly `checkpoint.SIZE` bytes (688 for
version 1). Both operations return a boolean and require no host services,
allocation or device I/O.

```omega
mutable image: [u8; 688];
let saved: bool8 = |checkpoint|::save(@board.devices, @board.pci, @mutable image[..]);
let loaded: bool8 = |checkpoint|::restore(@mutable board.devices, @mutable board.pci, @image[..]);
```

Use a successful save at a machine step boundary. Save validates the state
and size before touching the output. Restore decodes into temporary state
and checks field ranges. It then re-encodes that state and compares every
byte, including the version, checksum, reserved bits and boolean encodings.
A failure leaves both live devices and PCI state unchanged. Restoring does
not replay port writes, recompute IRQ edges or advance any clock.

A whole-machine caller also needs the CPU, RAM, the board's active-step
phase, and any other attached devices. Separate controllers and media such
as fw_cfg, local and I/O APIC, flash, ATA/IDE and the display are outside
this record. The caller should stage the entire machine before committing
a restore that spans several records.

## OSDV version 1

All offsets are decimal. Integers are little-endian. Any gaps are reserved
and must be zero. The header has ASCII `OSDV` at offset 0, version 1 as
u16 at 4, size 688 as u16 at 6 and FNV-1a-64 over bytes 16 through 687 at
8. This checksum detects accidental damage and provides no authentication.

| Start | Length | Contents |
| --- | --- | --- |
| 16 | 40 | COM1 registers, flags, FIFO head and count, elapsed idle ticks and all 16 FIFO slots |
| 56 | 2 | Primary and secondary ELCR |
| 58 | 2 | ISA PnP address selection and read port bits 9 through 2 |
| 60 | 4 | POST byte, fast A20 gate, reset latch and PIT edge |
| 64 | 16 | Primary and secondary 8259A, eight bytes each including priority, pins and initialization phase. Bit 3 of bytes 71 and 79 saves each controller's OCW3 special mask mode |
| 80 | 96 | Three 32-byte 8254 counters with transfer and read-back latches, divisors and phase. Port B occupies byte 87 |
| 176 | 112 | Two 48-byte 8237A controllers with byte pointers and four channels each, then all 16 page latches |
| 288 | 176 | 8042 state, keyboard, mouse, pending commands, resend packet and all 64 tagged queue slots |
| 464 | 160 | RTC calendar, CMOS selector and battery, crystal phase and PIT remainder, then all 128 CMOS bytes |
| 624 | 64 | PCI configuration address, i440FX and PIIX4 registers, 24-bit PM counter and fractional remainder |

Byte 58 is zero for idle, one for read port setup and two for serial
isolation. Byte 59 is zero for no port or 128 through 255 for an ISA
port at `(value << 2) | 3`. Older images restore both as zero.
An empty ISA bus returns 0xff during isolation only at the selected
port. Existing controllers retain priority over the probe.

Bytes 310 and 311 carry the PS/2 mouse ID and rate negotiation phase.
Byte 324 holds the optional fifth resend byte. Bytes 325 and 326 store
the signed pending wheel delta. These bytes are zero in older images.

Byte 630 holds the PIIX reset type latch as a boolean. Older snapshots
restore this bit as zero. A reset or power-off request is a terminal
event, so neither strobe is carried into a later step.

The SMBus base, configuration and status occupy bytes 668 through 671.
Host control, command, address, both data bytes, block register and
remaining PIT clocks occupy bytes 680 through 686. Old images restore
with the SMBus window disabled. A busy flag without an outstanding
address phase is invalid.

Older snapshots set the ELCR bytes to zero, selecting edge-triggered
inputs. A reader predating ELCR rejects snapshots with nonzero ELCR.
Only bits 0xf8 on the primary and 0xde on the secondary can select
level triggering. Pending level requests must match the pin levels.

Mouse X and Y are stored as u32 values biased by 2³¹. The RTC validates
individual fields while SET is asserted so a save between separate month
and day writes can be resumed. Otherwise the full date must be valid.
CMOS memory is preserved exactly, including any checksum written by the
guest. The device record has its own independent checksum.

## Tests

Run `omega build --compare-tests devices/build.omg` from OsEmu. The suite
resumes a serial timeout one PIT clock before delivery, acknowledges an
in-service IRQ, completes split timer and DMA operations, reads queued
keyboard and mouse reports and finishes an RTC edit. It also checks that
validly checksummed but malformed records cannot change either target.
