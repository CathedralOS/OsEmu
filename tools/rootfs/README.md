# Linux root disk

`osemu_rootfs` turns an uncompressed root tar archive on stdin into a
read-only SquashFS 4.0 disk on stdout. The disk starts at sector zero with
no partition table. Boot a kernel and initramfs separately, then mount the
whole VirtIO disk as `/dev/vda`. The tool never extracts files onto the host.

## Reproduce the Alpine disk

Use the official [Alpine 3.22.2 x86_64 release](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/).
Keep the [minirootfs archive](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/alpine-minirootfs-3.22.2-x86_64.tar.gz)
and its [published checksum](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/alpine-minirootfs-3.22.2-x86_64.tar.gz.sha256)
together in `build/rootfs/`. Put the matching
[netboot pair](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/netboot-3.22.2/)
in `build/linux/`. Run from the OsEmu checkout, checking for success after
each command. Use fresh output paths because redirection truncates files.

```
omega build --compare-tests tools/rootfs/build.omg
omega build --build-dir build/rootfs/tool tools/rootfs/build.omg
cd build/rootfs
shasum -a 256 -c alpine-minirootfs-3.22.2-x86_64.tar.gz.sha256
gzip -dc alpine-minirootfs-3.22.2-x86_64.tar.gz > alpine.tar
tool/osemu_rootfs < alpine.tar > alpine.squashfs
shasum -a 256 alpine.squashfs ../linux/vmlinuz-virt ../linux/initramfs-virt
```

| Artifact | SHA-256 observed |
| --- | --- |
| minirootfs tar.gz | `412454ed98025ad9cd910d13f3d448b184e81502baa83180e89f98d0f13674be` |
| alpine.tar | `01fcf27be96d6548fab52a5280c51141782b5996a25d4fdb9889ffa65205eb4d` |
| alpine.squashfs | `f66b75348dc8cca8628f9e2cd0ef05e3690636f91351eaf887b946da80881903` |
| vmlinuz-virt | `ec9073e710b26f5907024476c084188a01610a5a48a948bd1664ac42faaadbd4` |
| initramfs-virt | `e8a5fcc2d9f1a5c8accd7948aad30ab941f8916e94b6a34bf93d106fb81b4192` |

This archive produced 520 inodes in 8,355,840 bytes (16,320 sectors).
Two builds compared byte-for-byte equal. The 8,317,404 bytes of file
contents beginning at disk offset 96 matched the concatenated regular-file
payloads in archive order. Guest images and generated disks stay outside Git.

## Direct kernel entry

With the OsEmu Linux runner built per the [main README](../../README.md),
request a shell on the mounted root from the OsEmu checkout.

```
build/linux-app/osemu_linux '--root-shell=cat /etc/alpine-release' build/linux/initramfs-virt build/rootfs/alpine.squashfs < build/linux/vmlinuz-virt
```

The stock initramfs runs `/init` first. Its `virtio_blk` and `squashfs`
modules provide the disk and filesystem. The kernel option `init=/bin/sh`
requests the shell after mounting root. Using `rdinit=/bin/sh` instead
would bypass the mount. This guest profile provides an unauthenticated
local console for testing.

## Reference verification

Run this independent check from `build/rootfs/`.

```
qemu-system-x86_64 -machine pc,accel=tcg -cpu qemu64 -m 256M -smp 1 \
  -kernel ../linux/vmlinuz-virt -initrd ../linux/initramfs-virt \
  -append 'root=/dev/vda rootfstype=squashfs modules=virtio_blk init=/bin/sh console=ttyS0 nokaslr noapic nosmp ro' \
  -drive file=alpine.squashfs,format=raw,if=none,id=vd0,readonly=on \
  -device virtio-blk-pci,drive=vd0,disable-modern=on -nic none -nographic -no-reboot
```

QEMU 11.0.2 with Linux 6.12.51-0-virt reported `Mounting root: ok.`
and reached the shell with job control disabled. Check the mount and
release inside the guest. Exit QEMU with Ctrl-A then X.

```
~ # cat /etc/alpine-release
3.22.2
~ # readlink /proc/1/exe
/bin/busybox
~ # grep /dev/vda /proc/mounts
/dev/vda / squashfs ro,relatime,errors=continue 0 0
~ # cat /sys/block/vda/size
16320
```

## Alpine i386 user programs

Keep the x86_64 kernel and initramfs above. For the disk use the
[Alpine 3.22.2 x86 minirootfs](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86/alpine-minirootfs-3.22.2-x86.tar.gz)
with its [published checksum](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86/alpine-minirootfs-3.22.2-x86.tar.gz.sha256).
Run these commands from `build/rootfs/` with fresh output paths.
The first boot saves the mounted disk and the shell at its next prompt.
Each subsequent command starts from that same checkpoint.

