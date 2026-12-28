# Two-core x86 PC

The reset runner defaults to one CPU. Use `--smp=2` after any RAM,
processor, storage, clock and date options, before `--progress`,
`--steps` or the frame schedule. Start with the [shared-memory
ROM](../tools/smoke-rom/) to check both processors without an OS.

For an OS that starts the second processor itself, follow the
[Alpine Linux check](../devices/fw_cfg/#verify-both-cores-under-alpine-linux).
It compares the guest CPU topology, timer activity and interprocessor
interrupts with a two-core QEMU run.

## Cold Cathedral check

Build the [archived Cathedral kernel](cathedral.md), then create a
disk with the [ESP tool](../tools/esp/). These commands use the paired
Homebrew QEMU firmware files. Run from the OsEmu checkout.

```
omega build --build-dir build/esp tools/esp/build.omg
build/esp/osemu_esp <build/guest/out/omega-program.exe >build/cathedral.raw
omega build --build-dir build/reset apps/reset/build.omg
FW=/opt/homebrew/share/qemu
build/reset/osemu_reset --smp=2 --progress --steps=3000000000 \
  "$FW/edk2-i386-vars.fd" build/cathedral.raw <"$FW/edk2-x86_64-code.fd" \
  >build/dual.serial 2>build/dual.log
omega run --target windows_x86_64 tools/boot-check/build.omg -- --cold <build/dual.serial
```

Check the diagnostic stream for `MpInitLib: Find 2 processors in system.`,
INIT and SIPI messages, and nonzero AP1 counts. The UART transcript
separately verifies the two OVMF disk messages and all 27 kernel stages.
For a reference, run the same disk with temporary write overlays.

```
qemu-system-x86_64 -machine pc -accel tcg -cpu Haswell \
  -smp 2,sockets=1,cores=2,threads=1 -m 256M -display none \
  -serial file:build/qemu-dual.serial -monitor none -no-reboot -net none \
  -device isa-debug-exit,iobase=0xf4,iosize=4 \
  -drive if=pflash,format=raw,readonly=on,file="$FW/edk2-x86_64-code.fd" \
  -drive if=pflash,format=raw,snapshot=on,file="$FW/edk2-i386-vars.fd" \
  -drive format=raw,if=ide,snapshot=on,file=build/cathedral.raw
tail -n +3 build/qemu-dual.serial | omega run --target windows_x86_64 tools/boot-check/build.omg -- --full
```

With Silicon `a748c53`, OsEmu completed at step `0x4010eb09` with
`0xc5d0` AP1 steps. Firmware started AP1 at 9F000h and later 87000h.
The kernel ran its smoke workload on the bootstrap processor while AP1
was halted. OsEmu returned 0 and QEMU 11.0.2 returned 33 for the same
write of 10h to port F4h. The two OVMF disk names differed. The only
difference in kernel output was owned memory, 168 MiB versus 167 MiB.

## Scheduling

Each processor has independent registers, translation state and a local
APIC. Both see the same physical memory and peripherals. The [scheduler](
../apps/pc_host/duo.omg) interleaves up to 256 execution attempts per
turn on one host thread. HLT yields to a runnable peer. When both are
idle, time advances to a timer or input boundary within the remaining
budget. Both TSCs advance on the shared clock. Legacy PIC interrupts
reach the bootstrap processor. I/O APIC and MSI routes can target either
processor. INIT and SIPI can restart the application processor.

This profile currently accepts fresh reset runs only. Checkpoints,
`--reboot` and the native desktop runner use the single-processor profile.
