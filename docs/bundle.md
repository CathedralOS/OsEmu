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
secondary ATA channel and keeps guest writes in memory. Use
[`--disk-out`](#export-the-guest-disk-and-boot-it-again) to retain them.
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

## Cold boot the desktop

Use the [reset and ESP tools](../README.md) with the archived
[kernel smoke image](cathedral.md#build-the-guest) and the stock
bundle and disk above. For this run the kernel SHA-256 was
`3fa8512206ad3f94ab21b44f97d477fe1db127e25a470136b4866f23a093ef98`.
Set `CODE` and `VARS` to the OVMF files in the
[reset lab](reset-frame.md).

```
build/esp/osemu_esp "$STOCK/esp/EFI/CATHEDRAL/BUNDLE.BIN" \
  < build/guest/out/omega-program.exe > "$OUT/desktop.raw"
build/reset/osemu_reset --frame=6000000000 --secondary "$STOCK/guest.raw" \
  "$VARS" "$OUT/desktop.raw" < "$CODE" > "$OUT/cold.ppm" 2> "$OUT/cold.log"
"$BIN/runner/omega-program" --check-ppm "$OUT/cold.ppm" \
  "$CATHEDRAL/source/platform/libraries/bitmap-font/font.hex" "$OUT/cold.png" \
  'text:464,412,ffffff,NEW USER'
```

For a reference with the same two disks and firmware, start QEMU as
follows. At the monitor, run `screendump reference.ppm` after the serial
log reports `Cathedral desktop: ready; choose a user`, then `quit`.

```
cp "$VARS" "$OUT/desktop-vars.fd"
qemu-system-x86_64 -machine pc -cpu Haswell -accel tcg -smp 1 -m 256M \
  -display none -serial file:"$OUT/cold-ref.serial" -monitor stdio -no-reboot -net none \
  -device isa-debug-exit,iobase=0xf4,iosize=4 \
  -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file="$OUT/desktop-vars.fd" \
  -drive if=none,id=esp,format=raw,snapshot=on,file="$OUT/desktop.raw" \
  -device ide-hd,drive=esp,bus=ide.0,unit=0,serial=CATHEDRAL-LAB-DATA \
  -drive if=none,id=volume,format=raw,snapshot=on,file="$STOCK/guest.raw" \
  -device ide-hd,drive=volume,bus=ide.1,unit=0,serial=CATHEDRAL-LAB-DATA
cmp reference.ppm "$OUT/cold.ppm"
```

The generated primary disk SHA-256 was
`f5d4e35f04f6db535150fd5ef6bbf4b4ccabef4365ce7ab5fa34392c01a90034`.
OsEmu reached the picker, then stopped at the requested budget with
status 1 and `0x15f1f3377` retired instructions. All 27 lines beginning
with `Cathedral` matched QEMU after sorting. The checker read NEW USER
and the entire PPM matched both QEMU and the synthetic frame above.

With [AC’97](../devices/ac97/), the same desktop reached the picker
without `Cathedral desktop: audio stopped`. Pass `--ac97` before
`--frame` and add `-audiodev none,id=silent -device AC97,audiodev=silent,addr=05.0`
to the reference command. Both captures matched all 2,359,312 bytes
of the original picker. The picker did not start PCM playback.

## Cold boot the audio lab

Use the same kernel and OVMF files. Run the
[user builder](#build-the-user-image) for `platform/drivers/ac97/native`,
`platform/services/audio/native` and `distribution/lab/audio/native`
under `$CATHEDRAL/source`. Build the budgets tool as for the session
bundle. The [audio profile](https://github.com/CathedralOS/Cathedral/blob/9e8e288a/tools/boot/profiles/audio.json)
starts seven processes. It reuses the lab ELF for the initial process
and four producers.

```
"$BIN/budgets/omega-program" --plan-startup "$CATHEDRAL/tools/boot/profiles/audio.json" > "$OUT/audio.spec"
```

Append these paths to `audio.spec`.

```text
CATHEDRAL_INIT_ELF=build/omega-user/distribution/lab/audio/native/program.elf
CATHEDRAL_LAUNCH_0_ELF=build/omega-user/platform/drivers/ac97/native/program.elf
CATHEDRAL_LAUNCH_1_ELF=build/omega-user/platform/services/audio/native/program.elf
CATHEDRAL_LAUNCH_2_ELF=build/omega-user/distribution/lab/audio/native/program.elf
CATHEDRAL_LAUNCH_3_ELF=build/omega-user/distribution/lab/audio/native/program.elf
CATHEDRAL_LAUNCH_4_ELF=build/omega-user/distribution/lab/audio/native/program.elf
CATHEDRAL_LAUNCH_5_ELF=build/omega-user/distribution/lab/audio/native/program.elf
```

Package and run with just one PIIX disk. Repeat with a checkpoint
inside playback.

```
(cd "$CATHEDRAL" && "$BIN/bundle/omega-program" "$OUT/audio.spec" "$OUT/audio.bin")
build/esp/osemu_esp "$OUT/audio.bin" < build/guest/out/omega-program.exe > "$OUT/audio.raw"
build/reset/osemu_reset --ac97 --steps=8000000000 "$VARS" "$OUT/audio.raw" \
  < "$CODE" > "$OUT/audio.serial" 2> "$OUT/audio.log"
build/reset/osemu_reset --ac97 --steps=6000000000 \
  '--save-dialog=phase1 dual+system nested zero-copy playback ok' "$VARS" "$OUT/audio.raw" \
  < "$CODE" > "$OUT/audio.osfc" 2> "$OUT/save.log"
build/reset/osemu_reset --load --steps=6000000000 \
  < "$OUT/audio.osfc" > "$OUT/resume.serial" 2> "$OUT/resume.log"
```

For the QEMU check use the cold desktop command with AC’97, replace
`desktop.raw` with `audio.raw`, drop the volume drive and device,
and use `-monitor none`. Both machines completed all five phases,
printed `Cathedral audio: verified` and reached debug exit `0x10`.
That maps to process status 0 in OsEmu and 33 in QEMU 11.0.2.
The lab exercises shared playback, exclusivity, stalled and revoked
producers, DSP and stale DMA on teardown. Guest timing and underrun
counts differed between the two emulators.

This build used a prebuilt December 14 Omega compiler with the
[pinned guest library](cathedral.md#build-the-guest) for the lab
and reused the archived desktop driver and service. The ESP SHA-256
was `d29fa54335f3c1a06ae3bb58f8352bb714bc4fa560d6ce441975904d6da8f116`.
Two OsEmu `662f042` boots saved identical checkpoints at step 1,354,969,424
after eight buffers and 8,206 frames. Both uninterrupted and resumed
runs ended after 50 completed buffers, 51,328 stereo frames and
zero DMA faults with output digest `f6cd20213429da67`.

For a [desktop replay comparison](../apps/desktop/#compare-a-scheduled-run),
start with that phase-one checkpoint and
`PLAN=2000000,120000:key:28:0:1,190000:key:28:0:0`.
The headless runner, hidden desktop recording and OSIN replay all
saved identical bytes during the tenth buffer, SHA-256
`54d724858ff0c34c14b40667b4ae045dbedbda8937a8a8e4934acb1d3889384d`.

## Sign in and run Colors

Start with the fresh stock disk and bundle above. For these input
comparisons, both OsEmu and QEMU used the [original smoke kernel](cathedral.md#build-the-guest)
with SHA-256 `3fa8512206ad3f94ab21b44f97d477fe1db127e25a470136b4866f23a093ef98`.
The first pointer position is (40,40). Each PS/2 mouse event gives
relative X, relative Y with positive up, and the button mask. Each key
event gives the decimal scan set 2 code, extended flag and pressed flag.

| Click position | Action | Expected result |
| --- | --- | --- |
| (512,384) | Choose NEW USER | USER 1 appears |
| (436,384) | Choose USER 1 | The launcher opens |
| (390,720) | Open Colors | Blue surface |
| (158,208) | Click the surface and press Return | Orange surface and a guest storage commit |

Supply the entire event list as one argument. The first number is the
step limit. Each event begins with an absolute step number.

```
COLORS_INPUT=8050000000,\
4500000000:mouse:118:-86:0,4520000000:mouse:118:-86:0,\
4540000000:mouse:118:-86:0,4560000000:mouse:118:-86:0,\
4600000000:mouse:0:0:1,4620000000:mouse:0:0:0,\
5200000000:mouse:-76:0:0,5240000000:mouse:0:0:1,5260000000:mouse:0:0:0,\
6300000000:mouse:-46:-112:0,6320000000:mouse:0:-112:0,6340000000:mouse:0:-112:0,\
6400000000:mouse:0:0:1,6420000000:mouse:0:0:0,\
7200000000:mouse:-58:100:0,7220000000:mouse:-58:100:0,7240000000:mouse:-58:100:0,\
7260000000:mouse:-58:100:0,7280000000:mouse:0:112:0,\
7350000000:mouse:0:0:1,7370000000:mouse:0:0:0,\
7500000000:key:90:0:1,7520000000:key:90:0:0
build/efi/osemu_efi --frame="$COLORS_INPUT" \
  "$STOCK/esp/EFI/CATHEDRAL/BUNDLE.BIN" "$STOCK/guest.raw" \
  < build/guest/out/omega-program.exe > "$OUT/colors.ppm" 2> "$OUT/colors.log"
"$BIN/runner/omega-program" --check-ppm "$OUT/colors.ppm" - "$OUT/colors.png" \
  px:13,18,d18b35 px:1011,667,d18b35 px:43,53,e5e7eb px:192,122,ffcc44 \
  px:200,122,7755dd px:4,4,101827 px:512,676,101827
```

To repeat the clicks in the QEMU monitor, use `mouse_move DX DY` for
each move in the list, reversing the vertical sign. Use `mouse_button 1`
and `mouse_button 0` for a click. Wait for each new surface before moving
again. Use `sendkey ret 100` after the last click and wait for the second
`Cathedral objects heap: committed` line before taking the screenshot.

The 23-event run reached `Cathedral desktop: user matrix furnished`,
then launched Colors and reported two storage commits. All 57 lines
beginning with `Cathedral` matched the QEMU run when sorted. The seven
pixel checks passed and the entire saved scene matched QEMU. The host
disk retained its original digest.

For a separate capture of the launcher before starting Colors, use the
following nine events. Capture the QEMU reference with the cursor still
on the second click position (436,384).

```
build/efi/osemu_efi --frame=10000000000,\
7500000000:mouse:118:-86:0,7520000000:mouse:118:-86:0,\
7540000000:mouse:118:-86:0,7560000000:mouse:118:-86:0,\
7600000000:mouse:0:0:1,7620000000:mouse:0:0:0,\
8400000000:mouse:-76:0:0,8440000000:mouse:0:0:1,8460000000:mouse:0:0:0 \
  "$STOCK/esp/EFI/CATHEDRAL/BUNDLE.BIN" "$STOCK/guest.raw" \
  < build/guest/out/omega-program.exe > "$OUT/launcher.ppm" 2> "$OUT/launcher.log"
"$BIN/runner/omega-program" --check-ppm "$OUT/launcher.ppm" - "$OUT/launcher.png" \
  px:322,708,88ccff px:454,721,83f3dc px:562,720,9ad6f6 px:4,4,101827
```

Both captures ended with status 1 at the step limit. The corresponding
QEMU 11.0.2 and OsEmu PPM files matched byte for byte.

| PPM | Bytes | SHA-256 for this build |
| --- | ---: | --- |
| Launcher | 2,359,312 | `bd46d578f5bd15ea0a8dcb6ac9cd9a398616d0bd0b89b5eceda29109caaf3ed8` |
| Colors after Return | 2,359,312 | `ae6de72155245aaa9f2a4db86d4e3a941867babd94806b8b01b10e88b3f8932e` |

## Export the guest disk and boot it again

`--disk-out=STEPS` accepts the same event list as `--frame`. It writes
the complete raw ATA disk to standard output, with all diagnostics and
guest text on standard error. It requires both image paths. Redirect
to a **new file**. Redirecting to the input file would truncate it
before OsEmu starts.

Use `COLORS_INPUT` from the preceding section and start from the fresh
stock disk. This runs the guest again with the same input schedule.

```
build/efi/osemu_efi --disk-out="$COLORS_INPUT" \
  "$STOCK/esp/EFI/CATHEDRAL/BUNDLE.BIN" "$STOCK/guest.raw" \
  < build/guest/out/omega-program.exe > "$OUT/saved.raw" 2> "$OUT/save.log"
"$CATHEDRAL/build/host/volume-cli/omega-program" verify-guards \
  "$STOCK/guest.raw" "$OUT/saved.raw" 4096 33554432
```

Check for both storage commits and the expected `budget exhausted` line
before reusing the export. A guest that stops early can also produce a
disk. A rejected image or output error returns 2. Discard partial output
on any write error. This saves only disk sectors, including the two
4 KiB guards. A new boot starts with fresh CPU, memory and device state.

For an independent comparison, copy the fresh disk to a disposable
`build/reference/colors.raw`. In the QEMU disk arguments point
`file=` at this copy and remove `snapshot=on,`. Repeat the four clicks
and Return from the Colors run with the same kernel, then quit QEMU
before comparing the disks.

```
cmp "$OUT/saved.raw" build/reference/colors.raw
"$CATHEDRAL/build/host/volume-cli/omega-program" inspect-hierarchy \
  "$OUT/saved.raw" 4096 33554432
```

The OsEmu export matched all 33,562,624 bytes of QEMU's modified disk.
Both had SHA-256 `9783b2f6c2b295867df208852ff2bbe5e16e566e130409e213687cd5f8486ba2`.
The guard check passed. The hierarchy grew from 90 to 179 objects,
including User 1 at 91, its Colors realm at 94 and a stored record
under Colors at 179. The original disk digest was unchanged.

### Reopen the saved account

First capture the picker after a fresh boot with the exported disk.

```
build/efi/osemu_efi --frame=4500000000 \
  "$STOCK/esp/EFI/CATHEDRAL/BUNDLE.BIN" "$OUT/saved.raw" \
  < build/guest/out/omega-program.exe > "$OUT/users.ppm" 2> "$OUT/users.log"
"$BIN/runner/omega-program" --check-ppm "$OUT/users.ppm" \
  "$CATHEDRAL/source/platform/libraries/bitmap-font/font.hex" "$OUT/users.png" \
  'text:400,412,ffffff,USER 1'
```

Then boot the same export and click USER 1 at (436,384) and Colors at
(390,720). Leave the app untouched. This schedule has no key presses,
account creation or color change.

```
build/efi/osemu_efi --frame=7200000000,\
5000000000:mouse:99:-86:0,5020000000:mouse:99:-86:0,\
5040000000:mouse:99:-86:0,5060000000:mouse:99:-86:0,\
5100000000:mouse:0:0:1,5120000000:mouse:0:0:0,\
6300000000:mouse:-46:-112:0,6320000000:mouse:0:-112:0,6340000000:mouse:0:-112:0,\
6400000000:mouse:0:0:1,6420000000:mouse:0:0:0 \
  "$STOCK/esp/EFI/CATHEDRAL/BUNDLE.BIN" "$OUT/saved.raw" \
  < build/guest/out/omega-program.exe > "$OUT/restored.ppm" 2> "$OUT/restored.log"
"$BIN/runner/omega-program" --check-ppm "$OUT/restored.ppm" - "$OUT/restored.png" \
  px:13,18,d18b35 px:1011,667,d18b35 px:43,53,e5e7eb px:192,122,ffcc44 \
  px:200,122,7755dd px:4,4,101827 px:512,676,101827
```

The USER 1 tile survived the reboot. Opening Colors restored the orange
surface without another storage commit. Both captures reached their
step limits and matched independent QEMU boots of the same disk contents
byte for byte. The 53 lines beginning with `Cathedral` in the Colors
reboot matched when sorted. The cursor ends over the launcher, so this
frame differs from the one taken immediately after saving.

| PPM | Bytes | SHA-256 for this build |
| --- | ---: | --- |
| Saved account picker | 2,359,312 | `b00967492766f577a3a3150678cccbc661d55937094c879e0613f295615a038f` |
| Reopened Colors | 2,359,312 | `25ff68ccc7f9145e65716675f8fd960c4cb9bd1a66a2c110cc5a2291b17ba938` |

### Reopen Colors through OVMF

Use the [cold desktop ESP](#cold-boot-the-desktop) with the same
exported disk. This run starts at reset and includes the firmware time
in the input schedule. A separate six-billion-step capture with no input
read USER 1 and matched the saved picker above.

```
build/reset/osemu_reset --frame=8800000000,\
6500000000:mouse:99:-86:0,6520000000:mouse:99:-86:0,\
6540000000:mouse:99:-86:0,6560000000:mouse:99:-86:0,\
6600000000:mouse:0:0:1,6620000000:mouse:0:0:0,\
7800000000:mouse:-46:-112:0,7820000000:mouse:0:-112:0,7840000000:mouse:0:-112:0,\
7900000000:mouse:0:0:1,7920000000:mouse:0:0:0 \
  --secondary "$OUT/saved.raw" "$VARS" "$OUT/desktop.raw" < "$CODE" \
  > "$OUT/reopened.ppm" 2> "$OUT/reopened.log"
cmp "$OUT/restored.ppm" "$OUT/reopened.ppm"
```

At the step limit the guest had retired `0x205af262d` instructions.
All seven pixel checks above passed. The frame matched the reopened
Colors reference and all 53 Cathedral lines matched the synthetic run
after sorting. The saved disk came from the earlier export.

## Linux x86-64 desktop replay

Build the [archived Linux guest](cathedral.md#linux-x86-64-kernel-replay-and-cold-timing)
with Cathedral d01215f6 and guest Omega 1b54846801d. Use the
[stock harness](#stock-desktop) with `linux_x86_64` in place of
`macos_arm64`. The harness prepared 20 guest programs and verified
1,486 records. Its BOOTX64.EFI matched the archived Linux smoke EFI.

Use the [cold desktop recipe](#cold-boot-the-desktop) with these
artifacts, the Linux EFI and the 4 MiB OVMF pair. Use a fresh copy
of VARS for QEMU 10.0.13 and `-machine pc,smm=off`. Keep both
disk overlays disposable. The OsEmu run used a22bba2, Silicon
8a5e1ff and Omega 67a11e155d7.

| Artifact | SHA-256 |
| --- | --- |
| BOOTX64.EFI | `02a497edc1823ca8aaf9a35444b6eee16f10fed7b5db7ebdc77bf773c05ea9ac` |
| BUNDLE.BIN | `97ac110f8cb3183a393f9f967d36fc577bfe220861036c34e166054dc3206322` |
| guest.raw | `2b8a9778689c6c755c7a8a1f5f709b7c6f4e9d6507f631806e02194c1919f19e` |
| desktop.raw | `ea339cf155abbb0ed6fbd7a46fe368f868a47e110bea339b021b40dda5bb5119` |
| Both picker frames | `1e75c03920e88b805f8992e05aea713b51780419c6798070529e44bf5e736370` |

At 6,000,000,000 steps OsEmu exited 1 at the frame budget with
0x16015c0a4 instructions retired. Both 2,359,312-byte PPMs passed
the NEW USER text check and matched exactly. All 27 Cathedral
lines matched after sorting. The last two readiness lines arrived
in opposite order.

On the shared Linux host with the default TCG clock, clicking NEW
USER created the USER 1 tile. Clicking USER 1 showed CANNOT OPEN.
The log reported `storage lost 0 ffffffffffffff92`, launch refusal,
then storage replacement. A second click after recovery produced
the same storage loss. Both input disks kept their original hashes.

### Resume through account creation and save

Use the same OsEmu build and inputs. Set RUN to osemu_reset and
start in a new output directory containing the Linux desktop.raw.

```sh
"$RUN" --progress=100000000 --save-at=6000000000 --secondary "$STOCK/guest.raw" \
  "$VARS" "$OUT/desktop.raw" <"$CODE" >"$OUT/picker.osfc" 2>"$OUT/picker.log"
"$RUN" --ram=256 --load --frame=1 <"$OUT/picker.osfc" >"$OUT/picker.ppm" || test "$?" = 1
```

Use each output as the next input. Each plan starts counting at
zero on restore. Require exit 0 from every save and 1 at each frame
budget. Keep the original disks detached during the restores.

```sh
"$RUN" --ram=256 --load --save-at="$PLAN" <"$OUT/$INPUT.osfc" \
  >"$OUT/$NAME.osfc" 2>"$OUT/$NAME.log"
"$RUN" --ram=256 --load --frame=1 <"$OUT/$NAME.osfc" >"$OUT/$NAME.ppm" || test "$?" = 1
```

| Input | Name | Plan |
| --- | --- | --- |
| picker | user | `700000000,0:mouse:118:-86:0,20000000:mouse:118:-86:0,40000000:mouse:118:-86:0,60000000:mouse:118:-86:0,100000000:mouse:0:0:1,120000000:mouse:0:0:0` |
| user | launcher | `1100000000,0:mouse:-76:0:0,40000000:mouse:0:0:1,60000000:mouse:0:0:0` |
| launcher | blue | `900000000,0:mouse:-46:-112:0,20000000:mouse:0:-112:0,40000000:mouse:0:-112:0,100000000:mouse:0:0:1,120000000:mouse:0:0:0` |
| blue | orange | `850000000,0:mouse:-58:100:0,20000000:mouse:-58:100:0,40000000:mouse:-58:100:0,60000000:mouse:-58:100:0,80000000:mouse:0:112:0,150000000:mouse:0:0:1,170000000:mouse:0:0:0,300000000:key:90:0:1,320000000:key:90:0:0` |

For a second QEMU control, restore a fresh VARS and fresh overlays.
Add `-icount shift=0,sleep=off -rtc clock=vm` and use the
[monitor input sequence](#sign-in-and-run-colors). Wait for each
surface before advancing. With this clock QEMU opened USER 1 and
launched Colors successfully. Compare complete PPM files with
`cmp`. All five images matched. The seven orange pixel checks passed.
Both logs reported two object heap commits. Concatenate the five
OsEmu logs in order. All 57 lines beginning with Cathedral matched
the QEMU serial capture after sorting.

| PPM | SHA-256 |
| --- | --- |
| user | `60e22ffd29601c109e7af4453162ff6257b54b227d1a75afa2e98b33b10b514a` |
| launcher | `bd46d578f5bd15ea0a8dcb6ac9cd9a398616d0bd0b89b5eceda29109caaf3ed8` |
| blue | `994bf92b2d12d4e227411e25d5cce42bdc2c743be6e8474bf249c7a2fad20b84` |
| orange | `ae6de72155245aaa9f2a4db86d4e3a941867babd94806b8b01b10e88b3f8932e` |

Repeat the 23 input events without the three intermediate saves.
Starting at picker.osfc, add 700,000,000 to the second plan's
event offsets, 1,800,000,000 to the third and 2,700,000,000 to the
fourth. Use 3,550,000,000 steps total.

```sh
PLAN=3550000000,\
0:mouse:118:-86:0,\
20000000:mouse:118:-86:0,\
40000000:mouse:118:-86:0,\
60000000:mouse:118:-86:0,\
100000000:mouse:0:0:1,\
120000000:mouse:0:0:0,\
700000000:mouse:-76:0:0,\
740000000:mouse:0:0:1,\
760000000:mouse:0:0:0,\
1800000000:mouse:-46:-112:0,\
1820000000:mouse:0:-112:0,\
1840000000:mouse:0:-112:0,\
1900000000:mouse:0:0:1,\
1920000000:mouse:0:0:0,\
2700000000:mouse:-58:100:0,\
2720000000:mouse:-58:100:0,\
2740000000:mouse:-58:100:0,\
2760000000:mouse:-58:100:0,\
2780000000:mouse:0:112:0,\
2850000000:mouse:0:0:1,\
2870000000:mouse:0:0:0,\
3000000000:key:90:0:1,3020000000:key:90:0:0
"$RUN" --ram=256 --load --save-at="$PLAN" <"$OUT/picker.osfc" \
  >"$OUT/continuous.osfc" 2>"$OUT/continuous.log"
cmp "$OUT/continuous.osfc" "$OUT/orange.osfc"
```

The complete machine images matched at step 9,550,000,000.
SHA-256 for both was
`2fbd5e027d755f0e9e148cf61b2d1b06af122ed44bfabe585c9ad27bd06c3bde`.

Extract the two [secondary disks](../tools/osfc/) separately.

```sh
build/osfc/osfc --secondary "$OUT/picker.osfc" >"$OUT/picker.raw"
cmp "$OUT/picker.raw" "$STOCK/guest.raw"
build/osfc/osfc --secondary "$OUT/orange.osfc" >"$OUT/orange.raw"
```

The picker disk matched the unmodified guest.raw. The saved orange
disk SHA-256 was
`aabc177ef84e612d5f1a21fbe91e5f0908f9ca93b4f89a8f8751dab54abdbbdc`.

### Reboot the exported Linux desktop disk

Start both machines with fresh firmware variables and orange.raw
as the secondary disk. Leave the checkpoints detached. Use the
same instruction-counted QEMU clock as for the save. Click USER 1
and then Colors. Do not select a color or press Return.

```sh
PLAN=8800000000,\
6500000000:mouse:99:-86:0,\
6520000000:mouse:99:-86:0,\
6540000000:mouse:99:-86:0,\
6560000000:mouse:99:-86:0,\
6600000000:mouse:0:0:1,\
6620000000:mouse:0:0:0,\
7800000000:mouse:-46:-112:0,\
7820000000:mouse:0:-112:0,\
7840000000:mouse:0:-112:0,\
7900000000:mouse:0:0:1,\
7920000000:mouse:0:0:0
"$RUN" --frame="$PLAN" --secondary "$OUT/orange.raw" "$VARS" \
  "$OUT/desktop.raw" <"$CODE" >"$OUT/reopened.ppm" 2>"$OUT/reopened.log" || test "$?" = 1
```

In the QEMU monitor send four `mouse_move 99 86` events before
the first click. After the launcher appears, send `mouse_move -46 112`
and two `mouse_move 0 112` events before the second click. Each
click uses `mouse_button 1` followed by `mouse_button 0`. Wait for
the launcher to finish painting even after the orange surface appears.

At 8,800,000,000 steps OsEmu retired 0x206a5c700 instructions
and reached the frame budget. All seven orange pixel checks passed.
The settled 1024 × 768 frame matched QEMU byte for byte with SHA-256
`25ff68ccc7f9145e65716675f8fd960c4cb9bd1a66a2c110cc5a2291b17ba938`.
Neither guest logged an object heap commit during this reboot.
Of 53 sorted Cathedral lines, 52 matched. One matrix budget was
`0009 001b 0011` in OsEmu and `0009 001c 0011` in QEMU.
This verifies persistence across a cold firmware reboot for the
archived guest. It does not establish identical scheduling.

### Reader pages on desktop reopen

Repeat the archived reboot with OsEmu 2dd5a3f and Silicon c6cee4f.
Replace the frame action with `--progress=100000000 --save-at=6500000000`.
Redirect stdout to pre.osfc. The checkpoint SHA-256 was
`7b8cbc51867b9afc9d3a780b726ddf06363d416a3a2b3f759aff79bcaad0db5a`.
Restore with `--ram=256 --load --frame="$PLAN" --map-osfc=pre.osfc`.
Use the same 11 mouse events with 6,500,000,000 subtracted from each
time and a limit of 2,300,000,000. Repeat twice with all events
delayed by 50,000,000 and 100,000,000 respectively, keeping that limit.
Concatenate the checkpoint log and each continuation separately.
Compare lines beginning with Cathedral after sorting.

All three frames matched the original orange PPM and both new QEMU
captures byte for byte. The original schedule reproduced the cold
retired count. The delayed runs retired 0x206a5bfab and 0x206a53a22.
All three sets of 53 guest lines matched the original OsEmu log.

The archived guest's
[reporter](https://github.com/CathedralOS/Cathedral/blob/d01215f64b54ce8514bf9e3b31e00ef7e2f64879/source/distribution/matrix/process/shared/probes/report.omg#L237)
prints private pages, reader pages and channels in hexadecimal.
Read the middle field of the budget after launch 4, before clicking
Colors. Also check reader pages on the earlier reclaimed line
following the picker exit. Use the same two disks and fresh variables
for each TCG reboot. Send the first movement at the user prompt
or after a delay, then wait for the launcher before selecting Colors.
Monitor input was paced by the host, so QEMU event steps are unknown.

| Run | After picker exit | After launch 4 | Following budget |
| --- | ---: | ---: | ---: |
| OsEmu, all three schedules | 0007 | 001b | 0009 |
| TCG 10.0.13, prompt | 0007 | 001c | 0009 |
| TCG 10.0.13, delayed | 0008 | 001c | 0009 |

The earlier count varied within QEMU. The launch 4 difference
persisted in every comparison. The common following budget and
matching pixels do not explain its cause. Trace reader grants and
releases by process before attributing it to a CPU or timer defect.