```
shasum -a 256 -c alpine-minirootfs-3.22.2-x86.tar.gz.sha256
gzip -dc alpine-minirootfs-3.22.2-x86.tar.gz > alpine-i386.tar
tool/osemu_rootfs < alpine-i386.tar > alpine-i386.squashfs
../linux-app/osemu_linux '--save-root-shell=cat /etc/apk/arch' ../linux/initramfs-virt alpine-i386.squashfs < ../linux/vmlinuz-virt > alpine-i386.osvb
../linux-app/osemu_linux '--load-virtio-shell=/lib/ld-musl-i386.so.1 --list /bin/busybox' < alpine-i386.osvb
../linux-app/osemu_linux '--load-virtio-shell=/sbin/apk --print-arch' < alpine-i386.osvb
../linux-app/osemu_linux '--load-virtio-shell=/bin/busybox printf "%.12f\n" 3.141592653589793' < alpine-i386.osvb
```

The 7,106,560-byte disk reproduced with SHA-256
`9acdf7f6020d92e5fa8c30bd6ceb1e2ff6fba1421ba3015a926e7d323846b8b4`.
Both architecture checks printed `x86`. The loader resolved
`libc.musl-x86.so.1` to `/lib/ld-musl-i386.so.1`. BusyBox printed
`3.141592653590`, exercising GS-based thread-local storage and x87
arithmetic in compatibility mode. The kernel remains in 64-bit mode.

## Ubuntu Base 24.04.4

Use Canonical's [amd64 base archive](https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/ubuntu-base-24.04.4-base-amd64.tar.gz)
and [SHA256SUMS](https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/SHA256SUMS).
Keep both in `build/ubuntu-base/`. From the checkout, use the same
Omega program as for Alpine.

```
cd build/ubuntu-base
shasum -a 256 ubuntu-base-24.04.4-base-amd64.tar.gz
gzip -dc ubuntu-base-24.04.4-base-amd64.tar.gz > ubuntu.tar
../rootfs/tool/osemu_rootfs < ubuntu.tar > ubuntu.squashfs
shasum -a 256 ubuntu.tar ubuntu.squashfs
```

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| ubuntu-base-24.04.4-base-amd64.tar.gz | 29,989,394 | `c1e67ef7b17a6300e136118bd1dc04725009cb376c1aad10abcf8cd453628d58` |
| ubuntu.tar | 84,111,360 | `39053e83790141c767c1df1de71f74b958ed2f3d192e41862d1f8ee1cb9fbfc6` |
| ubuntu.squashfs | 78,336,000 | `d4dec3ef43e541f929803a59edf888b2aa9e61bfbf091c6d5a0619eb1f2407c5` |

Two builds gave identical output. This archive contains 3,416 names
with no top-level `./` record and two hard links. The Alpine disk remained
byte-identical after adding support for this format.

Reference boot from `build/ubuntu-base/` with the Ubuntu 24.04.4 amd64
netboot kernel and initrd under `../ubuntu/amd64/`

```
qemu-system-x86_64 -accel tcg -cpu Haswell -m 1G -smp 1 -nographic -no-reboot -net none \
  -drive file=ubuntu.squashfs,if=none,format=raw,readonly=on,id=root \
  -device virtio-blk-pci,drive=root,disable-modern=on \
  -kernel ../ubuntu/amd64/linux -initrd ../ubuntu/amd64/initrd \
  -append 'nokaslr noapic nosmp boot=local root=/dev/vda rootfstype=squashfs console=ttyS0 ro quiet init=/bin/sh'
```

The installer initramfs reports missing Casper overlays and read-only
paths before switching to the local root. QEMU reached Ubuntu's shell on
`/dev/vda` and `ls -li` reported two links on inode 361 for both perl
names and on inode 287 for gunzip and uncompress. The image is intended
for a read-only shell. It lacks a writable system volume and service setup.

## Scope and checks

The parser accepts up to 128 MiB of 512-byte tar records, with
directories before their children and at least two
zero terminator records. It supports regular files, directories and
symbolic links in basic ustar headers, including the GNU space-padded magic.
An omitted root gets mode 0755, uid and gid zero and timestamp zero.
Single-sector PAX records can specify atime, ctime and mtime. Only the
whole seconds of mtime are stored. Hard links can name earlier regular
files and share an extended inode, data blocks and link count.
It preserves modes, numeric user and group IDs (0–2047), 32-bit modification
times, and link targets. Names and targets must fit their 100-byte fields.
The 4,096-member limit includes the root. Duplicate names, absolute member
paths, dot components below root, missing parents, invalid checksums,
extended names, special files and unresolved hard links are refused. Symbolic link
targets are stored verbatim and never traversed during construction.

The [Linux SquashFS layout](https://github.com/torvalds/linux/blob/v6.12/fs/squashfs/squashfs_fs.h)
uses 128 KiB data blocks here, no fragments or extended attributes,
and 8 KiB metadata blocks. Every block carries the uncompressed flag.
Directory records sort by basename with one header per entry, consuming
20 bytes plus the name. The basic directory inode limits this sum to
65,532 bytes per directory. Output is zero-padded to a 4 KiB boundary.
The format machine checks archive structure and destination size before
writing. The native program reports refusal to stderr with exit status 2.

The Omega tests cover the superblock, data and ID tables, sorted directory
entries, symlinks, metadata boundary crossings, short output, truncation,
bad checksums, trailing garbage, unsupported headers and invalid paths.
