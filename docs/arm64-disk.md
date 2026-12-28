# Install Alpine on an ARM64 VirtIO disk

Boot Alpine 3.22.2 from its unmodified virt ISO, install Alpine base
from the disc and boot from the installed system without the ISO.
The host needs the native Omega toolchain, the QEMU EDK2 firmware
pair and a shell supporting ANSI-C quoting, such as Bash or Zsh.

**Use a new, blank emulated disk.** The guest commands create GPT,
FAT32 and ext4 filesystems on `/dev/vdb`. Send them only through the
ARM64 runner. Never type them into the host shell. The ISO stays
read-only. Leave it unchanged while any process maps it.

## Start OpenRC and log in

Prepare [the ARM64 live ISO](../firmware/arm64/) at
`build/arm64/live/alpine-virt-3.22.2-aarch64.iso`. Its SHA-256 is
`096a0ce0d9cf3489d5d284d4e3c55c499727318b11da41f9de726d0f2e11b50c`.
Run from the OsEmu root. Use new filenames for every output.
Check every pipeline stage for exit status zero and read the end
of each log before proceeding. A compressed file alone does not
prove that the guest reached the checkpoint.

```
omega build --build-dir build/arm64/edk/app apps/arm64/build.omg
omega build --build-dir build/arm64/edk/raw tools/osad-raw/build.omg
cd build/arm64/edk
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
ISO=../live/alpine-virt-3.22.2-aarch64.iso
app/osemu_arm64 --map-iso --target=8,384 --target-out=login8.osad \
  $'--save-uefi-dialog=localhost login: \nroot\n# \ncat /etc/alpine-release; cat /proc/partitions; cat /etc/apk/repositories; cat /proc/mounts; echo START-$((6*7))\nSTART-42' \
  "$VARS" "$ISO" <"$ROM" 2>login8.log | gzip -1 >login8.osav.gz
```

The live guest reported `3.22.2`, `/dev/vda` mounted read-only at
`/media/vda`, `/media/vda/apks`, an 8,388,608 KiB `vdb` and `START-42`.
The 8 GiB logical target has a 384 MiB write budget. Keep the OSAD
paired with each OSAV, including when no disk pages have been written.

## Create the EFI System Partition

Partition 1 starts at LBA 2048 and occupies 128 MiB. Partition 2 starts
at LBA 264192 and occupies 512 MiB. GRUB points Linux at `/dev/vda2`
because the installed disk becomes the first drive after removing the
ISO. The live system sees this same partition as `/dev/vdb2`.

```
gzip -dc login8.osav.gz | app/osemu_arm64 --map-iso \
  --target-osad=login8.osad --target-out=esp8.osad \
  $'--resave-uefi-dialog=# \napk add --no-network --no-progress sfdisk e2fsprogs\n# \nprintf "label: gpt\\nstart=2048,size=262144,type=U\\nstart=264192,size=1048576,type=L\\n" | sfdisk /dev/vdb; sfdisk --verify /dev/vdb; cat /proc/partitions\n# \nmodprobe vfat; modprobe ext4; mkfs.vfat /dev/vdb1 && mount -t vfat /dev/vdb1 /mnt && mkdir -p /mnt/boot/grub && cp -r /media/vda/efi /mnt/ && cp /media/vda/boot/vmlinuz-virt /media/vda/boot/initramfs-virt /mnt/boot/\n# \nprintf "linux /boot/vmlinuz-virt modules=virtio_mmio,virtio_blk,ext4 root=/dev/vda2 rootfstype=ext4 rw console=ttyAMA0 nokaslr\\ninitrd /boot/initramfs-virt\\nboot\\n" >/mnt/boot/grub/grub.cfg; cat /mnt/boot/grub/grub.cfg; ls -l /mnt/boot /mnt/efi/boot; sync; umount /mnt; echo ESP-$?\n# ' \
  "$ROM" "$ISO" 2>esp8.log | gzip -1 >esp8.osav.gz
raw/osad_raw --check-uefi-arm64 esp8.osad
```

Check for `No errors detected.`, `bootaa64.efi` (729,088 bytes), the
kernel command above and `ESP-0`. The Omega checker follows FAT32
short names and the loader's cluster chain to the ARM64 PE header.

## Install the root filesystem

```
gzip -dc esp8.osav.gz | app/osemu_arm64 --map-iso \
  --target-osad=esp8.osad --target-out=root8.osad \
  $'--resave-uefi-send=mkfs.ext4 -q -L OSEMU /dev/vdb2 && mount -t ext4 /dev/vdb2 /mnt && apk --no-network --no-progress -p /mnt --initdb --keys-dir /etc/apk/keys --repositories-file /etc/apk/repositories add alpine-base; echo ROOTFS-$?; chroot /mnt /bin/busybox cat /etc/alpine-release; df -h /mnt; sync\n# ' \
  "$ROM" "$ISO" 2>root8.log | gzip -1 >root8.osav.gz
```

APK installed 27 packages. The guest printed `ROOTFS-0` and `3.22.2`,
then reported 14.3 MiB used on `/dev/vdb2`. This intermediate root
is mounted. The clean-unmount check should fail at this stage.

## Configure the guest and unmount

Keep the live kernel's modules and serial getty configuration. Add
the early OpenRC services, then sync and unmount the root filesystem.

