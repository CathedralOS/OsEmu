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
APIC. Both see the same physical memory and peripherals. The
[scheduler](../apps/pc_host/duo.omg) interleaves up to 256 execution attempts per
turn on one host thread. HLT yields to a runnable peer. When both are
idle, time advances to a timer or input boundary within the remaining
budget. Both TSCs advance on the shared clock. Legacy PIC interrupts
reach the bootstrap processor. I/O APIC and MSI routes can target either
processor. INIT and SIPI can restart the application processor.

## Resume both processors

Save after both processors have entered long mode. The reset and native
desktop runners automatically restore the CPU count. Omit `--smp=2` on
resume. Use `--reboot --smp=2` for a cold run that follows guest resets
or `--load --reboot` on the reset runner when restoring. A chipset reset
returns control to the bootstrap processor. AP1 waits for another
startup IPI. See the [warm reset and replay test](../tools/smoke-rom/#repeat-the-ipi-exchange-across-a-warm-reset).

Use Silicon `b9d3533` and the [Alpine APIC image](../devices/fw_cfg/#verify-both-cores-under-alpine-linux)
with the runner and firmware above. All saves send binary data to stdout.
Use separate files and check that each command returned zero.

```
RUN=build/reset/osemu_reset
"$RUN" --ram=512 --cpu=x86-64-v2 --smp=2 --progress --save-at=2111111111 \
  --cdrom build/apic.iso "$FW/edk2-i386-vars.fd" <"$FW/edk2-x86_64-code.fd" \
  >build/kernel.osfc 2>build/kernel.log
"$RUN" --ram=512 --load --save-at=300000001 --cdrom build/apic.iso \
  <build/kernel.osfc >build/next.osfc
"$RUN" --ram=512 --cpu=x86-64-v2 --smp=2 --save-at=2411111112 \
  --cdrom build/apic.iso "$FW/edk2-i386-vars.fd" <"$FW/edk2-x86_64-code.fd" \
  >build/control.osfc 2>build/control.log
cmp build/control.osfc build/next.osfc
omega build --build-dir build/desktop apps/desktop/build.omg
build/desktop/osemu_desktop --hidden --serial --steps=300000001 --save \
  build/kernel.osfc build/apic.iso >build/desktop.osfc
cmp build/control.osfc build/desktop.osfc
"$RUN" --ram=512 --load --steps=2000000000 \
  '--shell=b=/bin/busybox; $b mount -t sysfs sysfs /sys; $b cat /sys/devices/system/cpu/online; echo SMP-$((6*7))' \
  --cdrom build/apic.iso <build/next.osfc
```

All three final images were byte-identical on macOS arm64, 151,372,392
bytes with SHA-256 `7a6e1dc26b0317fabedf17dce37cd33b0bc965ca92733ce7cda5156b5019b8bd`.
Linux printed `0-1`, `SMP-42` and a second prompt.

## Reboot Alpine on two CPUs

Resume the same `next.osfc`. At the first shell the guest requests a
reset. The runner waits for a new shell before it saves.

```
"$RUN" --ram=512 --load --reboot --progress --steps=6000000000 \
  '--save-shell=/bin/busybox reboot -fn' --cdrom build/apic.iso \
  <build/next.osfc >build/rebooted.osfc 2>build/linux.log
"$RUN" --ram=512 --load --steps=300000000 \
  '--shell=b=/bin/busybox; $b mount -t sysfs sysfs /sys; $b cat /sys/devices/system/cpu/online; echo AGAIN-$((6*7))' \
  --cdrom build/apic.iso <build/rebooted.osfc
```

The guest reset at step `0x9da2ad39`. OVMF found both CPUs again.
Linux issued a new startup IPI to 99000h and brought both CPUs online.
The second shell checkpoint at `0x13ae22f29` resumed to print `0-1`
and `AGAIN-42`.

## Pause with both CPUs halted

The [timer ROM](../tools/smoke-rom/) exercises a different boundary.
With `--ipi-tick`, step 30,000 falls during dual HLT, after `0A`.
The resumed image after 17,001 more steps matched an uninterrupted
47,001-step run. The AP timer then woke AP1, the two processors printed
`TB` and the guest exited at 47,317. A save at step 14,399, before
AP1 entered long mode, returned 2 and emitted zero bytes on stdout.

## Check SeaBIOS spin-lock progress

Use the [display firmware and variable image](freebsd-disk.md#media-and-disk)
with no disk attached. This fixed budget tests processor discovery before
the BIOS tries to load a guest. Status 1 with `budget exhausted` is
expected. Inspect the log for the CPU count and both instruction pointers.

```sh
D=build/freebsd
"$RUN" --ram=1024 --piix-dma --net --smp=2 --progress=1000000 \
  --steps=10000000 "$D/vars.fd" <"$D/display.rom" \
  >"$D/discovery.serial" 2>"$D/discovery.log"
grep -E 'Found .*cpu\(s\)|^AP1 steps|budget exhausted' "$D/discovery.log"
```

In this ROM the BSP clears a shared word at `0xf4af8`, executes
PAUSE and tries to claim bit zero with LOCK BTS. The AP spins on
the same word. A 256-step quantum can repeatedly hide the entire
unlocked interval from the AP. The original scheduler and a build
that only batched quiet bootstrap instructions produced identical
logs through ten million steps. The BSP was at `0xedb48` and the
AP at `0xfd086` after 4,785,408 AP steps.

On a dual CPU machine, retiring PAUSE in the reset processor now
ends the current grant and offers the other CPU a turn. This costs
no extra guest clocks. The scheduler consumes the hint before a
checkpoint can observe it. The next turn and remaining budget use
the existing checkpoint fields. This applies to the bootstrap
processor implementation, including AP startup before long mode.

With the hint, the same test printed
`Found 2 cpu(s) max supported 2 cpu(s)`. AP1 halted after 673 steps
with its next instruction at `0xfd0a9`. This check is sensitive to
the firmware build. The scheduler has no ROM address checks.

The longer grants require quiet timers on both CPUs, no pending
peer request, NMI or startup signal, and the normal PC interrupt
and clock checks. They end at the scheduler limit or earlier. A
partial REP or port input that spends more clocks than it retires
instructions returns to the scheduler to synchronize both TSCs.
