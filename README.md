# OsEmu

An embeddable full-system emulator in [Omega](https://github.com/CathedralOS/Omega).
The first machine targets x86-64 PCs, starting with the hardware exercised by
[Cathedral](https://github.com/CathedralOS/Cathedral). Early development.
No operating system boots yet.

## Develop

Keep [Silicon](https://github.com/CathedralOS/Silicon) and OsEmu as sibling
directories. Use Silicon `fed2932` or newer for its 64-bit hardware bus.
Run from this checkout with the Omega compiler and matching standard library.

```
omega run --tests core/build.omg
omega build --compare-tests core/build.omg
```

The first command interprets the tests. The second also compiles and executes
them natively and checks agreement. [Physical memory](core/memory.omg) borrows
caller-provided RAM, validates full physical transactions before writing, and
exposes little-endian 8/16/32/64-bit accesses through Silicon's HardwareBus64.

The [PC I/O port router](devices/ports.omg) connects the COM1 UART to IRQ4
on a cascaded 8259A pair. It exposes serial input, output and interrupt
acknowledgement without touching host resources. Unknown ports return an
explicit unhandled result.

```
omega build --compare-tests devices/build.omg
```

The [8254](devices/pit.omg) runs on explicit 1,193,182 Hz input clocks.
Its binary modes 0, 2 and 3 support counter latching and read-back. IRQ0
feeds the primary PIC. Callers choose when to advance time with `ports.tick`.
