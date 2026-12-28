# OsEmu

An embeddable full-system emulator in [Omega](https://github.com/CathedralOS/Omega).
The first machine targets x86-64 PCs, starting with the hardware exercised by
[Cathedral](https://github.com/CathedralOS/Cathedral). Early development.
No operating system boots yet.

## Develop

Keep [Silicon](https://github.com/CathedralOS/Silicon) and OsEmu as sibling
directories. Use Silicon `102ea47` or newer for the x86-64 interpreter and 64-bit bus.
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

## Run x86-64 code

```
omega run --target windows_x86_64 apps/headless/build.omg
omega run --target windows_x86_64 apps/headless/build.omg -- baf8030000b058eef4
omega build --build-dir build/cli apps/headless/build.omg
build/cli/osemu
```

The first two commands use Psi's Windows argument provider, including on an
ARM64 Mac. The native macOS argument provider currently requires a sysctl
binding unavailable in Psi. The last two commands build and run for the host.

With no arguments the guest writes `OK` and a newline to COM1 and halts.
The hex example sends `X`. Each guest starts at address zero in long mode
with paging off, CPL 0 and RAM exactly the size of its input (1–4096 bytes).
The runner sends guest serial output to stdout and reports the stop reason,
RIP and retirement count on stderr. Exit 0 means HLT, 1 means an unhandled
exit or the 65,536 instruction limit, and 2 means invalid input.

## PC integration checks

```
omega run --tests machines/pc/build.omg
omega build --compare-tests machines/pc/build.omg
```

[PC execution](machines/pc/pc.omg) dispatches byte port traffic and returns
external serial events or precise processor stops. The [Cathedral fixture](machines/pc/cathedral.omg)
maps the kernel's 43-byte Ring-3 smoke program at `0x0000008000000000`.
The test checks the two software interrupt exits, supplies the first return
value, and verifies the final faulting RIP, CR2, error code and registers.
This starts inside the user task. No kernel or firmware is loaded.
