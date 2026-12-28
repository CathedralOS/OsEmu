# PIIX4 compatibility-mode IDE

The [IDE controller](ide.omg) presents PCI device `8086:7111` at
`00:01.1`. It uses the [ATA controller](../ata/README.md) to attach a
writable disk as the primary master. Supply `ide.attach` with a
borrowed raw image of 4 through 2²⁸ − 1 complete 512-byte sectors.
For [extended addressing](../ata/#extended-addressing), call
`ide.blank_primary` with a dedicated sparse arena and a sector count
up to 2³² − 1. Both channels support extended PIO commands. Empty,
short and misaligned images present an empty primary channel.

Use `ide.attach_cd(disk, cd)` to install the optional
[read-only ATAPI drive](../atapi/README.md) as secondary master.
Pass an empty mutable disk slice for an optical-only PC. The CD image
is a shared read-only slice of complete 2048-byte sectors. An empty or
misaligned CD image leaves the drive installed without a medium.
`ide.attach(disk)` keeps the secondary channel empty.

## Board integration

Route configuration-data lanes for `ide.CONFIG_ADDRESS` (`0x80000900`)
to `ide.config_read` and `ide.config_write`. Pass the function-relative
byte offset and the width in bytes. The function accepts aligned byte,
word and dword accesses. The PCI command and both IDE timing registers
reset to zero. Enable command bit 0 and bit 15 of each desired channel's
timing register. [SeaBIOS](https://github.com/coreboot/seabios/blob/master/src/fw/pciinit.c)
programs these registers during PCI setup.

The reset application opts into `fixed_ports` for the
[QEMU PIIX wiring](https://github.com/qemu/qemu/blob/master/hw/ide/piix.c).
In that profile the legacy port ranges and interrupt lines remain connected
independently of the PCI command and timing bits. OVMF probes the primary
drive selector in this configuration. The direct Linux board initializes
the PCI enables instead.

| Channel | IDETIM offset | Data port | Task file | Control / alternate status |
| --- | --- | --- | --- | --- |
| Primary | `40h` | `1F0h` | `1F1h–1F7h` | `3F6h` |
| Secondary | `42h` | `170h` | `171h–177h` | `376h` |

Pass I/O cycles to `ide.read` and `ide.write`. Disabled channels, unknown
ports and unsupported widths leave the cycle unhandled. The task and
control registers accept bytes. The data port accepts words and dwords.
Each dword performs two consecutive word transfers, low word first.
Short ATAPI transfers pad the end of a phase with zeroes. Empty positions
return zero on probes and ignore writes.

After each handled access, including a configuration change, drive IRQ14
from `ide.interrupt` and IRQ15 from `ide.cd_interrupt`. Each status register
acknowledges only its own interrupt. Reading alternate status preserves
it. Disabling either channel gates its interrupt and preserves the
pending transfer. For SeaBIOS builds that read
[disk translation from CMOS](https://github.com/coreboot/seabios/blob/master/src/block.c),
set bits 1–0 of [CMOS byte 39h](https://github.com/coreboot/seabios/blob/master/src/hw/rtc.h)
to [1 for LBA translation](https://github.com/coreboot/seabios/blob/master/src/block.h).

## Scope and checks

This PIO-only profile leaves programming-interface bit 7 clear and exposes
no bus-master BAR, DMA or UDMA controls. IDETIM and SIDETIM retain writable
timing bits without introducing transfer latency. Native PCI IDE mode,
CHS and host persistence are outside this implementation. See the
[Intel PIIX4 data sheet](https://0x04.net/~mwk/doc/intel/82371ab.pdf#page=89)
for function 1 register definitions.

Run `omega build --compare-tests devices/ide/build.omg` from OsEmu.
The tests exercise PCI enumeration and channel gating, firmware-style
drive detection, reset, interrupt acknowledgement, mixed-width reads of
a synthetic boot sector, bounds errors, atomic sector writes, optical-only
access to a primary volume descriptor and independent IRQ14/IRQ15 delivery.
