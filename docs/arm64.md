# ARM64 virt lab

Use Silicon `bb6a004` or later. The single-core board has a RAM
bank at 0x40000000 and a PL011 UART at 0x09000000. RAM is 256 MiB,
or 512 MiB for Linux Images above 64 MiB. Binary mode loads a
flat guest at 0x40200000. Linux mode follows the
[arm64 Image boot protocol](https://docs.kernel.org/arch/arm64/booting.html).
The guest begins at EL1 with the MMU off, interrupts masked and x0 pointing
to a [version 17 device tree](https://devicetree-specification.readthedocs.io/en/stable/flattened-format.html).
The loader reserves the first 2 MiB for the tree and places the optional
initrd near the top of RAM on a 2 MiB boundary. The tree describes the
target board, including devices still under development.

```
omega build --compare-tests firmware/arm64/build.omg
omega build --compare-tests machines/virt/build.omg
omega build --build-dir build/arm64/bin apps/arm64/build.omg
ARM=build/arm64/bin/osemu_arm64
omega run --target windows_x86_64 ../Silicon/processors/arm64/reference/build.omg > build/arm64/smoke.bin
"$ARM" --raw < build/arm64/smoke.bin
```

The 512-byte guest wrote `A64:*` to stdout and requested PSCI SYSTEM_OFF
after 35 retired instructions. The runner returns 0 on poweroff, 1 on a
machine stop or expired instruction budget, and 2 on input errors.
Diagnostics use stderr. With Linux, `--shell=COMMAND` waits for a
root prompt, sends one line to the PL011 FIFO and returns 0 on a
second prompt. Check the command response separately. The runner
stops after ten billion steps if the guest has yet to respond.

## Alpine Linux

Use Alpine's [aarch64 netboot 3.22.2](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/aarch64/netboot-3.22.2/)
files in `build/arm64`. The Omega extractor checks the zboot header and
range. Decompress the extracted member with gzip and check its exit status
before using the resulting Image.

```
"$ARM" --gzip-payload < build/arm64/vmlinuz-virt > build/arm64/Image.gz
gzip -dc build/arm64/Image.gz > build/arm64/Image
"$ARM" --dtb build/arm64/initramfs-virt < build/arm64/Image > build/arm64/virt.dtb
"$ARM" '--shell=/bin/busybox uname -m; echo ARM-$((6*7))' build/arm64/initramfs-virt < build/arm64/Image
```

| File | SHA-256 |
| --- | --- |
| vmlinuz-virt | `c8d8cdec004d425903745ffae5c94f62d1e0bad3c05cf7b1e411cf6a35224e8f` |
| initramfs-virt | `9c2159e2518b69db041290f281c1a5e9df66af92731edde47c38bb5357b1ff12` |
| Image | `a96131e456fda5da3dd8bd0d99a36de4143026250ea8b71fa96ebff672f4afab` |
| virt.dtb | `3774ac219728e142ae0a48fb7cbfbec2b29b60ae71b4622e901c1cb209247d04` |

The board supplies a single-CPU PSCI 0.2 subset over HVC and a
[GICv2](../devices/gic/). The runner advances the 62.5 MHz counter by
one tick per step. WFI can advance to a timer deadline. The virtual
timer uses INTID 27, the physical timer 30 and PL011 33.
The [PL011 receive timeout](https://documentation-service.arm.com/static/5e8e3655fd977155116a9042#page=73)
uses the programmed baud divisor and 24 MHz UART clock. A short batch
can wake an idle guest even when the FIFO stays below its trigger.

OsEmu reached `Run /bin/sh as init process` at 12.243225 guest seconds,
reported `aarch64`, printed `ARM-42` and returned to the prompt at
`0x33c1104a` retired instructions. The unmodified initramfs supplied
BusyBox and musl. The device tree requests `rdinit=/bin/sh`, so this
check bypasses normal Alpine init and service startup.

The following command exercises the guest filesystem, interrupts and
a pipeline in userspace. It returned to the prompt at `0x348bd404`
retired instructions. Two separate processes produced identical serial
output. Both reported 12,327 timer interrupts, one PL011 interrupt and
zero IRQ errors, then `sh`, `kmod`, `busybox` and `GUEST-42`.

```
"$ARM" '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b cat /proc/cpuinfo /proc/interrupts; $b uname -a; $b ls /bin | $b sort -r; echo GUEST-$((6*7))' build/arm64/initramfs-virt < build/arm64/Image
```

## Independent tree check

Run the same files on [QEMU virt](https://www.qemu.org/docs/master/system/arm/virt.html).
QEMU can update the chosen node and relocate the initrd. This checks
the board description independently of OsEmu's Image placement.

```
cd build/arm64
dtc -I dtb -O dts virt.dtb > virt.dts
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 \
  -m 256M -smp 1 -nodefaults -nographic -serial stdio -monitor none -no-reboot \
  -dtb virt.dtb -kernel Image -initrd initramfs-virt \
  -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rdinit=/bin/sh'
```

Linux 6.12.51-0-virt printed `Machine model: OsEmu ARM64 virt` in QEMU,
then ran /bin/sh. At that prompt the following command printed `aarch64`,
`TREE-42` and powered down.

```
/bin/busybox uname -m; echo TREE-$((7*6)); /bin/busybox poweroff -f
```

## Alpine root disk

Use the [Alpine 3.22.2 aarch64 minirootfs](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/aarch64/alpine-minirootfs-3.22.2-aarch64.tar.gz)
and its [checksum](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/aarch64/alpine-minirootfs-3.22.2-aarch64.tar.gz.sha256).
Start at the checkout root. Keep the two downloads beside the kernel
and initramfs from the first lab.

```
omega build --compare-tests devices/virtio_blk/build.omg
omega build --build-dir build/arm64/rootfs tools/rootfs/build.omg
cd build/arm64
shasum -a 256 -c alpine-minirootfs-3.22.2-aarch64.tar.gz.sha256
gzip -dc alpine-minirootfs-3.22.2-aarch64.tar.gz > a64.tar
rootfs/osemu_rootfs < a64.tar > a64.squashfs
bin/osemu_arm64 --dtb initramfs-virt a64.squashfs < Image > disk.dtb
bin/osemu_arm64 '--root-shell=cat /etc/alpine-release; readlink /proc/1/exe; grep " / " /proc/mounts; cat /proc/interrupts; echo ROOT-$((7*6))' initramfs-virt a64.squashfs < Image
```

The disk SHA-256 was `5be22bcc2c710ddc72844690702c947c27a78a7fb8eb20c2723e99b2edfecfb4`.
The optional disk after the initrd adds a read-only VirtIO MMIO device
at 0x0A000000 with GIC interrupt 48. Without a disk the node is absent.
`--shell` keeps the shell in the initramfs. `--root-shell` runs Alpine's
initramfs init, loads the drivers, mounts the 16,688-sector disk and
requests a shell as PID 1 from the new root. No OpenRC services run.
The guest printed the following lines and returned to the prompt at
`0x8b2a2435` retired instructions.

```text
3.22.2
/bin/busybox
/dev/vda / squashfs ro,relatime,errors=continue 0 0
 14:         27 GIC-0  48 Level     virtio0
Err:          0
ROOT-42
```

The same files under QEMU produced the same root mount, PID 1 target,
VirtIO interrupt count and result. Timer and UART interrupt counts
differ. Use the command above at the guest prompt, then `poweroff -f`.

```
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 \
  -m 256M -smp 1 -nodefaults -nographic -serial stdio -monitor none -no-reboot \
  -dtb disk.dtb -kernel Image -initrd initramfs-virt \
  -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr modules=virtio_mmio,virtio_blk,squashfs root=/dev/vda rootfstype=squashfs ro init=/bin/sh' \
  -drive file=a64.squashfs,format=raw,readonly=on,if=none,id=root \
  -device virtio-blk-device,drive=root,bus=virtio-mmio-bus.0
```

## Save and resume

In `build/arm64`, use the files from the Alpine root disk lab.
The checkpoint goes to stdout. Serial output and the stop reason go
to stderr while saving. Check for exit status 0 before using a file.

```
bin/osemu_arm64 --save-root-at=860000000 initramfs-virt a64.squashfs < Image > root.osav
bin/osemu_arm64 --resave-at=2250000000 < root.osav > mounted.osav
bin/osemu_arm64 --resave-prompt < mounted.osav > ready.osav
bin/osemu_arm64 '--load-shell=cat /etc/alpine-release; readlink /proc/1/exe; grep " / " /proc/mounts; cat /proc/interrupts; echo ROOT-$((7*6))' < ready.osav
```

`--save-at=N` uses the initramfs profile. `--save-root-at=N` uses
Alpine's disk profile and `--save-local-at=N` uses Ubuntu's local
boot profile. Replace `at=N` with `prompt` to stop at the first
recognized root prompt. `--resave-at=N` takes an absolute step number
after the saved step. One run can advance up to ten billion steps.
A step includes one CPU issue attempt, board time and any idle skip
needed on WFI. The retired instruction count can differ. Early guest
stops do not produce a successful checkpoint.

`--resume` runs without sending input. `--load-shell=COMMAND` waits for
a root prompt or sends the command immediately if the checkpoint ended
at one. The runner recognizes the BusyBox and dash prompts used in
these labs. It checks that the prompt returns. Check the guest's
output separately to verify the command itself.

The Alpine run reached the prompt at step `0x8a45a5c1`. A fresh
process restored the 88,640,592-byte checkpoint and repeated the
command above. Its serial response matched the uninterrupted run
byte for byte, including all interrupt counts. Both stopped at
PC `0xffff8000808426b4` with `0x8b2a2435` retired instructions.
To compare the chained and direct saves, run

```
bin/osemu_arm64 --save-root-prompt initramfs-virt a64.squashfs < Image > full.osav
cmp full.osav ready.osav
```

The OSAV v1 [record](../machines/virt/snapshot.omg) includes the
architectural CPU and timers, live TLB entries, exclusive monitor,
GICv2, PL011 FIFO and timeout, last five serial bytes, VirtIO registers
and queue progress, disk contents and nonzero RAM pages. Guest RAM
holds the descriptors themselves. Sizes and scalar fields use
little-endian encoding. Restore checks the geometry, checksums, device
fields and page offsets before changing the live board. Use trusted
local checkpoints. They contain guest memory and disk data.

Run [osav](../tools/osav/) to inspect a checkpoint without booting it,
extract the embedded primary disk or firmware variables, or verify that
a detached OSAD still matches the saved writable target.

## Ubuntu Base on ARM64

Use the [Ubuntu 24.04.5 netboot kernel and initrd](../firmware/arm64/)
and Canonical's [arm64 Base archive](https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/ubuntu-base-24.04.5-base-arm64.tar.gz).
Keep the Base archive and [checksum list](https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/SHA256SUMS)
in `build/arm64/base`. From `build/arm64`, use the same binaries as in
the Alpine lab.

```
cd base
grep 'ubuntu-base-24.04.5-base-arm64.tar.gz' SHA256SUMS | shasum -a 256 -c -
gzip -dc ubuntu-base-24.04.5-base-arm64.tar.gz > ubuntu.tar
../rootfs/osemu_rootfs < ubuntu.tar > ubuntu.squashfs
cd ..
bin/osemu_arm64 --save-local-at=5800000000 ubuntu/initrd base/ubuntu.squashfs < ubuntu/Image > base/local.osav
bin/osemu_arm64 --resave-at=7000000000 < base/local.osav > base/7.osav
bin/osemu_arm64 --resave-prompt < base/7.osav > base/ready.osav
bin/osemu_arm64 '--load-shell=uname -mr; readlink /proc/1/exe; grep " / " /proc/mounts; cat /etc/lsb-release; dpkg-query -W bash; echo LOCAL-$((6*7))' < base/ready.osav
```

The 101,011,456-byte SquashFS had SHA-256
`47d3ce959931b94082ffc113ac88180406cc18ae742e5aac24f1d203e158a6bc`.
The local profile sets `boot=local root=/dev/vda rootfstype=squashfs ro init=/bin/sh`.
It runs the stock initramfs, including multipathd, systemd-udevd and the
RAID6 benchmarks. The installer scripts warn about missing Casper overlays,
read-only directories and missing target kernel modules. QEMU also showed
these warnings. Both reached Ubuntu's dash on the Base filesystem.
This exercise omits the installer UI and systemd as PID 1.

The prompt checkpoint was 410,730,696 bytes at step `0x1d1c35cfd`.
Resuming that checkpoint and sending the command directly from the
earlier 5.8 billion step checkpoint both produced the following results
and stopped at `0x1d33b3854` retired instructions.

```text
7.0.0-31-generic aarch64
/usr/bin/dash
/dev/vda / squashfs ro,relatime,errors=continue,threads=single 0 0
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=24.04
DISTRIB_CODENAME=noble
DISTRIB_DESCRIPTION="Ubuntu 24.04.5 LTS"
bash    5.2.21-2ubuntu4
LOCAL-42
```
