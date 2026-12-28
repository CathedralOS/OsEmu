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

## Debian 13 netboot and serial check

Place the unmodified `linux` and `initrd.gz` files from the
[Debian trixie ARM64 non-graphical installer](https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/netboot/debian-installer/arm64/)
in `build/arm64/debian`. The kernel is already an uncompressed Image.
The loader passes the gzip archive directly to Linux. The tested inputs
matched Debian's [SHA256SUMS](https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/SHA256SUMS)
for the corresponding `./netboot/debian-installer/arm64/` entries.
Debian updates the files in this directory over time.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| linux | 37,732,288 | `0c57da85c644612106cba32d3528151c73b752ad72eb0f20b898f677406e5e65` |
| initrd.gz | 42,352,790 | `f4a107c98f557563d7129926a2c5314889cc5f1a2561d9a0b4eb916d749e6a1c` |

From the OsEmu repository root, build once and capture the initramfs
shell prompt. The OSAV includes guest RAM and requires no source images
on restore. Keep these snapshots private.

```
omega build --build-dir build/arm64/debian/bin apps/arm64/build.omg
cd build/arm64/debian
bin/osemu_arm64 --dtb initrd.gz <linux >debian.dtb
bin/osemu_arm64 --save-prompt initrd.gz <linux >debian.osav
bin/osemu_arm64 '--load-shell=uname -mr; cat /etc/udebs-source; sleep 1; echo DEBIAN-$((7*6))' <debian.osav
```

For comparison, boot QEMU with the same device tree and type the same
command after the first prompt.

```
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 256M -nodefaults -display none -serial mon:stdio -kernel linux -initrd initrd.gz -dtb debian.dtb -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rdinit=/bin/sh'
```

The command produced identical output in OsEmu and QEMU 11.0.2.

```
6.12.117+deb13-arm64 aarch64
trixie
DEBIAN-42
~ #
```

The 122 serial bytes compared include the terminal status request
after the first prompt, echoed command, CRLF line endings and the
trailing space of the next prompt. Kernel boot logs vary by CPU and
clock. This checks Debian's installer shell, without installing Debian.
