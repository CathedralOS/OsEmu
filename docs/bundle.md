# A separately compiled Cathedral user program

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
