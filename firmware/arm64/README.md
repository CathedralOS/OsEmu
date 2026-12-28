# AArch64 direct Linux boot

The [loader](loader.omg) places an uncompressed Linux arm64 `Image`, a
[flattened device tree](tree.omg) and an optional initramfs in caller-owned
RAM. The CPU enters EL1 with the MMU off. X0 points to the DTB, X1–X3
are zero, and the kernel receives the original initramfs bytes. See the
[Linux arm64 boot protocol](https://docs.kernel.org/arch/arm64/booting.html).

The guest memory bank begins at `0x40000000`. The first 2 MiB are reserved
for the DTB. The loader adds the kernel's text offset to `0x40200000`
and aligns the initramfs down to 2 MiB near the end of RAM. It checks the
kernel's declared memory footprint as well as the input byte length before
writing the guest image.

| Image length | Guest RAM | Upper address, exclusive |
| --- | ---: | --- |
| Up to 64 MiB | 256 MiB | `0x50000000` |
| Over 64 MiB, up to 128 MiB | 512 MiB | `0x60000000` |

The [ARM64 application](../../apps/arm64/main.omg) selects this profile.
The independent initramfs limit is 128 MiB. The raw binary mode retains
the 64 MiB input limit. `--dtb` emits the DTB for the supplied Image and
initramfs without starting the CPU.

## Ubuntu 24.04.5 netboot example

Use the [official arm64 netboot tarball](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/ubuntu-24.04.5-netboot-arm64.tar.gz)
from the [Ubuntu 24.04 release directory](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/).
Extract `arm64/linux` and `arm64/initrd` as `linux` and `initrd` in
`build/arm64/ubuntu`. All commands below run from the OsEmu repository root.

```
omega build --compare-tests firmware/arm64/build.omg
omega build --build-dir build/arm64/ubuntu/bin apps/arm64/build.omg
build/arm64/ubuntu/bin/osemu_arm64 --zstd-payload <build/arm64/ubuntu/linux >build/arm64/ubuntu/Image.zst
```

The payload option checks the EFI zboot header, compression tag, member
range and frame magic. Use a Zstandard decoder to decompress `Image.zst`
to `Image` in the same directory. For a gzip zboot kernel such as
Alpine's `vmlinuz-virt`, use `--gzip-payload` and a gzip decoder instead.
Keep the initramfs in its original form.

```
build/arm64/ubuntu/bin/osemu_arm64 --dtb build/arm64/ubuntu/initrd <build/arm64/ubuntu/Image >build/arm64/ubuntu/ubuntu.dtb
build/arm64/ubuntu/bin/osemu_arm64 '--shell=/bin/busybox uname -m; echo UBUNTU-$((7*6))' build/arm64/ubuntu/initrd <build/arm64/ubuntu/Image
```

This starts the shell in Ubuntu's installer initramfs. It does not run an
installation or require a network connection. For the larger direct boot
profile the command line includes `rootfstype=ramfs`. A 512 MiB QEMU virt
reference boot reached a shell but reported an initramfs write failure
with the default tmpfs limit. Selecting [ramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html)
allowed the complete archive to unpack. With 256 MiB the reference kernel
could not find `/bin/sh`.

With the fixtures below, both OsEmu and QEMU virt unpacked the original
initramfs and ran the command through the PL011 console. Check for the
two output lines `aarch64` and `UBUNTU-42`, followed by the next shell
prompt. The OsEmu reference run reported `shell prompt returned` at PC
`0xffff800081086bb8` after `0x7e27380e` retired instructions.

### Local fixture identification

The 24.04.5 sample contained Linux `7.0.0-31-generic`, with a 4 KiB page
granule and zero text offset. The following SHA-256 values identify the
exact local inputs. The release directory's checksum list did not include
the netboot tarball.

| File | Bytes | Local SHA-256 |
| --- | ---: | --- |
| linux | 17,656,200 | `3f18b4b8d4da3ed5efd9b3ad0ed4ab3286178ded979bfdcbd759cc30eb805ce4` |
| Image | 72,220,672 | `8f69c3fcaddd2c1531cce0a0f664958efc3a580d4df7ed0f6e1ed781998514f2` |
| initrd | 81,844,732 | `497a7270e046426571cd6a2af1e43e03c6ddc8fcb691dec6aa6480f712fed517` |
