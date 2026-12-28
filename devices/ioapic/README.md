# PC I/O APIC

`osemu_ioapic` models one 24-input I/O APIC alongside one or two local
controllers in `osemu_lapic`. Both devices are copyable and host-independent. Snapshot
both together to retain pending edges, remote requests and CPU priority.

## Board integration

1. Map aligned 32-bit MMIO transactions at `0xFEC00000` to `read` and
   `write` with the register offset. Check `Read.handled` and the return
   value of `write`. Reject unhandled transfers without falling through
   to RAM.
2. Supply each GSI with `set_irq(io, pin, asserted)` for a logical interrupt
   request, or `drive(io, pin, high)` for an electrical level. Choose one
   interface per input. Only `drive` inverts the signal for active-low
   polarity. The board applies any ISA overrides such as IRQ0 to GSI2.
   A shared line must combine all device assertions before sampling.
3. Call `service(io, local)` or `service_pair(io, local, pair)` after changes to pins, routing or destination
   configuration and before testing the LAPIC for interrupts. It offers
   all ready requests and returns whether the LAPIC accepted any. The
   local controller decides priority. The processor applies IF and
   interrupt shadow rules before calling `lapic.acknowledge`. Check
   `local.nmi_pending` separately before accepting a maskable request.
4. Capture `local.servicing` before handling a LAPIC EOI. On a successful
   broadcast EOI, call `eoi(io, vector)` with that vector. Service the
   controller again before the next interrupt check. A guest write to the
   I/O APIC's directed EOI register clears matching remote requests without
   changing the LAPIC ISR.

## Register model

| MMIO offset | Function |
| --- | --- |
| `0x00` | IOREGSEL selects an 8-bit register number |
| `0x10` | IOWIN reads or writes the selected register |
| `0x40` | Directed EOI accepts a vector in bits 7–0 |

Registers 0 through 2 expose a writable four-bit ID, version `0x20` with
maximum redirection index 23, and arbitration ID. Each pin has a low
redirection word at `0x10 + 2 * pin` and a high word at the next index.
All inputs reset masked. The high byte of the high word selects the
destination. Fixed, lowest-priority and NMI delivery support physical
IDs 0 and 1, broadcast, and flat or clustered logical addressing.

Masked edge transitions are discarded. An unmasked pulse stays latched
until service, even after deassertion. A level input held while masked
becomes eligible on unmask. Only successful level delivery sets remote
IRR. It survives masking and deassertion until a matching EOI or a switch
to edge mode. EOI releases all matching routes, and only asserted,
unmasked inputs become eligible again.

[NMI delivery mode](https://www.intel.com/content/dam/www/public/us/en/documents/datasheets/8-series-chipset-pch-datasheet.pdf#page=421)
ignores the vector and always acts on an edge. It never sets remote IRR
or requires EOI. Program an edge even though a level setting reads back
unchanged. On a halted CPU, timer edges routed as NMI can wake the
processor with IF clear. A pending maskable IRQ remains queued.

The model delivers synchronously without interrupt remapping or an
asynchronous delivery-status window. Unsupported modes and fixed or
lowest-priority vectors below 16 can be staged while masked. Attempts
to enable such routes return false without changing the entry.

The [Linux I/O APIC register definitions](https://github.com/torvalds/linux/blob/master/arch/x86/include/asm/io_apic.h)
and [QEMU I/O APIC implementation](https://github.com/qemu/qemu/blob/master/hw/intc/ioapic.c)
describe the guest register layout and EOI behavior used for comparison.
