# PC firmware smoke ROMs

The Omega emitter writes a 64 KiB PC firmware image to stdout.
Without options it runs the [ring 3 smoke test](../../README.md)
after the reset bootstrap. The separate `--vars` option emits a
4 KiB blank variable store.

## Start a second CPU

Generate a ROM, start OsEmu at its reset vector, then run the same
bytes on QEMU with two virtual CPUs. No operating system, disk or
external firmware is needed.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --dual > build/dual.rom
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --smp=2 --steps=100000 < build/dual.rom
qemu-system-x86_64 -machine pc -accel tcg -cpu max -smp 2 -m 256M \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios build/dual.rom -device isa-debug-exit,iobase=0xf4,iosize=4
```

Both runs must emit `01` without a newline. OsEmu reports debug
exit 10h and returns 0. QEMU maps the same write to status 33.
On macOS arm64 the native emitter and Psi produced identical images.
The OsEmu run took 14,491 total steps, including 37 on AP1.
QEMU 11.0.2 passed with the default TCG configuration and with
`-accel tcg,thread=single`.

The bootstrap processor compares its CPUID and local APIC IDs with
zero, checks [CMOS byte 5Fh](../../devices/rtc/) for two processors,
prints `0` on COM1 and clears shared RAM at 7000h. It sends an INIT
and a startup IPI to APIC ID 1. Vector 06h starts the application
processor at 0600:0000. This CPU loads the shared GDT and page tables,
enters long mode at 6100h, checks both IDs against one, stores its ID
at 7000h and halts. The bootstrap processor prints `1` and exits
only after reading that value. Failed checks or an expired poll
budget write 11h to port F4h. With one CPU both emulators reached
that failure path before printing either digit.
