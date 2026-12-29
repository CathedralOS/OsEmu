# Boot Alpine and Ubuntu through SeaBIOS

This run starts at the x86 reset vector with a stock 256 KiB SeaBIOS ROM.
SeaBIOS discovers the PIIX IDE controller, reads the El Torito catalog
through the emulated ATAPI drive and starts the disc's ISOLINUX image at
`0000:7c00`. The guest supplies the interrupt handlers, bootloader and
Linux setup code. No EFI executable or boot sector is injected.

## Reproduce the prompt

Build from OsEmu with the matching Silicon checkout next door. The ROM
is the `bios-256k.bin` shipped with Homebrew QEMU 11.0.2. Adjust the two
local paths for other installations. Omit the VARS argument for this ROM.

```
omega build --build-dir build/reset apps/reset/build.omg
ROM=/opt/homebrew/share/qemu/bios-256k.bin
ISO=build/linux/alpine-virt-3.22.2-x86_64.iso
build/reset/osemu_reset --ram=128 --steps=40000000 '--dialog=boot:' \
  --map-iso "$ISO" < "$ROM" > build/prompt.serial 2> build/prompt.debug
```

The run returned zero at the first prompt. The debug log recorded
`Booting from 0000:7c00`. These are the SHA-256 checksums of the inputs
and the captured 257 bytes of COM1 output.

| File | SHA-256 |
| --- | --- |
| bios-256k.bin | `ae6f6aa973aaccc143f57aa960fb035fd9de4daee4ad0cd713322f8c259e7650` |
| alpine-virt-3.22.2-x86_64.iso | `b6c45d69829b1b0416ada798353805099d57b8bef9093b85a8319fe5373595d5` |
| prompt.serial | `a649b7d21a33ea39314aa89af9baef6ea74687c2e281eb9c1c94b18693d45322` |

## Compare with QEMU

```
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 128 -nic none \
  -vga none -serial file:build/qemu.serial -nographic -boot order=d \
  -debugcon file:build/qemu.debug -global isa-debugcon.iobase=0x402 \
  -bios "$ROM" -cdrom "$ISO" -no-reboot -monitor stdio
```