```
gzip -dc root8.osav.gz | app/osemu_arm64 --map-iso \
  --target-osad=root8.osad --target-out=installed8.osad \
  $'--load-uefi-send=cp -a /.modloop/modules /mnt/lib/ && echo MODULES-$((7*6)); du -sh /mnt/lib/modules\n# \ncp /etc/inittab /mnt/etc/inittab; echo ARMSETUP > /mnt/etc/hostname; echo /dev/vda2 / ext4 defaults 0 0 >/mnt/etc/fstab; cp -a /etc/runlevels/boot /etc/runlevels/shutdown /mnt/etc/runlevels/\n# \nchroot /mnt rc-update add devfs sysinit; chroot /mnt rc-update add mdev sysinit; chroot /mnt rc-update add dmesg sysinit; cat /mnt/etc/hostname; cat /mnt/etc/fstab; grep ttyAMA0 /mnt/etc/inittab; sync; umount /mnt && echo FINISHED-$((6*7))\nFINISHED-42' \
  "$ROM" "$ISO" >installed8.serial 2>installed8.stop
raw/osad_raw --check-alpine-arm64 installed8.osad
```

The test printed `MODULES-42`, 73.9 MiB of modules, three service
additions, the hostname, the root entry and the `ttyAMA0` getty.
It stopped at `FINISHED-42` after `0x4d1304035` instructions. The clean
disk used 140,725,248 bytes. The [metadata checker](../tools/osad-raw/)
accepted this disk and rejected the earlier mounted root.

## Start from the disk alone

Supply the original firmware and variable template, with no ISO or
saved RAM. Writes during this boot go to a separate OSAD.

```
app/osemu_arm64 --target-osad=installed8.osad --target-out=cold8.osad \
  '--uefi-dialog=ARMSETUP login: ' "$VARS" <"$ROM" >cold8.serial 2>cold8.stop
```

The ISO's GRUB binary reported the missing volume `alpine-virt 3.22.2
aarch64`, then continued from the FAT32 partition. Linux discovered
`vda1 vda2`, mounted ext4 on `vda2` and started OpenRC. The installed
system remounted root read/write and reached `ARMSETUP login: ` on
`ttyAMA0` after `0x1767e2777` instructions. OpenRC warned of clock
skew because the firmware clock restarted at midnight. This offline
test stops at getty without provisioning accounts.

### Run with temporary writes

For a boot check, replace the output argument with `--target-discard`.

```
app/osemu_arm64 --target-osad=installed8.osad --target-discard \
  '--uefi-dialog=ARMSETUP login: ' "$VARS" <"$ROM" >temporary.serial 2>temporary.stop
```

The guest sees the same writable drive and write budget. Writes remain
visible for the entire run, including any guest restart followed with
`--reboot`. At exit the private arena is released without writing an OSAD.
The original file stays unchanged. This avoids an additional output disk
on the host. It still requires the full in-memory target arena.

Use this option immediately after `--target-osad=DISK` or `--target=GIB,MIB`
in UEFI shell and non-saving dialog modes. A non-saving checkpoint resume
is allowed. Saving or resaving a checkpoint needs `--target-out=NEW.osad`
so that the new checkpoint has a matching disk. Firmware variable export
remains separate.

In the Alpine test, the terminal transcript matched the persistent run
byte for byte. The CPU stopped at the same PC after `0x1767e2777`
instructions. The SHA-256 of `installed8.osad` was unchanged.

### Set the boot date

To avoid the clock warning, start a day after installation.

```
app/osemu_arm64 --rtc=2026-01-02 --target-osad=installed8.osad --target-out=day8.osad \
  '--uefi-dialog=ARMSETUP login: ' "$VARS" <"$ROM" >day8.serial 2>day8.stop
```

The EFI clock set Linux time to `2026-01-02T00:00:30 UTC`. The
installed guest reached login at `0x176358e1f` retired instructions
without a clock warning.

## Compare with QEMU

Use a filesystem supporting sparse files or allow space for the full
8 GiB. Generate a matching device tree with only the second VirtIO
socket at `0x0a000200`. The blank disk passed to the DTB command
supplies the device configuration. QEMU boots the installed disk in
snapshot mode. Enter `quit` at the QEMU monitor once the serial file
reaches the installed login prompt.

```
raw/osad_raw --to-raw installed8.osad installed8.raw
app/osemu_arm64 --target=8,384 --target-out=probe8.osad --uefi-dtb "$VARS" <"$ROM" >probe8.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 \
  -smp 1 -m 256M -nodefaults -display none -monitor stdio -serial file:q8.serial \
  -rtc base=2026-01-01T00:00:00,clock=vm -dtb probe8.dtb \
  -drive if=pflash,format=raw,unit=0,file="$ROM",readonly=on \
  -drive if=pflash,format=raw,unit=1,file="$VARS",snapshot=on \
  -drive if=none,file=installed8.raw,snapshot=on,format=raw,id=disk \
  -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.1
tail -c 1449 cold8.serial >openrc.serial
tail -c 1449 q8.serial | cmp - openrc.serial
shasum -a 256 openrc.serial
```

QEMU 11.0.2 matched the first 1,206 firmware and early kernel bytes.
Linux reported a different CPU ID and boot times. All 1,449 bytes from
the OpenRC banner through the login prompt matched, including the clock
warnings. The SHA-256 of this suffix was
`e60fc3705324b29c731cb216301df6278525ea6e72b9e82989d6cb8509f3c6ae`.

Repeating the comparison with QEMU's `-rtc base=2026-01-02T00:00:00,clock=vm`
and the dated OsEmu boot above gave 1,234 matching bytes from the OpenRC
banner to login, with SHA-256
`49c4633b8c95a5e6c81e5a3d220c0d758506df8cf909672a3aa2ee36854bb89f`.
