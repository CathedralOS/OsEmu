# FreeBSD 15.2 amd64 from the stock boot-only ISO

Run from the OsEmu root on Linux x86-64. Keep media, checkpoints and
captures under `build/freebsd`. The image contains the FreeBSD loader
and installer. A network installation would require additional payloads.

## Verify the input

Use the [official FreeBSD release directory](https://download.freebsd.org/releases/amd64/amd64/ISO-IMAGES/15.2/).
The two checks use the published SHA-256 values for the compressed
transfer and the guest-visible bytes.

```sh
mkdir -p build/freebsd
D=build/freebsd
ISO=$D/FreeBSD-15.2-RELEASE-amd64-bootonly.iso
BASE=https://download.freebsd.org/releases/amd64/amd64/ISO-IMAGES/15.2
curl -fsSL "$BASE/CHECKSUM.SHA256-FreeBSD-15.2-RELEASE-amd64" -o "$D/SHA256"
curl -fsSL "$BASE/FreeBSD-15.2-RELEASE-amd64-bootonly.iso.xz" -o "$ISO.xz"
(cd "$D" && grep 'bootonly.iso.xz)' SHA256 | sha256sum -c -)
xz -dk "$ISO.xz"
(cd "$D" && grep 'bootonly.iso)' SHA256 | sha256sum -c -)
```

Require both checks to pass before booting. The archive SHA-256 was
`3e95f9b1e3145b2c8af77a3551aa06f924604f9dfce668980c28c961ad76d0c9`.
The 551,546,880-byte ISO had SHA-256
`2ca5341a068df0be1e5f29fccf558403799693eb7466da22bddceda223bd6415`.

## Firmware

Use a matching SeaBIOS 1.16.3 and standard VGA ROM on both machines.
The [Debian comparison](debian.md#inputs) lists the tested ROM hashes.
Adjust the firmware directory for the local installation.

```sh
FW=/usr/share/seabios
ROM=$FW/bios-256k.bin
VGA=$FW/vgabios-stdvga.bin
omega run tools/vga-rom/build.omg <"$VGA" >"$D/video.prefix"
cat "$D/video.prefix" "$ROM" >"$D/display.rom"
omega build --build-dir build/reset apps/reset/build.omg
RUN=build/reset/osemu_reset
```

## Compare the BIOS boot

Use 1 GiB of RAM, one processor, the ATAPI CD and no hard disk or NIC.
The comparison used QEMU 10.0.13 TCG. Wait for the FreeBSD menu before
sending Escape. Increase the first delay if the host needs more time.

```sh
(
  sleep 3
  echo "screendump $D/qemu.ppm"
  echo "sendkey esc"
  sleep 1
  echo "screendump $D/qemu-esc.ppm"
  sleep 1
  echo quit
) | qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 -nic none \
  -vga std -serial file:"$D/qemu.serial" -nographic -boot order=d \
  -debugcon file:"$D/qemu.debug" -global isa-debugcon.iobase=0x402 \
  -bios "$ROM" -cdrom "$ISO" -no-reboot -monitor stdio >"$D/monitor.log"
"$RUN" --ram=1024 --steps=50000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/osemu.serial" 2>"$D/osemu.log"
```

QEMU reached `FreeBSD/x86 bootstrap loader, Revision 3.0`, read
`/boot/defaults/loader.conf` and displayed the autoboot countdown.
Escape printed `Exiting menu!` and opened the loader's `OK` prompt.

## Localize a BTX privilege transition

OsEmu's earlier run with Silicon `bac92d5` matched the first 248 QEMU
serial bytes through `Starting the BTX loade`. It then stopped at
`0008:94cb` on opcode `2f` (DAS) inside BTX's exception reporter.
Investigate the preceding IRETD first. To trace it on QEMU, add
`-d in_asm,cpu -dfilter 0x908c..0xa01c -D "$D/gdt.log"` to the
QEMU invocation above. Inspect the first `EIP=00000000` block in
the log. The CS and SS descriptors both have base `0xa000` and
limit `0xffffffff`. The next fetch is at linear address `0xa000`.
The user code issues `INT 0x30` at offset `0x1c` and enters
`0008:93ec` in a flat kernel code segment.

On OsEmu the following independent stops bracket that IRETD. A budget
exit is expected. These absolute steps depend on the device and
scheduler revisions, so check the first CS and IP before comparing.

```sh
for N in 6991850 6991851 6991877
do
  "$RUN" --ram=1024 --steps="$N" --map-iso "$ISO" \
    <"$D/display.rom" >"$D/$N.serial" 2>"$D/$N.log"
  tail -7 "$D/$N.log"
done
```

| Stop | CS:EIP | SS:ESP | Flags |
| --- | --- | --- | --- |
| Before IRETD | `0008:90d1` | `0010:17ec` | `0006` |
| Earlier OsEmu after IRETD fault | `0008:9184` | `0010:17dc` | `0006` |
| QEMU after IRETD | `002b:0000` | `0033:94c00` | `0202` |
| OsEmu with Silicon `81df3f9` after IRETD | `002b:0000` | `0033:94c00` | `0202` |
| Both after INT 0x30 | `0008:93ec` | `0010:17ec` | `0002` |

The OsEmu diagnostic prints linear `rip=0xa000` for the first user fetch.
QEMU prints the offset EIP and the CS base separately. The third stop at
step 6,991,877 verifies the return to the flat kernel code segment.

The revised run used Omega `67a11e155d7`, Silicon `81df3f9` and OsEmu
runner sources corresponding to `c8b9b27`. At 50 million steps
OsEmu reached `FreeBSD/x86 bootstrap loader, Revision 3.0` and returned
1 with `budget exhausted`. The first 311 serial bytes matched QEMU.
QEMU listed a floppy drive and 1,047,424 kB of available extended memory.
OsEmu omitted that drive and reported 1,047,548 kB. Both reported the same
INT 13h hook at `0xf43fe`.

## Boot menu and kernel loading

Two longer cold runs used the same ISO and 1 GiB configuration. The
first sends Escape (set 2 scan code 118) while the timer is still
counting down. The second lets it expire. Both commands should return 1
with `budget exhausted` in the log. Check the exit reason before using
the captures.

```sh
"$RUN" --ram=1024 --map-iso "$ISO" \
  '--frame=150000000,140000000:key:118:0:1,141000000:key:118:0:0' \
  <"$D/display.rom" >"$D/esc.ppm" 2>"$D/esc-frame.log"
cmp -l "$D/qemu-esc.ppm" "$D/esc.ppm" | wc -l
"$RUN" --ram=1024 --progress=10000000 --steps=250000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/250m.serial" 2>"$D/250m-steps.log"
```

The interactive run reached the same `OK` prompt as QEMU. The two
720 × 400 PPMs differed in 54 RGB channel bytes. The only changed
pixels were the 9 × 2 cursor immediately after the prompt at zero-based
x = 27–35, y = 397–398. OsEmu drew the cursor and QEMU showed black
in that capture. Cursor visibility can depend on capture time.

With no key input the loader selected **Boot Installer** and printed
`Loading kernel...`, `/boot/kernel/kernel text=0x18dc68` and
`text=0xe79d1c`. At 250 million steps the guest was still in the
32-bit loader at linear IP `0x35766`, CS `0x2b`, SS `0x33`.
This run did not establish kernel entry or installer userspace.

## Checkpoint the privilege transition

Silicon `81df3f9` could run the loader in its non-flat user segments
but rejected a checkpoint during the menu at step 140,000,000 with
`unsupported OSFC processor state`. Silicon `52904e5` accepts the
cached 32-bit bases. It still requires valid ring 3 selectors,
32-bit stack and code segments and a full code segment limit.

```sh
for N in 6991851 6991877
do
  "$RUN" --ram=1024 --save-at="$N" --map-iso "$ISO" \
    <"$D/display.rom" >"$D/$N.osfc" 2>"$D/save$N.log"
done
"$RUN" --ram=1024 --load --save-at=26 --map-iso "$ISO" \
  <"$D/6991851.osfc" >"$D/restored.osfc" 2>"$D/restored.log"
cmp "$D/6991877.osfc" "$D/restored.osfc"
"$RUN" --ram=1024 --save-at=140000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/menu.osfc" 2>"$D/menu-fix.log"
"$RUN" --ram=1024 --load --map-iso "$ISO" \
  '--frame=10000000,0:key:118:0:1,1000000:key:118:0:0' \
  <"$D/menu.osfc" >"$D/esc-replay.ppm" 2>"$D/esc-replay.log"
cmp "$D/esc.ppm" "$D/esc-replay.ppm"
```

Both comparisons passed with the `c8b9b27` runner sources and Silicon
`52904e5`. First, restoring the user-mode checkpoint and executing 26
more steps produced the exact cold checkpoint after the interrupt gate
returned execution to kernel mode. Its SHA-256 was
`8ee2cae32879a6ff3200ae08355bc986218140d9087db2c324a7aac8dbdb3bdf`.
Second, restoring the menu and injecting Escape reproduced the entire
cold OsEmu frame byte for byte. The replayed frame command also exited
1 with `budget exhausted`.

## Enter the 64-bit kernel

Resume the menu without pressing Escape. Use 1 GiB RAM and the same
ISO and display ROM. A run on OsEmu `b9ccd88` with Silicon `3c0ced5`
produced a checkpoint at step 720,000,000 with SHA-256
`28cd372045f76191534d0e9c99a5671a2551cbe59b7909ef41e2b20173dda535`.
The loader had finished the kernel and reported missing optional files
`/etc/hostid` and `/boot/entropy`.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=580000000 --map-iso "$ISO" \
  <"$D/menu.osfc" >"$D/720m.osfc" 2>"$D/720m.log"
"$RUN" --ram=1024 --load --progress=1000000 --steps=50000000 --map-iso "$ISO" \
  <"$D/720m.osfc" >"$D/kernel.serial" 2>"$D/kernel.log"
```

The old processor stopped at `ea 36 1e 03 00 08 00` at linear
`0x31e2f`. To trace the switch on QEMU, use the BIOS boot command
above with no keyboard input. Add
`-d in_asm,cpu -dfilter 0x31e20..0x31e3f -D "$D/jump.log"`.
Wait for kernel entry, then issue `xp /3gx 0x7500a` at the monitor.
QEMU showed a GDT base of `0x7500a` and code descriptor
`0x0020980000000000` at selector 8. The limit field is zero.
The jump entered 64-bit code at RIP `0x31e36` with EFER `0x500`.

Silicon `2e6313f` with OsEmu `b9ccd88` entered long mode at the same
RIP. By step 722,000,000 it was executing at `0xffffffff80b7c3a4`.
By step 724,000,000 CR3 had changed from `0x72000` to `0x2674000`.
The 50-million-step slice returned 1 with `budget exhausted`, CS
`0x20`, SS `0x28` and RIP `0xffffffff8110717f`.

The integrated run with OsEmu `36db48d` and Silicon `856b6f8` continued
from the same 720-million-step checkpoint. These stops permit shorter
replays of later kernel initialization.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=150000000 --map-iso "$ISO" \
  <"$D/720m.osfc" >"$D/870m.osfc" 2>"$D/870m.log"
"$RUN" --ram=1024 --load --progress=10000000 --save-at=240000000 --map-iso "$ISO" \
  <"$D/870m.osfc" >"$D/1110m.osfc" 2>"$D/1110m.log"
```

At step 870,000,000 the kernel had installed its own IDT and enabled
interrupts. The display had changed from 720 × 400 text to 640 × 480
planar graphics. At step 1,110,000,000 the kernel was still executing.
The next stop on Silicon `856b6f8` was the F2-prefixed MOVSB at
`0xffffffff810e2d36` with RCX 3 and RSI `0xfffff800000b0000`.

To compare the byte copy with QEMU TCG, boot the same ISO without
keyboard input and use `-d in_asm,cpu -dfilter 0xffffffff810e2d18..0xffffffff810e2d42 -D "$D/movs.log"`.
QEMU decoded `f2 a4` at the same RIP and reached `0xffffffff810e2d38`
with RCX zero. Silicon `a7b4e99` recognizes the repeated transfer.
Reading the source address also exercises the inactive region of the
[VGA aperture](../devices/vga/).

The [planar renderer](../devices/vga/#planar-scanout) introduced in
`99832e4` exposes the FreeBSD kernel console from either checkpoint.

```sh
"$RUN" --ram=1024 --load --frame=1 --map-iso "$ISO" \
  <"$D/1110m.osfc" >"$D/kernel.ppm" 2>"$D/kernel-frame.log"
```

Require status 1 with `budget exhausted`. The 640 × 480 frame shows
HPET, PCI, ATA and PS/2 device initialization. QEMU selected 720 × 400
text in this configuration. The 16-color probe compares identical
modes independently of those firmware choices.
