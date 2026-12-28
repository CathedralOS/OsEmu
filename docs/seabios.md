# SeaBIOS and the Alpine bootloader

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

## Scope

The PIC can interrupt the bootstrap processor in real mode and through
same-segment, ring-zero, flat 32-bit interrupt gates. The timer wakes
ISOLINUX from HLT, allowing its default entry to load the kernel and
initramfs. The instruction bytes at physical `0x10a73` matched the
early FPU probe at offset `0xa73` of the disc's `boot/vmlinuz-virt`.
This milestone does not establish a login. The existing
[OVMF route](reset-frame.md#exercise-the-live-system) reaches OpenRC.
Legacy paging, privilege-changing protected gates and SMM remain outside
this bootstrap profile. PC firmware checkpoints require long mode.
