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

## Exchange two directed interrupts

Use the same commands with `--ipi` in place of `--dual`. The two
CPUs enter long mode as above. Each loads the same IDT, has its own
stack and waits with `STI` followed by `HLT`. The bootstrap processor
sends vector 41h to APIC ID 1. That core prints `A` and returns
vector 42h to APIC ID 0. Each handler checks its local in-service
bit, writes an end-of-interrupt command, verifies the bit cleared
and records the vector in shared memory before `IRETQ`. The bootstrap
processor checks both bytes before printing `B` and exiting.

OsEmu and QEMU 11.0.2 emitted `0AB` and reached the same success port
write as the startup test. OsEmu used 14,531 steps with 59 on AP1.
If either interrupt is lost, the step limit bounds the wait in OsEmu.

To exercise both processors halted together, generate `--ipi-tick`.
After printing `A`, AP1 arms its own one-shot local APIC timer on
vector 43h with a divide-by-one setting and count 32,768. Both cores
wait in `HLT`. The timer must wake AP1 before it can print `T` and
send the reply to the bootstrap processor.

On this ROM `--smp=2 --steps=30000` stopped inside the idle interval,
printing only `0A` with status 1. At 47,317 steps OsEmu finished with
`0ATB`, 79 AP1 steps and status 0. Both QEMU TCG threading modes
produced `0ATB` and status 33.
