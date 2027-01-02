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
decides whether a startup vector can take effect. Requests to restart
the bootstrap processor or deliver an SMI are refused. An unaddressed
command completes without delivery.

[NMI delivery](https://cdrdv2-public.intel.com/835754/253668-sdm-vol-3a.pdf#page=412)
uses an explicit physical or logical target or the all-excluding-self
shorthand. The vector field is ignored. Each target latches a single
request in `nmi_pending` regardless of TPR and the software enable bit.
It bypasses IRR and ISR and requires no EOI. At the next eligible
long-mode boundary the board delivers vector 2 before any maskable
interrupt, including when the CPU is halted with IF clear. A second
NMI during the handler stays latched through IRETQ. INIT clears the
target's latch. Byte 3 bit 7 of the saved LAPIC holds this latch
alongside the seven-bit timer phase.

Use `until_expiry` to bound active CPU execution. It returns processor
clocks to the next counter expiry, including any elapsed fraction of a
divider period. Zero means the counter is stopped. A masked timer or
one with a queued vector still counts down. The board can defer clocks
strictly before the expiry and must settle them on a controller access.
Use `until_timer` for idle wakeups where delivery matters.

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
