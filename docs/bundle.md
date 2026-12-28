# Cathedral user bundles

The [Cathedral kernel check](cathedral.md) also works with a supplied
`BUNDLE.BIN`. The guest reads it from `\EFI\CATHEDRAL\BUNDLE.BIN`, starts
the initial program after the eighth timer wake, and reports its return
status. This exercises a different path from the kernel's internal Ring 3
checks. The [hello workload](https://github.com/CathedralOS/Cathedral/blob/9e8e288a/source/distribution/lab/hello/native/main.omg)
checks zeroed private state, verifies its contents across 16 yields, then
writes 300 dots and a line of text in four calls.

## Build the user image

Use the same Cathedral and Omega revisions as the kernel. Set `GUEST_OMEGA`
and `GUEST_LIB` to the absolute compiler and library paths in
[the guest build](cathedral.md). Use a writable Cathedral checkout or
disposable copy as `CATHEDRAL`. It needs `source`, `tools/packaging` and
`tools/boot/image/bundle` from that revision. The user builder writes
under `$CATHEDRAL/build`.

Run from OsEmu. The host tools are Cathedral's Omega programs. Its
[user linker](https://github.com/CathedralOS/Cathedral/blob/9e8e288a/tools/packaging/user/linker/main.omg)
calls Clang and LLD for the existing x86-64 user runtime. Set `CLANG` and
`LD_LLD` to absolute paths to these executables. The verified ARM64 Mac
build used Apple Clang 17 and ELF LLD 20.1.8.

```
mkdir -p build/user-guest/bin
BIN="$PWD/build/user-guest/bin"
PKG="$CATHEDRAL/tools/packaging"
export OMEGA_LIBRARY_ROOT="$GUEST_LIB"
"$GUEST_OMEGA" build --build-dir "$BIN/builder" "$PKG/user/builder/build.omg"
"$GUEST_OMEGA" build --build-dir "$BIN/elf" "$PKG/component/elf/build.omg"
"$GUEST_OMEGA" build --build-dir "$BIN/packager" "$PKG/component/packager/build.omg"
"$GUEST_OMEGA" build --build-dir "$BIN/manifest" "$PKG/user/manifest/build.omg"
"$GUEST_OMEGA" build --build-dir "$BIN/linker" "$PKG/user/linker/build.omg"
"$GUEST_OMEGA" build --build-dir "$BIN/bundle" "$CATHEDRAL/tools/boot/image/bundle/build.omg"
"$BIN/bundle/omega-program" --self-test
"$BIN/builder/omega-program" build-user "$CATHEDRAL" "$GUEST_OMEGA" linux_x86_64 \
  "$CATHEDRAL/source/distribution/lab/hello/native" "$CLANG" "$LD_LLD" \
  "$BIN/packager/omega-program" "$BIN/elf/omega-program" \
  "$BIN/manifest/omega-program" "$BIN/linker/omega-program" "$GUEST_LIB"
```

The builder prints the path to `program.elf`. The intermediate
`libcathedral_hello_native.so` lacks the required entry and memory layout.
Packing it directly caused guest exit `0x11` after the timer checks.

## Pack and run

Save this composition as `build/user-guest/hello.spec`. Its ELF path is
relative to the packer's working directory.

```text
CATHEDRAL_INIT_ELF=build/omega-user/distribution/lab/hello/native/program.elf
CATHEDRAL_INIT_PRIVATE_PAGES=4
CATHEDRAL_INIT_SHARED_PAGES=3
CATHEDRAL_LAUNCH_COUNT=0
CATHEDRAL_IMAGE_COUNT=0
```

Use the kernel and `osemu_efi` built in [the kernel check](cathedral.md).
The synthetic EFI application takes the bundle path as its argument
and the PE32+ kernel on standard input.

```
OUT="$PWD/build/user-guest"
(cd "$CATHEDRAL" && "$BIN/bundle/omega-program" "$OUT/hello.spec" "$OUT/BUNDLE.BIN")
build/efi/osemu_efi "$OUT/BUNDLE.BIN" < build/guest/out/omega-program.exe \
  > "$OUT/hello.serial" 2> "$OUT/hello.log"
omega run --target windows_x86_64 tools/boot-check/build.omg -- --hello < "$OUT/hello.serial"
```

For a reference run, also copy the exact bundle into
`build/reference/esp/EFI/CATHEDRAL/BUNDLE.BIN` before launching the
[QEMU command](cathedral.md#reference-run). Use a fresh variables template.
The 27-line smoke checker expects a different ending. For this run,
require all four additional lines after `........Timer wakes 8`, with
300 dots immediately preceding the second line's text.

```text
Cathedral kernel: starting supplied initial program
hello from a separately compiled Omega program
Cathedral kernel: initial program stopped: Returned(0)
Cathedral kernel: user bundle exited ok
```

## Verified result

OsEmu returned 0 with both halt-only timer advancement and the current
active timer profile. QEMU 11.0.2 with
OVMF returned 33. Both guests wrote `0x10` to port `0xF4`. After removing
the OVMF banner, 28 of 29 serial lines matched exactly. The kernel owned
223 MiB under synthetic EFI and 167 MiB under OVMF. This run demonstrates
one supplied user program. It does not exercise the desktop.

| Artifact | Bytes | SHA-256 for this build |
| --- | ---: | --- |
| `program.elf` | 23,920 | `102b4f81c7d75b4f1f195d9030afc725f01fde28c78ece514170dfc40cd668d0` |
| `BUNDLE.BIN` | 24,192 | `91999f41d07fe9b9fb9588db3e9ade435e2772887cf9e0f86946cfe18a58d67e` |

## Nested session lab

The archived [session profile](https://github.com/CathedralOS/Cathedral/blob/9e8e288a/tools/boot/profiles/session.json)
starts six processes from three ELFs. It exercises the display and input
services with nested application surfaces. It needs no disk. Use the full
Cathedral checkout for this check.

Repeat the `build-user` command above for each of these directories in
place of `distribution/lab/hello/native`.

- `distribution/lab/compositor/native`
- `platform/services/display/native`
- `platform/services/input/native`

Generate the resource limits and process links from the profile. Build
Cathedral's scanout verifier with the guest compiler as well.

```
"$GUEST_OMEGA" build --build-dir "$BIN/budgets" "$CATHEDRAL/tools/boot/image/budgets/build.omg"
"$GUEST_OMEGA" build --build-dir "$BIN/runner" "$CATHEDRAL/tools/boot/qemu/build.omg"
"$BIN/budgets/omega-program" --plan-startup "$CATHEDRAL/tools/boot/profiles/session.json" > "$OUT/session.spec"
```

Append these six lines to `session.spec`. The launch order follows the
profile, including the compositor ELF used for three client roles.

```text
CATHEDRAL_INIT_ELF=build/omega-user/distribution/lab/compositor/native/program.elf
CATHEDRAL_LAUNCH_0_ELF=build/omega-user/platform/services/display/native/program.elf
CATHEDRAL_LAUNCH_1_ELF=build/omega-user/distribution/lab/compositor/native/program.elf
CATHEDRAL_LAUNCH_2_ELF=build/omega-user/distribution/lab/compositor/native/program.elf
CATHEDRAL_LAUNCH_3_ELF=build/omega-user/platform/services/input/native/program.elf
CATHEDRAL_LAUNCH_4_ELF=build/omega-user/distribution/lab/compositor/native/program.elf
```

Pack the six processes and capture the initial frame. Capture mode sends
the guest serial output and diagnostics to standard error. Keep the PPM
on standard output separate.

```
(cd "$CATHEDRAL" && "$BIN/bundle/omega-program" "$OUT/session.spec" "$OUT/session.bin")
build/efi/osemu_efi --frame=1600000000 "$OUT/session.bin" < build/guest/out/omega-program.exe \
  > "$OUT/session.ppm" 2> "$OUT/session.log"
"$BIN/runner/omega-program" --verify-session-ppm "$OUT/session.ppm" \
  "$CATHEDRAL/source/platform/libraries/bitmap-font/font.hex" "$OUT/session.png" \
  0,0,0 0,0,0 - - - 40,40 424,184 0 READY NONE
```

The lab waits for input indefinitely. The capture above returned status 1
with `budget exhausted` after the serial lines `Cathedral pointer: mouse
source ready` and `Cathedral session: ready`. Check those markers and the
verifier's exit status of 0. Budget exhaustion alone says nothing about
the guest's progress.

For comparison, place `session.bin` at the same EFI path as the hello
bundle. Use the [QEMU command](cathedral.md#reference-run) with
`-monitor stdio` and add `-device virtio-tablet-pci`. After the ready line
appears in the serial log, enter `screendump build/reference/session.ppm`
in the QEMU monitor, then `quit`. Compare with
`cmp "$OUT/session.ppm" build/reference/session.ppm`.

Cathedral's verifier accepted all 786,432 pixels. The complete PPM matched
the QEMU 11.0.2 capture byte for byte. This comparison covers the initial
scene before any keyboard or mouse input.

| Artifact | Bytes | SHA-256 for this build |
| --- | ---: | --- |
| `session.bin` | 473,968 | `3aba1cc3e034de56f23f994751b46ac06194ec43fa4037034c0752deab224c41` |
| `session.ppm` | 2,359,312 | `4feaa637f74996acaf526b989b10bbe72f28c758b57fc3fe716cd2593f36aa16` |

The separate `compositor.json` profile runs destructive recovery probes.
Both emulators passed its first two drawing checks, then the guest
reported `Returned(4)` and exited the kernel through port `0xF4` with
`0x10`. The final frames matched, but Cathedral's expected compositor
scanout failed at (80,160). Treat this workload as a failing guest test
even when the kernel reports `user bundle exited ok`.

## Stock desktop

The [distribution profile](https://github.com/CathedralOS/Cathedral/blob/9e8e288a/source/distribution/profile.json)
uses a separate ATA disk. Cathedral's Omega harness can stage the EFI
tree, the startup bundle and the seeded disk without starting QEMU.
It uses the same guest compiler and full Cathedral checkout as above.
Set `LLVM_BIN` to a directory containing both `clang` and `ld.lld`. The
host target here is for an ARM64 Mac. The two dashes occupy the QEMU
and OVMF path arguments, which `build-only` leaves unused.

```
"$GUEST_OMEGA" build --build-dir "$BIN/harness" "$CATHEDRAL/tools/boot/harness/build.omg"
"$BIN/harness/omega-program" --boot "$CATHEDRAL" "$GUEST_OMEGA" macos_arm64 \
  build-only 60000 256 - - "$GUEST_LIB" "$LLVM_BIN"
STOCK="$CATHEDRAL/build/boot-harness-rs/build-only"
```

This build prepared 20 programs and verified 1,486 records. Keep the
guard sectors in `guest.raw`. The first EFI argument is the startup
bundle, the second is the entire raw disk. OsEmu attaches it to the
secondary ATA channel and keeps guest writes in memory for this run.
Use the same kernel for both emulators. This run uses all three harness
outputs. Its kernel digest differs from the original
[smoke image](cathedral.md#build-the-guest).

```
build/efi/osemu_efi --frame=4500000000 "$STOCK/esp/EFI/CATHEDRAL/BUNDLE.BIN" \
  "$STOCK/guest.raw" < "$STOCK/esp/EFI/BOOT/BOOTX64.EFI" \
  > "$OUT/desktop.ppm" 2> "$OUT/desktop.log"
```

For the [reference run](cathedral.md#reference-run), copy the entire
`$STOCK/esp` tree into a fresh `build/reference/esp` and use
`-monitor stdio`. Add the following arguments. The snapshot keeps the
original disk unchanged.

```
-device isa-ide,id=cathedral-ata,iobase=0x170,iobase2=0x376,irq=15 \
-drive if=none,id=cathedral-data,format=raw,snapshot=on,file="$STOCK/guest.raw" \
-device ide-hd,drive=cathedral-data,bus=cathedral-ata.0,unit=0,serial=CATHEDRAL-LAB-DATA
```

Check for `Cathedral desktop: storage startup accepted` and
`Cathedral desktop: ready; choose a user`. After the picker appears,
use `screendump build/reference/desktop.ppm` and `quit` in the monitor.
The archived checker can read the NEW USER tile directly from the PPM.

```
"$BIN/runner/omega-program" --check-ppm "$OUT/desktop.ppm" \
  "$CATHEDRAL/source/platform/libraries/bitmap-font/font.hex" "$OUT/desktop.png" \
  'text:464,412,ffffff,NEW USER'
cmp "$OUT/desktop.ppm" build/reference/desktop.ppm
```

OsEmu reached the user picker, then returned 1 at the step limit.
Cathedral's checker read the NEW USER tile and the PPM matched all
2,359,312 bytes of the QEMU capture. Both runs emitted the same 27
`Cathedral` lines from user program startup through the picker. Services
can report readiness in a different order. Both runs reported
`Cathedral desktop: audio stopped`.

| Artifact | Bytes | SHA-256 for this build |
| --- | ---: | --- |
| Stock `BOOTX64.EFI` | 5,221,888 | `b95b2c519792df59a14d9a4af28558e023851c9c0f4d68c7e6abcaacdc4a6884` |
| Stock `BUNDLE.BIN` | 1,663,000 | `a37f36b0ea847d1c515b7fdd76f216b2b0fc9e17497405a8a600608b73f68157` |
| Fresh `guest.raw` | 33,562,624 | `c66be1c468a8efc4069a0fef2849effe5b4fcd8c8c272141c3b488960bbd4687` |
| Picker PPM | 2,359,312 | `1e75c03920e88b805f8992e05aea713b51780419c6798070529e44bf5e736370` |
