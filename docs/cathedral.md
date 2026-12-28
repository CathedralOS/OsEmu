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
qemu-system-x86_64 -machine q35 -cpu Haswell -accel tcg -smp 1 -m 256M -display none -serial file:build/reference/serial.log -monitor stdio -no-reboot -net none -drive if=pflash,format=raw,readonly=on,file=/opt/homebrew/share/qemu/edk2-x86_64-code.fd -drive if=pflash,format=raw,file=build/reference/vars.fd -drive format=raw,file=fat:rw:build/reference/esp
```

Quit the monitor after the final guest line. The reference run reached
`Ring-3 fault ok` on QEMU 11.0.2. Remove the OVMF banner before passing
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
