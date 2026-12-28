# High precision event timer

The PC timer block implements aligned dword and qword accesses in the
first KiB at `0xfed00000`. Its 64-bit counter advances at twelve times
the PIT input frequency. Three 32-bit comparators support one-shot
and periodic operation. They advertise GSI 20, 21 and 22 respectively.
Each output supports edges or a level with write-one-to-clear status.
There is no legacy replacement mode or FSB message delivery.

Keep the fractional phase across instruction windows and halted time.
`cycles` rounds a future deadline up to the first CPU attempt that
reaches it. A zero result means there is no new interrupt to schedule.
The cold PC can combine at most 1024 clocks when `quiet` excludes
every comparator match and the local APIC cannot expire. Reads and
writes to either timer first apply the elapsed clocks. Every exit,
including a page fault or HLT, also applies them before returning.
The 64-byte checkpoint includes the phase, periodic intervals, pending
edges and latched levels. Reset state takes zero bytes.

Register references include QEMU's
[HPET definitions](https://github.com/qemu/qemu/blob/master/include/hw/timer/hpet.h)
and [timer model](https://github.com/qemu/qemu/blob/master/hw/timer/hpet.c).
