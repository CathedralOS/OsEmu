# PIIX4 primary IDE

The [IDE controller](ide.omg) presents PCI device `8086:7111` at
`00:01.1`. It uses the [ATA controller](../ata/README.md) to attach a
writable LBA28 disk as the primary master. Supply `ide.attach` with a
borrowed image of 4 through 2²⁸ − 1 complete 512-byte sectors. Empty,
short and misaligned images present an empty channel.

## Board integration

Route configuration-data lanes for `ide.CONFIG_ADDRESS` (`0x80000900`)
to `ide.config_read` and `ide.config_write`. Pass the function-relative
byte offset and the width in bytes. The function accepts aligned byte,
word and dword accesses. The PCI command and both IDE timing registers
reset to zero. Enable command bit 0 and bit 15 of each desired channel's
timing register. [SeaBIOS](https://github.com/coreboot/seabios/blob/master/src/fw/pciinit.c)
programs these registers during PCI setup.

| Channel | IDETIM offset | Data port | Task file | Control / alternate status |
| --- | --- | --- | --- | --- |
| Primary | `40h` | `1F0h` | `1F1h–1F7h` | `3F6h` |
| Secondary | `42h` | `170h` | `171h–177h` | `376h` |

Pass I/O cycles to `ide.read` and `ide.write`. Disabled channels, unknown
ports and unsupported widths leave the cycle unhandled. The task and
control registers accept bytes. The data port accepts words and dwords.
Each dword performs two consecutive word transfers, low word first. The
enabled secondary channel and absent primary slave return zero on probes.
The secondary channel ignores writes and never asserts IRQ15.

After each handled access, including a configuration change, drive IRQ14
from `ide.interrupt`. Reading primary status acknowledges the interrupt.
Reading alternate status preserves it. Disabling primary decode gates the
interrupt and preserves the pending transfer. For SeaBIOS builds that read
[disk translation from CMOS](https://github.com/coreboot/seabios/blob/master/src/block.c),
set bits 1–0 of [CMOS byte 39h](https://github.com/coreboot/seabios/blob/master/src/hw/rtc.h)
to [1 for LBA translation](https://github.com/coreboot/seabios/blob/master/src/block.h).

## Scope and checks

This PIO-only profile leaves programming-interface bit 7 clear and exposes
no bus-master BAR, DMA or UDMA controls. IDETIM and SIDETIM retain writable
timing bits without introducing transfer latency. Native PCI IDE mode,
CHS, ATAPI and host persistence are outside this implementation. See the
[Intel PIIX4 data sheet](https://0x04.net/~mwk/doc/intel/82371ab.pdf#page=89)
for function 1 register definitions.

Run `omega build --compare-tests devices/ide/build.omg` from OsEmu.
The tests exercise PCI enumeration and channel gating, firmware-style
drive detection, reset, interrupt acknowledgement, mixed-width reads of
a synthetic boot sector, bounds errors and atomic sector writes.
