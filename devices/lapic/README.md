# Local interrupt delivery

The default board has a single xAPIC with ID 0. A
[controller pair](cluster.omg) adds ID 1. The board keeps the active
controller at the normal MMIO aperture and the inactive controller
in `Pair.peer`. A scheduler calls `select_cpu` at a settled boundary,
switching local interrupt state and timers together. CPU registers and
the application processor's wait-for-SIPI state belong to the scheduler.

Use `cluster::read` and `cluster::write` for the selected processor.
An accepted INIT or startup IPI for ID 1 leaves a pending signal.
Consume it with `take` before executing another instruction or switching
processors. INIT resets the application processor's LAPIC. The CPU
decides whether a startup vector can take effect. Unsupported requests
to restart the bootstrap processor and directed NMI or SMI delivery
are refused. An unaddressed command completes without delivery.

Fixed interrupts can reach one or both controllers. Lowest-priority
delivery selects an enabled target by PPR class, with physical ID
as the tie breaker. The [I/O APIC](../ioapic/ioapic.omg) uses the same
destination rules, accepts an edge once and waits for EOI on a delivered
level. See the [Linux APIC register definitions](https://github.com/torvalds/linux/blob/master/arch/x86/include/asm/apicdef.h)
and [QEMU local APIC model](https://github.com/qemu/qemu/blob/master/hw/intc/apic.c).

```
omega build --compare-tests devices/lapic/build.omg
omega build --compare-tests devices/ioapic/build.omg
```
