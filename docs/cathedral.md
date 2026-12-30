# Cathedral boot checks

Use the same guest executable for OsEmu and QEMU. Keep the guest compiler
and its library together. Build OsEmu itself with the development Omega SDK.
The December smoke profile uses these source revisions.

| Repository | Revision |
| --- | --- |
| Cathedral | [9e8e288a](https://github.com/CathedralOS/Cathedral/commit/9e8e288a) |
| Omega for the guest | [3da8e977ea7](https://github.com/CathedralOS/Omega/commit/3da8e977ea7) |

## Build the guest

Use a separate checkout of the two revisions and an absolute, writable
output directory. Here `GUEST_OMEGA` points to the matching compiler
executable, `GUEST_LIB` to its `source/library` and `CATHEDRAL` to the
Cathedral checkout. Run these commands from OsEmu.

```
mkdir -p build/guest
OMEGA_LIBRARY_ROOT="$GUEST_LIB" "$GUEST_OMEGA" build --build-dir build/kernel-tool "$CATHEDRAL/tools/boot/image/kernel/build.omg"
build/kernel-tool/omega-program --self-test
build/kernel-tool/omega-program --build "$GUEST_OMEGA" "$CATHEDRAL" "$PWD/build/guest" "$GUEST_LIB"
```

The Omega tool publishes the kernel's Psi artifact, prepares its bootstrap
and interrupt-delivery records, then builds a PE32+ EFI application. The
output filename at this compiler revision is `out/omega-program.exe`.
Keep it with its matching records. The image used for the initial comparison
had SHA-256 `3fa8512206ad3f94ab21b44f97d477fe1db127e25a470136b4866f23a093ef98`.
Independent rebuilds can have different digests.

## Reference run

Use a disposable copy of the OVMF variables template. These paths are for
the Homebrew QEMU installation used during development. Use a matching
firmware pair and adjust paths on other systems.

```
mkdir -p build/reference/esp/EFI/BOOT
cp build/guest/out/omega-program.exe build/reference/esp/EFI/BOOT/BOOTX64.EFI
cp /opt/homebrew/share/qemu/edk2-i386-vars.fd build/reference/vars.fd
qemu-system-x86_64 -machine q35 -cpu Haswell -accel tcg -smp 1 -m 256M -display none -serial file:build/reference/serial.log -monitor none -no-reboot -net none -device isa-debug-exit,iobase=0xf4,iosize=4 -drive if=pflash,format=raw,readonly=on,file=/opt/homebrew/share/qemu/edk2-x86_64-code.fd -drive if=pflash,format=raw,file=build/reference/vars.fd -drive format=raw,file=fat:rw:build/reference/esp
```

The reference run reached `Ring-3 fault ok` on QEMU 11.0.2 and exited
with status 33 (the guest wrote 0x10). Remove the OVMF banner before passing
the guest-only portion beginning at `Hello from Omega` to the verifier.

## OsEmu run

```
omega build --build-dir build/efi apps/efi/build.omg
build/efi/osemu_efi < build/guest/out/omega-program.exe > build/guest.serial 2> build/guest.log
omega run --target windows_x86_64 tools/boot-check/build.omg -- --full < build/guest.serial
```

The checker requires 27 ordered lines. A halt before the last line fails
this check even if the emulator itself exited normally. The synthetic map
leaves a different amount of conventional memory available. Compare the
owned memory line by shape. Compare every other line exactly.

## Verified result

The same guest completed all 27 stages with Silicon `1aab087` on an ARM64
Mac. It retired 159,646,525 instructions, serviced eight timer interrupts,
completed the syscall test, handled the user page fault and wrote 0x10
to port 0xF4. OsEmu returned 0. The guest reported 223 MiB owned under
OsEmu and 167 MiB under QEMU. All other guest lines matched byte for byte.
This exercises the kernel's internal smoke workload. A desktop session
requires a boot bundle and separate validation.

## Current firmware entry check

Cathedral `fcfec051` provides a separate
[firmware entry fixture](https://github.com/CathedralOS/Cathedral/blob/fcfec05182eb4f98b3d646d950f62b2b2030bed8/wiki/tools/hosted/boot.md#firmware-physical-entry).
Build its `arrival` case with the matching compiler and library
`f4935e5f837` using the commands in that guide. The QEMU harness uses
OVMF. An intentional return to firmware before ExitBootServices
distinguishes two outcomes. A valid system table, header CRC, boot
services and console output produce EFI_NOT_READY. A failed check
produces EFI_INVALID_PARAMETER.

On Linux x86-64 the resulting 2,560-byte BOOTX64.EFI had SHA-256
`8e5e2987ba2841c49e44c7c8cd207df4015d49ab6accb08b671a317715b81e01`.
QEMU TCG 10.0.13 reported `Not Ready` for the hard disk boot entry.
Use the same file with the direct EFI loader built using Omega
`67a11e155d7` and Silicon `99679b3`.

```sh
EFI="$CATHEDRAL/build/boot-harness/arrival/esp/EFI/BOOT/BOOTX64.EFI"
omega build --compare-tests --build-dir build/efi apps/efi/build.omg
build/efi/osemu_efi <"$EFI" 2>build/arrival.log || test "$?" = 1
grep '^EFI returned 0x8000000000000006 retired=' build/arrival.log
```

OsEmu returned the expected nonzero EFI status after 11,477 retired
instructions. The loader maps nonzero guest status to host exit 1.
Only the exact status line establishes this result.

The full kernel at the same Cathedral revision still requests
`allocation_bump`. Omega `f4935e5f837` supplies `allocation`. Changing
the dependency name in a disposable tree exposed the retired
`core/memory/extent.omg` import in `source/kernel/boot/uefi/main.omg`.
The unmodified current kernel did not reach EFI generation.

#### Cross-check with the December SDK

At fcfec051, the image tool itself imports
`{system}/arguments/arguments.omg`, unavailable with Omega 1b54846801d.
Use the kernel tool built with f4935e5f837 above, but pass the compiler
and library from 1b54846801d to its `--build` command. The builder's
self-test passed. Kernel publication stopped at
`source/kernel/arch/isa/x86_64/interrupts/entry.omg:10` because this
SDK lacks `{std}/calling/calling.omg`. It has the older flat layout.
The kernel tree also imports both the older extent API and newer
region, backing and resident APIs. Keep the full-kernel result below
attached to its archived source revision until a compatible build
produces an EFI image for the current kernel.

### Cold firmware return from GPT

Use the same EFI application and a matched OVMF CODE and VARS pair.
The Linux x86-64 run used the 4 MiB pair with SHA-256 digests
`624e06de18b4fa535e90db7160d00d3d07d206422b89999bf1e27d920264e4e0`
and `5d2ac383371b408398accee7ec27c8c09ea5b74a0de0ceea6513388b15be5d1e`
respectively. Use a fresh output directory. QEMU continues to the
firmware shell, so stop it after the status line.

```sh
omega build --compare-tests --build-dir build/esp tools/esp/build.omg
omega build --compare-tests --build-dir build/reset apps/reset/build.omg
D=$(mktemp -d build/arrival.XXXXXX)
build/esp/osemu_esp <"$EFI" >"$D/arrival.raw"
build/reset/osemu_reset --ram=256 --progress=10000000 --steps=3000000000 \
  '--dialog=Not Ready' "$VARS" "$D/arrival.raw" <"$CODE" \
  >"$D/cold.serial" 2>"$D/cold.log"
cp "$VARS" "$D/vars.fd"
timeout -k 5 180 "$QEMU" -machine pc,accel=tcg,smm=off -cpu Haswell \
  -m 256 -nic none -vga std -display none -serial file:"$D/qcold.serial" \
  -monitor none -no-reboot -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file="$D/vars.fd" \
  -drive file="$D/arrival.raw",if=ide,index=0,format=raw,snapshot=on || test "$?" = 124
sed 's/OsEmu PIO Disk CATHEDRAL-LAB-DATA /QEMU HARDDISK QM00001 /g' \
  "$D/cold.serial" >"$D/normalized"
test "$(stat -c%s "$D/normalized")" = 438
cmp -n 438 "$D/normalized" "$D/qcold.serial"
```

All seven ESP tests passed. The disk SHA-256 was
`83dffcbf94392b5f48453124dfe36dc1c23fd38323dd7eab27620fbc8ee71b7f`.
With OsEmu `b1ad038` and Silicon `99679b3`, the last progress sample
before the stop was at 650 million steps. OsEmu exited 0. The entire
438-byte normalized prefix through the expected disk entry status
matched TCG, including the firmware screen control sequences.

## Current Cathedral APIC mode probe

The [standalone EFI probe](https://github.com/CathedralOS/Cathedral/blob/fcfec05182eb4f98b3d646d950f62b2b2030bed8/tools/checks/devices/edu-register/apic-mode/main.omg)
reads IA32_APIC_BASE with RDMSR (selector 0x1b). It returns EFI_SUCCESS
only for 0xfee00900, the bootstrap processor with xAPIC enabled at
0xfee00000. Every other value returns EFI_UNSUPPORTED. This checks CPU
state while boot services are available. It does not exercise interrupt
delivery or the kernel.

Use the unmodified Cathedral fcfec051 checkout for `CATHEDRAL` and
the **guest** compiler and matching library from Omega 1b54846801d.
That SDK supports the probe's original UEFI import paths and its
checked MSR read. Keep the host tools on their development SDK.
Use the same CODE, VARS and QEMU as the GPT arrival check above.

```sh
D=$(mktemp -d build/apic.XXXXXX)
OMEGA_LIBRARY_ROOT="$GUEST_LIB" "$GUEST_OMEGA" build --target uefi_x86_64 \
  --build-dir "$D/guest" "$CATHEDRAL/tools/checks/devices/edu-register/apic-mode/build.omg"
EFI="$D/guest/omega-program.exe"
build/efi/osemu_efi <"$EFI" 2>"$D/direct.log" || test "$?" = 1
grep '^EFI returned 0x8000000000000003 retired=' "$D/direct.log"
build/esp/osemu_esp <"$EFI" >"$D/apic.raw"
build/reset/osemu_reset --ram=256 --progress=10000000 --steps=1100000000 \
  '--dialog=BdsDxe: starting Boot0000 "UiApp"' "$VARS" "$D/apic.raw" <"$CODE" \
  >"$D/cold.serial" 2>"$D/cold.log"
cp "$VARS" "$D/vars.fd"
timeout -k 5 180 "$QEMU" -machine pc,accel=tcg,smm=off -cpu Haswell \
  -m 256 -nic none -vga std -display none -serial file:"$D/qcold.serial" \
  -monitor none -no-reboot -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file="$D/vars.fd" \
  -drive file="$D/apic.raw",if=ide,index=0,format=raw,snapshot=on || test "$?" = 124
sed 's/OsEmu PIO Disk CATHEDRAL-LAB-DATA /QEMU HARDDISK QM00001 /g' \
  "$D/cold.serial" >"$D/normalized"
test "$(stat -c%s "$D/normalized")" = 468
cmp -n 468 "$D/normalized" "$D/qcold.serial"
```

The 1,536-byte EFI and 64 MiB disk had SHA-256 digests
`c9869cc9651c5b305af82b89c07f9529fa512ab120c94a31d962b1d0b9cf0de7`
and `fd5f759acd45eb4c09cd569b239a8bc648da5e4a71157650c905e4ea5083d664`.
The direct loader from the arrival check uses an APIC-disabled CPU.
It returned EFI_UNSUPPORTED after 79 retired instructions, providing
a negative control. The reset runner enables the local APIC.

The cold run used the reset code from OsEmu e92700c and Silicon
dd8ce9b. Both OsEmu and QEMU TCG 10.0.13 started the disk entry and
returned to the OVMF UI without a failed-start line. This is the
firmware's success path. OVMF does not print a numeric success code.
OsEmu exited 0 after the 650-million-step progress sample. All 468
normalized serial bytes through the UiApp marker matched TCG. Stop
QEMU once that marker appears or let the timeout stop it in the menu.

## Linux x86-64 kernel replay and cold timing

Use the build instructions above with the following archived sources.
The kernel and builder source trees matched the Git archive. This
profile exercises the older kernel independently of the current
firmware entry check.

| Component | Revision |
| --- | --- |
| Cathedral | d01215f64b54ce8514bf9e3b31e00ef7e2f64879 |
| Guest Omega and library | 1b54846801d4ff2e1ac0455d5722eb91abae9dc9 |
| Host Omega | 67a11e155d7 |
| Silicon | 38fcd85 |
| OsEmu | 2ba57b6 (direct), 9ece6b0 with the PC grant changes from 2ba57b6 (reset) |

The kernel builder passed its self-test. The EFI and 64 MiB GPT disk
SHA-256 digests were respectively
`02a497edc1823ca8aaf9a35444b6eee16f10fed7b5db7ebdc77bf773c05ea9ac`
and `d4ef68a18f6bfd4fcc0c8a28a4bcb80504d4a260fe7b6ded827832fcfb533fba`.
Use the 4 MiB OVMF pair above. Set EFI to the built omega-program.exe,
CODE and VARS to firmware paths and QEMU to qemu-system-x86_64.

```sh
D=$(mktemp -d build/cathedral.XXXXXX)
omega build --compare-tests --build-dir build/boot-check tools/boot-check/build.omg
build/esp/osemu_esp <"$EFI" >"$D/kernel.raw"
build/efi/osemu_efi <"$EFI" >"$D/direct.serial" 2>"$D/direct.log"
build/reset/osemu_reset --ram=256 --steps=3000000000 "$VARS" "$D/kernel.raw" \
  <"$CODE" >"$D/cold.serial" 2>"$D/cold.log"
cp "$VARS" "$D/vars.fd"
rc=0
"$QEMU" -machine pc,accel=tcg,smm=off -cpu Haswell -m 256 -nic none \
  -vga std -display none -serial file:"$D/tcg.serial" -monitor none -no-reboot \
  -device isa-debug-exit,iobase=0xf4,iosize=4 \
  -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file="$D/vars.fd" \
  -drive file="$D/kernel.raw",if=ide,index=0,format=raw,snapshot=on || rc=$?
test "$rc" = 33
for mode in direct cold tcg; do
  sed -n '/Hello from Omega/,$p' "$D/$mode.serial" >"$D/$mode.guest"
  build/boot-check/boot_check --full <"$D/$mode.guest" || exit 1
done
build/reset/osemu_reset --ram=256 --save-at=840000000 "$VARS" "$D/kernel.raw" \
  <"$CODE" >"$D/guest.osfc" 2>"$D/save.log"
build/reset/osemu_reset --ram=256 --load --steps=100000000 \
  <"$D/guest.osfc" >"$D/resume.serial" 2>"$D/resume.log"
sed -n '/Hello from Omega/,/Mapping checked/p' "$D/save.log" >"$D/rejoined"
cat "$D/resume.serial" >>"$D/rejoined"
cmp "$D/cold.guest" "$D/rejoined"
grep 'debug exit 0x10 retired=0x00000000304c879d' "$D/resume.log"
```

All three passed 27/27 through the Ring 3 fault. Only the owned-memory
line differed, reporting 223 MiB directly, 168 MiB from OsEmu reset and
167 MiB from TCG. Direct entry retired 159,646,518 instructions. The
118,801,016-byte checkpoint resumed after Mapping checked. Rejoining
the guest transcript gave identical bytes and both reset paths retired
810,321,821 instructions.

Time fresh processes through debug exit on CPU 4 with the other guests
on CPUs 0 and 1. Use fresh QEMU variables per trial. After the initial
validation runs, the order was OsEmu/TCG, TCG/OsEmu, OsEmu/TCG.
The cgroup recorded seven additional throttled periods. OsEmu took
25.897, 25.172 and 26.789 seconds. QEMU 10.0.13 took 3.509, 3.355 and
3.342 seconds. The median ratio was **7.72×**. All repeated OsEmu
transcripts matched including firmware output. All TCG guest
transcripts matched. This includes startup, OVMF, disk and kernel work.

### Firmware profile

Adding `--profile --progress=10000000` to the cold run produced
the same serial transcript. Of 13,718 samples, 6,109 were on page
0xfffcd000 and 1,177 on 0xfffcc000 with CR3 0x800000. Sample counts
reflect guest steps. They do not measure host cycles. The five
instructions of a byte copy at 0xfffcd875 accounted for at least
1,100 samples.

Compare three runners by replacing `--steps=3000000000` with
`--progress=10000000 --save-at=450000000` and saving checkpoint
stdout separately. A is the prior reset build, B also reads data
from the high CODE image within an authorized flash window, C
instead batches validated ascending MOV, INC, MOV, CMP, JNE loops.
Time one warmup of each then ABC, CAB and BCA on CPU 4. All 12
OSFC files and logs matched exactly. No new throttle periods occurred.

| Runner | Three wall times in seconds | Median |
| --- | --- | ---: |
| A | 13.074, 13.600, 13.265 | 13.265 |
| B | 12.837, 13.109, 12.194 | 12.837 |
| C | 13.108, 12.770, 12.348 | 12.770 |

The copy prototype needed a second loop recognizer and board clock
interface. Its median was only 67 ms below B. Keep it out of the
default path. Repeat complete GPT boots without progress logs, with
one B warmup followed by AB, BA and AB. A took 27.246, 25.516 and
25.616 seconds. B took 25.189, 25.243 and 24.933 seconds, improving
the median by 1.7%. Every serial and exit log matched the original
cold run. No new throttle periods occurred.
