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

## Scope and checks

The parser accepts up to 64 MiB of 512-byte tar records, with a `./`
directory first, directories before their children, and at least two
zero terminator records. It supports regular files, directories and
symbolic links in basic ustar headers, including the GNU space-padded magic.
It preserves modes, numeric user and group IDs (0–2047), 32-bit modification
times, and link targets. Names and targets must fit their 100-byte fields.
The 1,024-member limit includes the root. Duplicate names, absolute member
paths, dot components below root, missing parents, invalid checksums,
extended names, special files and hard links are refused. Symbolic link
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
