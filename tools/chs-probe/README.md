# Boot-sector CHS probe

This Omega generator emits a 2 MiB raw IDE disk to stdout. SeaBIOS
loads its first sector at 0000:7c00. The 16-bit guest then uses the
primary ATA ports directly, polling status and reading 256 words per
sector. It prints each matching first word's low byte to COM1.

| CHS | LBA | Marker | Operation |
| --- | ---: | --- | --- |
| 0/15/63 | 1007 | C | First sector of a two-sector READ |
| 1/0/1 | 1008 | H | Second sector, across the cylinder boundary |
| 1/0/2 | 35 | S | READ after selecting 2 heads and 17 sectors per track with command 91h |

From the OsEmu directory, use a new path for the output disk.
The VARS file occupies the argument before the disk. SeaBIOS does
not use EFI variables.

```
omega run tools/chs-probe/build.omg >build/chs.raw
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --piix-dma --steps=500000000 \
  /opt/homebrew/share/qemu/edk2-i386-vars.fd build/chs.raw \
  </opt/homebrew/share/qemu/bios-256k.bin
```

SeaBIOS 1.17.0 reported `PCHS=4/16/63`. With and without
`--piix-dma`, the serial output ended in `CHS` and the diagnostics
reported `debug exit 0x10`. The guest uses PIO in both profiles.
Timeout or a device error writes 11h to port F4h. A bad marker
writes 12h. Check the serial suffix and the success exit together,
since a simple halt can also stop the runner.

The same image printed `CHS` and exited with status 33 under QEMU
11.0.2 with [its CHS translation](https://github.com/qemu/qemu/blob/v11.0.0/hw/ide/core.c#L580-L627)
and [command 91h](https://github.com/qemu/qemu/blob/v11.0.0/hw/ide/core.c#L1555-L1567).

```
qemu-system-x86_64 -machine pc -accel tcg -cpu max -smp 1 -m 256M \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios /opt/homebrew/share/qemu/bios-256k.bin \
  -device isa-debug-exit,iobase=0xf4,iosize=4 \
  -drive if=ide,index=0,format=raw,snapshot=on,file=build/chs.raw -boot order=c
```

The interpreted and native generators produced identical 2,097,152-byte
images with SHA-256 `53e25f800bd69982b9508cda0991219d177ed3793c73214b8c4b228c8740def9`.
