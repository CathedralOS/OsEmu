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
