# Debian 13 netinst through SeaBIOS

OsEmu and QEMU TCG produced the same 640 × 480 Debian installer menu
after pressing Down to select **Install**. The guest started at the x86
reset vector and read the unmodified amd64 ISO through the emulated
ATAPI drive. This check covers BIOS boot, PS/2 input, display and
checkpoint restore. It stops before installing to a disk.

## Inputs

Run from the OsEmu checkout on Linux x86-64. The comparison used OsEmu
`2f2c0c1`, Silicon `c367b36`, Omega `67a11e155d7`, QEMU 10.0.13
and Debian SeaBIOS 1.16.3. Use the same system and VGA ROMs on both sides.
Keep the ISO, firmware and checkpoints under the ignored build directory.

The [Debian CD server](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/)
published the following SHA-512 in `SHA512SUMS`. If the current release
changes, obtain the same image from the [Debian CD archive](https://cdimage.debian.org/mirror/cdimage/archive/).

```sh
mkdir -p build/debian
D=build/debian
ISO=$D/debian-13.8.0-amd64-netinst.iso
echo "825d85a068532854f81c2d99a1890d8dfa969beeafd2ace976d86fb22ca5a3b0e4012f8b681682e668db3b883bd5f4e3dcdbdb2685f945a27aef0230558eaadb  $ISO" | sha512sum -c -
```

Require an `OK` result. The verified ISO contains 794,820,608 bytes.
Adjust the firmware directory below to the local QEMU installation.
The [VGA packer](seabios.md#add-a-vga-bios) adds a prefix that OsEmu
publishes through fw_cfg. QEMU loads the VGA ROM separately.

```sh
FW=/usr/share/seabios
ROM=$FW/bios-256k.bin
VGA=$FW/vgabios-stdvga.bin
omega build --build-dir build/reset apps/reset/build.omg
RUN=build/reset/osemu_reset
omega run tools/vga-rom/build.omg <"$VGA" >"$D/video.prefix"
cat "$D/video.prefix" "$ROM" >"$D/display.rom"
sha256sum "$ROM" "$VGA" "$D/display.rom"
```

| File | SHA-256 |
| --- | --- |
| bios-256k.bin | `fc6d2ea888862e6b26d53fb877ab712324726eb8f44eb6baf076c64a31f1c3fb` |
| vgabios-stdvga.bin | `88277c3ebff60fe83696d99d44b7eee4426112ee1763c87347c30a5b75781932` |
| display.rom | `6548bb23c854375636f6ad534d92f60c87d212b1f93be728347a90c5d56487ed` |

## Stop the countdown and select Install

Use one CPU, 512 MiB of RAM, the default PIIX controller and no hard disk.
Each save must exit 0. Resume with the same ISO. The step count and input
offsets on each restore start at zero relative to that checkpoint.

```sh
"$RUN" --ram=512 --progress=10000000 --save-at=50000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/boot.osfc" 2>"$D/boot.log"
"$RUN" --ram=512 --load --progress=10000000 --save-at=100000000 --map-iso "$ISO" \
  <"$D/boot.osfc" >"$D/150m.osfc" 2>"$D/150m.log"
"$RUN" --ram=512 --load --progress=10000000 \
  '--save-at=80000000,5000000:key:114:1:1,9000000:key:114:1:0' --map-iso "$ISO" \
  <"$D/150m.osfc" >"$D/earlydown.osfc" 2>"$D/earlydown.log"
"$RUN" --ram=512 --load --frame=1 --map-iso "$ISO" \
  <"$D/earlydown.osfc" >"$D/earlyshot.ppm" 2>"$D/earlyshot.log"
```

Check `boot.log` for `Booting from 0000:7c00` and
`ISOLINUX 6.04 20250413 ETCD`. The next log records VBE mode 4112.
The Down key uses extended set 2 scan code 114. Here the press and
release occurred at absolute steps 155,000,000 and 159,000,000.
The checkpoint at 230,000,000 occupied 3,584,400 bytes.
The frame command returns 1 with `budget exhausted` after one more
step. Check the reason in the log before using the image.

Input timing matters. Without the key, the menu at step 205,000,001
showed one second remaining before speech synthesis. Starting the key
sequence at step 205,000,000 was too late to reproduce the selection.
Avoid comparing countdown frames against a host wall-clock delay.

## Compare the screen with QEMU

```sh
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 512 -nic none \
  -vga std -serial file:"$D/qemu.serial" -nographic -boot order=d \
  -debugcon file:"$D/qemu.debug" -global isa-debugcon.iobase=0x402 \
  -bios "$ROM" -cdrom "$ISO" -no-reboot -monitor stdio
```

In the QEMU monitor, wait for the menu to appear and press Down before
the countdown expires. Allow the guest to redraw before capturing.
The reference run sent Down after three seconds and captured one
second later.

```
sendkey down
screendump build/debian/qemu-down.ppm
```

Use another terminal from the OsEmu root to compare the images.

```sh
cmp build/debian/earlyshot.ppm build/debian/qemu-down.ppm
sha256sum build/debian/earlyshot.ppm build/debian/qemu-down.ppm
```

Both P6 images contained 921,615 identical bytes with SHA-256
`70d4bcc6205b8d14c1ff9c9ef34da4123fc9b1452939f5caddf71d5335c938ce`.

## Inspect the boot arguments

Press Tab on the selected entry. The reference monitor received
`sendkey tab` one second after the Down capture. After another second
run `screendump build/debian/qemu-tab.ppm`, then `quit`.
In OsEmu, start from the selected entry and use set 2 scan code 13.

```sh
"$RUN" --ram=512 --load --progress=10000000 \
  '--save-at=15000000,0:key:13:0:1,4000000:key:13:0:0' --map-iso "$ISO" \
  <"$D/earlydown.osfc" >"$D/tab.osfc" 2>"$D/tab.log"
"$RUN" --ram=512 --load --frame=1 --map-iso "$ISO" \
  <"$D/tab.osfc" >"$D/tabshot.ppm" 2>"$D/tabshot.log"
cmp "$D/tabshot.ppm" "$D/qemu-tab.ppm"
```

The editor showed `/install.amd/vmlinuz` and `initrd=/install.amd/initrd.gz`.
The frame command again returned 1 with `budget exhausted`. Both images
had SHA-256 `c207015ff6b29af72478d383b0876b32089bdb04b8040b29a6d3a1d35124df5a`.
Capture before making any edits. This comparison does not exercise the
Linux kernel or installer userspace.

## Check continuity across restores

Reproduce the Tab checkpoint in a single cold run. The four keyboard
events now use absolute step counts from reset.

```sh
PLAN='245000000,155000000:key:114:1:1,159000000:key:114:1:0,230000000:key:13:0:1,234000000:key:13:0:0'
"$RUN" --ram=512 --progress=10000000 --save-at="$PLAN" --map-iso "$ISO" \
  <"$D/display.rom" >"$D/whole.osfc" 2>"$D/whole.log"
cmp "$D/whole.osfc" "$D/tab.osfc"
```

Both runs returned 0 and produced byte-identical 3,584,400-byte
checkpoints at step 245,000,000. Their SHA-256 was
`d1ffc1f38685858ca4c7a1681c0a11244a2a39a4ba0aeb60ffe7c08fdaa83ac0`.

As a negative control, passing the Alpine virt 3.22.2 x86-64 ISO instead
of the Debian ISO to the Tab frame command returned 2 with
`OSFC needs the original optical image` and produced zero image bytes.

## Start the text installer with an IDE disk

Use a fresh directory for the generated media. This experiment uses
1 GiB of RAM, a blank sparse 8 GiB primary disk with a 4 GiB write
budget, and PIIX DMA. The initial run used the PC and x86 changes in
OsEmu `fad3ac0` and Silicon `5b6bb27` with the bootstrap processor
from `5eb665f`. Keep each OSFC and OSAD pair together.

```sh
dd if=/dev/zero of="$D/ide-vars.fd" bs=65536 count=1 conv=excl
"$RUN" --ram=1024 --piix-dma --boot=cd --progress=10000000 \
  '--save-at=230000000,155000000:key:114:1:1,159000000:key:114:1:0' \
  --sparse=8,4096 --save-osad="$D/ide.osad" --map-iso "$ISO" "$D/ide-vars.fd" \
  <"$D/display.rom" >"$D/ide.osfc" 2>"$D/ide.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/ide.osad" \
  --map-iso "$ISO" <"$D/ide.osfc" >"$D/ide.ppm" 2>"$D/ide-frame.log"
"$RUN" --ram=1024 --load --progress=10000000 \
  '--save-at=1000000000,0:key:90:0:1,4000000:key:90:0:0' \
  --load-osad="$D/ide.osad" --save-osad="$D/kernel.osad" --map-iso "$ISO" \
  <"$D/ide.osfc" >"$D/kernel.osfc" 2>"$D/kernel.log"
```

For the QEMU reference create a disposable raw disk and use an overlay.

```sh
(set -C; : >"$D/new.raw") && truncate -s 8G "$D/new.raw" || exit 1
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 -nic none \
  -vga std -serial file:"$D/qide.serial" -display none -boot order=d \
  -bios "$ROM" -cdrom "$ISO" \
  -drive file="$D/new.raw",format=raw,if=ide,index=0,snapshot=on \
  -no-reboot -monitor stdio
```

Send `sendkey down 50` at the BIOS menu, wait for the redraw, then
`screendump build/debian/qide2.ppm`. This matched `ide.ppm` byte
for byte with SHA-256
`70d4bcc6205b8d14c1ff9c9ef34da4123fc9b1452939f5caddf71d5335c938ce`.
Send `sendkey ret 50` and wait for **Select a language**. The QEMU
reference reached the 1280 × 800 screen with English highlighted.

On OsEmu the Enter schedule loaded the kernel and initramfs via
SeaBIOS, switched to VGA mode 114 and entered long mode at
`0x100200`. The checkpoint at 1,230,000,000 steps had RIP
`0xffffffff98e8eb04` and no allocated hard disk pages.