Type `quit` in the monitor after the boot prompt appears in the serial
file. The first 257 bytes matched with
`head -c 257 build/qemu.serial | cmp - build/prompt.serial`.
When allowed to time out, both machines produced exactly the same first
268 bytes, including the repeated `boot:boot:` prompt. OsEmu reports
the headless flag on fw_cfg key 4. [SeaBIOS](https://github.com/coreboot/seabios/blob/rel-1.17.0/src/fw/paravirt.c)
then enables its [serial console](https://github.com/coreboot/seabios/blob/rel-1.17.0/src/sercon.c)
on COM1. The ISO independently requests `SERIAL 0 115200`. QEMU with
`-display none` alone produced a different transcript.

## Select the serial Linux console

For the legacy route, put the following 187 bytes (including a final LF)
in `build/syslinux.cfg`.

```
DEFAULT virt
LABEL virt
KERNEL /boot/vmlinuz-virt
INITRD /boot/initramfs-virt
APPEND modules=loop,squashfs,sd-mod,usb-storage console=ttyS0,115200 earlyprintk=serial,ttyS0,115200 nokaslr
```

```
omega build --build-dir build/seab-cfg tools/grub-config/build.omg
build/seab-cfg/grub_config --syslinux "$ISO" <build/syslinux.cfg >build/serial.iso
```

Use a separate destination. The editor pads the existing
`BOOT/SYSLINUX/SYSLINUX.CFG;1` extent with spaces and rejects longer
input. Omitting `--syslinux` selects GRUB. Neither mode falls back to
the other path. The private copy had SHA-256
`2880b146ad8255240da618040c1855ccac5635f8f205b85c61ceaf94658e895a`.
I compared its GRUB configuration with the original and verified that
rewriting the stock ISO with its own GRUB text preserved every byte.

## Log in and resume

Use Silicon `7bb92aa` or later. Set the virtual RTC explicitly to
avoid OpenRC clock skew warnings. This run uses the private copy,
512 MiB of RAM and the same unmodified ROM.

```
build/reset/osemu_reset --ram=512 --rtc=2026-12-28 --progress=1000000000 \
  --steps=14000000000 \
  $'--save-dialog=localhost login:\nroot\n# \nuname -m; cat /etc/alpine-release; rc-status; echo BIOS-$((6*7))\nBIOS-42' \
  --map-iso build/serial.iso < "$ROM" >build/shell.osfc 2>build/shell.log
build/reset/osemu_reset --ram=512 --load --steps=300000000 \
  $'--send=cat /sys/devices/system/clocksource/clocksource0/current_clocksource; cat /proc/cmdline; echo SAVE-$((9*8))\nSAVE-72' \
  --map-iso build/serial.iso <build/shell.osfc >build/replay.log 2>build/replay.debug
```

Linux entered 64-bit code at `0x100200`. SeaBIOS programmed PMBA at
`0x600` and the kernel reported the ACPI PM timer at `0x608`. The live
system reported kernel `6.12.51-0-virt`, architecture `x86_64`, Alpine
`3.22.2`, runlevel `default` and `firstboot` started. The marker
`BIOS-42` stopped the run at step `0x1ba07553a` with a 138,064,464-byte
checkpoint. Two separate restores produced identical diagnostics and
409 bytes of identical serial output, including `tsc`, the kernel
command line and `SAVE-72`.

Repeating the QEMU command above with `-m 512` and `-cdrom build/serial.iso`
also reached `localhost login:` on ttyS0 with that kernel and Alpine
release. The serial streams matched through byte 245. QEMU switched
to the kernel console partway through the last ISOLINUX status line.

## Replay a checksum from the stock live shell

Use Bash and the [stock boot benchmark](../tools/boot-bench/#boot-the-stock-alpine-iso-to-a-shell)
media links. This run enters the serial console options at the boot
prompt on the original ISO. Capture the initial state once and use it
for every runner. Keep these files private as they contain guest RAM.

```bash
set -e
umask 077
D=build/alpine-stock
mkdir -p "$D"
R=build/reset/osemu_reset
"$R" --ram=512 --rtc=2026-12-28 --progress=100000000 --steps=14000000000 \
  $'--save-dialog=boot:\nvirt console=ttyS0,115200 nokaslr\nlocalhost login:\nroot\n# \nuname -m; cat /etc/alpine-release; echo BIOS-$((6*7))\nBIOS-42' \
  --map-iso build/bench/alpine.iso <build/bench/bios.bin >"$D/login.osfc" 2>"$D/login.log"
for run in baseline candidate; do
  build/bench/"$run" --ram=512 --load --profile --progress=1000000 --steps=300000000 \
    $'--save-dialog=:~# \ndd if=/dev/zero bs=4096 count=256 2>/dev/null | cksum; echo RUN-$((9*8))\nRUN-72' \
    --map-iso build/bench/alpine.iso <"$D/login.osfc" >"$D/$run.osfc" 2>"$D/$run.log"
  grep -F '3018728591 1048576' "$D/$run.log"
done
cmp "$D"/{baseline,candidate}.log
cmp "$D"/{baseline,candidate}.osfc
```

For timings omit `--profile --progress=1000000` and replace
`--save-dialog` with `--dialog`. Redirect stdout to a serial log
instead of an OSFC file. Check the checksum there. For 8 MiB use
`bs=65536 count=128`, raise the step limit to 800000000 and expect
`2532515601 8388608`. Include restore time in both measurements.
Use the cold benchmark for the separate live command interval.

## Bus-master IDE

For SeaBIOS with a disk or optical drive, use [`--piix-dma`](../devices/ide/#bus-master-ide)
after the RAM and CPU options. Without it, the existing PIO profile
leaves BAR4 absent and Linux can report a fallback to PIO. The
controller selection persists in OSFC. Omit it when resuming.

SeaBIOS 1.17 sized BAR4 at 16 bytes and mapped it at `0xc000` with
the Ubuntu disc below. Adding [AC’97](../devices/ac97/) to the Alpine
run put the mixer at `0xc000`, the sound bus master at `0xc100` and
the IDE bus master at `0xc140`. The primary and secondary IDE ports
were `0xc140` and `0xc148`. Linux reported UDMA/33 on both.

For the disk and CD check, use the serial Alpine disc above, the
combined VGA and system ROM below, and the 256 GiB sparse disk from
the [extended addressing check](../devices/ata_stream/#cross-the-28-bit-boundary).
The [VARS template](reset-frame.md) fills the separate variable-store
argument before the disk. SeaBIOS does not consume EFI variables.

```
build/reset/osemu_reset --ram=512 --piix-dma --rtc=2026-12-28 --ac97 \
  --progress=1000000000 --steps=14000000000 \
  $'--save-dialog=localhost login:\nroot\n# \ncat /proc/partitions; dd if=/dev/sr0 bs=2048 skip=16 count=1 | hexdump -C | head -3; echo MASTER-$((6*7)) | dd of=/dev/sda bs=512 seek=536870911; sync; echo DMA-$((3*14))\nDMA-42' \
  --sparse=256,4 --map-iso build/serial.iso "$VARS" build/piix.osad \
  <build/display.rom >build/dma.osfc 2>build/dma.log
build/reset/osemu_reset --ram=512 --load --steps=400000000 \
  $'--send=echo 3 > /proc/sys/vm/drop_caches; dd if=/dev/sr0 bs=2048 skip=16 count=1 | hexdump -C | head -1; dd if=/dev/sda bs=512 skip=536870911 count=1 | hexdump -C | head -1; echo RESUME-$((8*9))\nRESUME-72' \
  --map-iso build/serial.iso <build/dma.osfc >build/resume.serial 2>build/resume.log
```

The guest read optical block 16 and wrote `MASTER-42` to the final
sector of its private disk. After checkpoint restore and cache eviction
it read both `CD001` and `MASTER-42` and printed `RESUME-72`.
The DMA read counter went from `0x1d9a95e` to `0x1d9c97e`.
Both runs reported 4,096 bytes written and zero DMA errors.

## Add a VGA BIOS

Use a local copy of the standard VGA ROM. The Omega tool checks its
length, x86 code type, PCI identity, last-image flag and byte checksum.
The Cirrus ROM was rejected with status 2 and no output.

```
omega run tools/vga-rom/build.omg </opt/homebrew/share/qemu/vgabios-stdvga.bin \
  >build/video.prefix
cat build/video.prefix "$ROM" >build/display.rom
build/reset/osemu_reset --ram=128 --steps=50000000 '--dialog=boot:' \
  --map-iso "$ISO" <build/display.rom >build/display.serial 2>build/display.debug
```

The 64 KiB prefix holds the eight bytes `OSEVGA01`, the original ROM
and zero padding. Append a page-aligned system BIOS of at least 128 KiB.
Its reset vector and ISA alias stay at the same addresses. The PC
publishes the option ROM as fw_cfg file `pci1234,1111.rom` (key 27h)
for [SeaBIOS](https://github.com/coreboot/seabios/blob/rel-1.17.0/src/optionroms.c)
to load. Both images remain in the checkpoint's read-only flash.

The QEMU 11.0.2 VGA input had 39,424 bytes and SHA-256
`e8fc9e55790dbe3cb31f019a3deb57206ba6c54f5e581adb2ab2677a9d391472`.
The native and interpreted builders produced identical prefixes.
SeaBIOS ran the ROM at `c000:0003`. SeaVGABIOS found the 16 MiB
framebuffer at `0xfd000000`, installed INT 10h and set text mode 3.
The first serial prompt matched the 257-byte capture above.

## Capture the legacy screen

```
build/reset/osemu_reset --ram=128 --frame=23000000 --map-iso "$ISO" \
  <build/display.rom >build/boot.ppm 2>build/frame.log
```

The step limit returns status 1. At this point the serial log includes
both prompts and the newline after the timeout. The screen shows
SeaBIOS, ISOLINUX and `boot:` with the cursor at the start of the next
line. Use the QEMU command above with `-vga std` and the original system
BIOS. Stop the guest with the monitor's `stop` command at the same point,
then use `screendump build/qemu.ppm`. Compare with
`cmp build/boot.ppm build/qemu.ppm`. With the cursor visible the 720×400
images matched across all 864,015 bytes. SHA-256 was
`f35f235c77b01ace84a1c7b158977e232c084cb86816b3b0c6ee3a24ac9305a9`.
Before the timeout the cursor sits beside the prompt.

The [desktop runner](../apps/desktop/) also reached the same step and
presented the boot screen in a hidden macOS window. It expects a VARS
file even for SeaBIOS. A 4 KiB zero-filled file was sufficient here.

```
build/desktop/osemu_desktop --boot --hidden --steps=23000000 --ram=128 \
  --cdrom="$ISO" build/display.rom build/blank.fd
```

## Resume before long mode

The single-CPU runner can stop during ISOLINUX, restore the reset
processor and hand off to the long-mode core later. Use the private
serial ISO and combined VGA and system ROM from above.

```
build/reset/osemu_reset --ram=512 --rtc=2026-12-28 --save-at=40000000 \
  --map-iso build/serial.iso <build/display.rom >build/mid.osfc 2>build/mid.log
build/reset/osemu_reset --ram=512 --load --save-at=960000000 \
  --map-iso build/serial.iso <build/mid.osfc >build/later.osfc 2>build/later.log
build/reset/osemu_reset --ram=512 --rtc=2026-12-28 --save-at=1000000000 \
  --map-iso build/serial.iso <build/display.rom >build/whole.osfc 2>build/whole.log
cmp build/later.osfc build/whole.osfc
```

At step 40,000,000 ISOLINUX was loading the initramfs.
[`osfc --info`](../tools/osfc/) reported `bootstrap=1`. Both runs
reached Linux network initialization at step 1,000,000,000 with
identical 77,456,464-byte checkpoints.

With the stock ISO and 128 MiB, saving at the 23,000,000-step prompt
and restoring for one step reproduced the PPM above. Continuing that
checkpoint for 4,000,000 steps in either runner matched a cold
27,000,000-step run byte for byte. For the desktop use
`--hidden --steps=4000000 --save build/prompt.osfc "$ISO"` and redirect
stdout to a new file.

## Ubuntu Server through GRUB and PIIX

Use the combined `display.rom` above and the private
[Ubuntu 24.04.4 system.iso](ubuntu-iso.md#boot-the-live-system-through-systemd).
Only the disc's GRUB configuration changes. Leave both hard disks absent.

```
build/reset/osemu_reset --ram=4096 --tsc-per-pit=1024 --rtc=2026-12-28 \
  --progress=1000000000 --steps=140000000000 \
  '--dialog=Ubuntu 24.04.4 LTS ubuntu-server ttyS0' \
  --map-iso system.iso <build/display.rom >build/ubuntu.serial 2>build/ubuntu.log
```

Linux `6.8.0-100-generic` found the PIIX CD as `ata2.00` using PIO.
Casper started the live root, systemd found `dev-ttyS0.device`, and
`serial-getty@ttyS0.service` printed the requested installer banner
between 84 and 85 billion guest steps. This checks live media startup.
There is no installation target in this run.

Adding `--piix-dma` just after `--ram=4096` let the same Ubuntu kernel
detect bus-master ports `0xc000` and `0xc008` and identify the CD as
UDMA/33. The PIO fallback message disappeared.

With the default ratio, the device job timed out even though systemd
later reported `Login Prompts.`. Wait for the actual banner to check
the serial path.

## Scope

The PIC can interrupt the bootstrap processor in real mode and through
same-segment, ring-zero, flat 32-bit interrupt gates. The timer wakes
ISOLINUX from HLT, allowing its default entry to load the kernel and
initramfs. The instruction bytes at physical `0x10a73` matched the
early FPU probe at offset `0xa73` of the disc's `boot/vmlinuz-virt`.
The [OVMF route](reset-frame.md#exercise-the-live-system) uses GRUB.
The [non-PAE paging test](../tools/smoke-rom/#resume-with-32-bit-paging)
also exercises the reset core. Privilege-changing protected gates and
SMM remain outside this profile. See the [two-core checkpoint test](smp.md#resume-during-startup)
for a save during firmware startup.

## Replay kernel decompression from the live ISO

Use the same unmodified Alpine ISO and BIOS links as in the
[checksum test](#replay-a-checksum-from-the-stock-live-shell).
Stop during early long-mode execution. Skip any further input.
This checkpoint has a pending wait for the login prompt.

```bash
set -eu
umask 077
D=$(mktemp -d build/inflate.XXXXXX)
R=build/reset/osemu_reset
ISO=build/bench/alpine.iso
"$R" --ram=512 --rtc=2026-12-28 --profile --progress=10000000 \
  --steps=120000000 --save-on-budget \
  $'--save-dialog=boot:\nvirt console=ttyS0,115200 nokaslr\nlocalhost login:' \
  --map-iso "$ISO" <build/bench/bios.bin >"$D/start.osfc" 2>"$D/start.log"
for run in baseline candidate; do
    tool=build/bench/$run
    "$tool" --ram=512 --load --profile --progress=1000000 --save-at=50000007 \
      --map-iso "$ISO" <"$D/start.osfc" >"$D/$run.mid" 2>"$D/$run.midlog"
    "$tool" --ram=512 --load --progress=1000000 --save-at=1000003 \
      --map-iso "$ISO" <"$D/$run.mid" >"$D/$run.cut" 2>"$D/$run.cutlog"
done
for file in mid cut cutlog; do
    cmp "$D/baseline.$file" "$D/candidate.$file"
done
# Only the optional compiled-span counters may differ.
diff -u <(sed '/^profile compiled spans=/d' "$D/baseline.midlog") \
        <(sed '/^profile compiled spans=/d' "$D/candidate.midlog")
```

For timing, alternate the two executables and omit profiling, progress
and checkpoint output. Use `--ram=512 --load --steps=50000007 --map-iso`
with the ISO and the same initial checkpoint. Expect exit 1, budget
exhaustion at RIP `0x359c9ce`, matching diagnostics and empty serial
output. The reference checkpoints produced with release Omega
67a11e155d7 have the following SHA-256 values.

| Step | SHA-256 |
| ---: | --- |
| 120,000,000 | `960a8a8166a8131ebe767a592c6dd2ad98b9887ed839d78a94a9a4b42a27151a` |
| 170,000,007 | `150625884fd64999a96c09ff0516f6a0fe8867bcff599b842a45e664398f76ac` |
| 171,000,010 | `eb4dc23399fd4b47ca37d2489a5f2c24bc0f806139818e2c168208fb889abd7d` |
