# GICv2

One CPU, 64 interrupt IDs and five implemented priority bits. Offsets
are relative to GICD. GICC starts at 0x10000. Registers use aligned
32-bit accesses, with byte lanes for priorities and targets. The board
maps these windows at 0x08000000 and 0x08010000. See the Linux
[register definitions](https://github.com/torvalds/linux/blob/master/include/linux/irqchip/arm-gic.h)
and [driver](https://github.com/torvalds/linux/blob/master/drivers/irqchip/irq-gic.c).

`sample` supplies the current level of every PPI and SPI in one bitset.
An edge-configured SPI latches rising edges. An asserted level can
retrigger after deactivation. SGIs target CPU 0. `highest` observes
the IRQ output without consuming it. Reading IAR accepts the highest
eligible ID or returns 1023. Equal priorities favor the lower ID.
EOIR drops the running priority and normally deactivates the ID.
With split EOI selected, DIR handles deactivation separately.

The profile fixes PPIs at level and SGIs at edge. It omits security
groups, multiple CPU interfaces, virtualization and guest restoration
of running priorities via APR. Unmapped offsets and invalid widths
return an unhandled result.

```
omega build --compare-tests devices/gic/build.omg
omega build --compare-tests machines/virt/build.omg
```
