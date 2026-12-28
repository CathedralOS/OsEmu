# Install Alpine above the LBA28 limit

Boot a private Alpine 3.22.2 x86-64 virt CD through OVMF and install a
minimal system onto an empty 256 GiB [SATA disk](../devices/ahci/).
Both partitions begin beyond the 128 GiB boundary. This exercises GPT
backup writes at the end of the drive, FAT32, ext4, NCQ, MSI, a SATA
optical drive and a fresh UEFI boot without the CD.

| Device | First LBA | Last LBA | Size | Contents |
| --- | ---: | ---: | ---: | --- |
| `/dev/sda1` | 270532608 | 270925823 | 192 MiB | EFI System Partition, GRUB, kernel and initramfs |
| `/dev/sda2` | 270925824 | 271450111 | 256 MiB | ext4 root, Alpine base packages, kernel modules |

Use fresh paths for every output. The guest commands below partition
and format **the blank emulated drive**. Send them only through the
runner with the indicated options. Never run them in your host shell.
The [OSAD budget](../devices/ata_stream/) permits up to 512 MiB of
allocated pages, independent of the logical size. Allow several GiB of
host space if retaining all intermediate checkpoints.

## Boot the installer

Prepare `build/live-alpine.iso` using the
[live CD instructions](reset-frame.md#exercise-the-live-system).
Use the same ISO for every restore. These commands use a matching
Homebrew QEMU 11.0.2 firmware pair. Run them from the OsEmu root.

```
omega build --build-dir build/reset apps/reset/build.omg
omega build --build-dir build/osfc tools/osfc/build.omg
R=build/reset/osemu_reset
F=build/osfc/osfc
FW=/opt/homebrew/share/qemu
CODE="$FW/edk2-x86_64-code.fd"
VARS="$FW/edk2-i386-vars.fd"
LIVE=build/live-alpine.iso
"$R" --ram=1024 --cpu=x86-64-v2 --ahci-cd-msi --rtc=2026-12-28 \
  --steps=30000000000 \
  $'--save-dialog=localhost login:\nroot\n# \nPS1="# "; cat /etc/alpine-release; cat /proc/partitions; cat /etc/apk/repositories; echo START-$((6*7))\nSTART-42' \
  --sparse=256,512 --cdrom "$LIVE" "$VARS" \
  < "$CODE" > build/login.osfc 2> build/login.log
```

The live system runs its stock init and OpenRC. Check for `3.22.2`,
`268435456 sda` in KiB and `START-42`. Require exit status zero and a
nonempty checkpoint after each stage. The serial matcher checks for a
prompt or marker. Check the actual guest results in stderr before
continuing. An echoed command by itself is insufficient.

## Install from local packages

The virt CD has `sfdisk`, `e2fsprogs` and `alpine-base` in its offline
repository. Some packages for the usual `setup-disk` path are missing.
Use Alpine's `setup-bootable` to populate the ESP and APK's alternate
root support for the installed system. No network device is required.

```
"$R" --ram=1024 --cpu=x86-64-v2 --load --steps=18000000000 \
  '--save-shell=apk add --no-network --no-progress sfdisk e2fsprogs && printf "label: gpt\nstart=270532608,size=393216,type=U\nstart=270925824,size=524288,type=L\n" | sfdisk /dev/sda; sfdisk --verify /dev/sda; cat /proc/partitions; modprobe vfat; modprobe ext4; mkfs.vfat /dev/sda1 && mount -t vfat /dev/sda1 /mnt && setup-bootable -u /media/cdrom /mnt; echo COPY-$?; ls /mnt; ls -l /mnt/efi/boot; cat /mnt/boot/grub/grub.cfg; cat /mnt/.alpine-release; sync' \
  --cdrom "$LIVE" < build/login.osfc > build/esp.osfc 2> build/esp.log
```

Look for `No errors detected.`, the two ranges above, `COPY-0` and
`bootx64.efi` (724,992 bytes). The new partition table spans
536,870,912 sectors.

```
"$R" --ram=1024 --cpu=x86-64-v2 --load --steps=18000000000 \
  '--save-shell=umount /mnt && mkfs.ext4 -q -L OSEMU /dev/sda2 && mount -t ext4 /dev/sda2 /mnt && echo INSTALLED-$((6*7)) > /mnt/marker && apk --no-network --no-progress -p /mnt --initdb --keys-dir /etc/apk/keys --repositories-file /etc/apk/repositories add alpine-base; echo ROOTFS-$?; chroot /mnt /bin/busybox cat /etc/alpine-release; cat /mnt/marker; df -h /mnt; sync' \
  --cdrom "$LIVE" < build/esp.osfc > build/root.osfc 2> build/root.log
```

APK installed 27 packages. The guest printed `ROOTFS-0`, `3.22.2` and
`INSTALLED-42`. Verify that `df` names `/dev/sda2` at `/mnt`.

## Configure the installed system

Use modules matching the live kernel, preserve the serial console, set a
distinct hostname and direct GRUB to the ext4 root on the first SATA
drive. Sync and unmount both filesystems before extracting the disk.

```
"$R" --ram=1024 --cpu=x86-64-v2 --load --steps=45000000000 \
  '--save-shell=cp -a /.modloop/modules /mnt/lib/ && echo MODULES-$((7*6)); du -sh /mnt/lib/modules; cp /etc/inittab /mnt/etc/inittab; echo AHCISETUP > /mnt/etc/hostname; echo /dev/sda2 / ext4 defaults 0 0 >/mnt/etc/fstab; cp -a /etc/runlevels/boot /etc/runlevels/shutdown /mnt/etc/runlevels/; chroot /mnt rc-update add devfs sysinit; chroot /mnt rc-update add mdev sysinit; chroot /mnt rc-update add dmesg sysinit; cat /mnt/etc/hostname; sync; umount /mnt && mount -t vfat /dev/sda1 /mnt && printf "linux /boot/vmlinuz-virt modules=sd-mod,ahci,ext4 root=/dev/sda2 rootfstype=ext4 rw console=ttyS0 nokaslr noapic nosmp\ninitrd /boot/initramfs-virt\nboot\n" >/mnt/boot/grub/grub.cfg && cat /mnt/boot/grub/grub.cfg; sync; umount /mnt && echo FINISHED-$((6*7))' \
  --cdrom "$LIVE" < build/root.osfc > build/installed.osfc 2> build/installed.log
```

The log contained `MODULES-42`, 109.1 MiB of modules, three successful
service additions, `AHCISETUP`, the new kernel line and `FINISHED-42`.
The checkpoint at 21,743,993,684 steps recorded 3,664 SATA disk
commands and 756 optical commands. Neither port reported an error.
All 4,420 MSI deliveries succeeded.

## Verify the disk and boot without the CD

Extract only the disk from the final checkpoint. The
[metadata check](../tools/osad-raw/#check-an-installation) uses the OSAD
stream directly, including the GPT backup at the end of the logical drive.

```
omega build --build-dir build/osad tools/osad-raw/build.omg
"$F" --info build/installed.osfc
"$F" --primary build/installed.osfc > build/system.osad
build/osad/osad_raw --check-alpine build/system.osad
```

The installation used 3,380 of 8,192 pages. The extracted OSAD
measured 221,540,864 bytes. In a fresh process, supply the original
VARS template and OVMF code, attach only the installed OSAD and wait
for the new hostname.

```
"$R" --ram=1024 --cpu=x86-64-v2 --ahci-msi --rtc=2026-12-28 \
  --steps=30000000000 '--dialog=AHCISETUP login:' \
  --sparse=256,512 "$VARS" build/system.osad \
  < "$CODE" > build/installed.serial 2> build/disk-boot.log
```

OVMF started `UEFI OsEmu SATA Disk` on `Pci(0x3,0x0)/Sata(0x0,0xFFFF,0x0)`.
The Alpine CD's GRUB binary first reported a missing device named
`alpine-virt 3.22.2 x86_64`. It continued from the FAT32 volume and
loaded both kernel and initramfs. Linux found `sda1 sda2`, mounted
`EXT4-fs (sda2)`, and started OpenRC 0.62.6. OpenRC remounted the
installed root read/write. Starting again at midnight caused a clock
skew warning. The runner returned zero at `AHCISETUP login:` after
450 AHCI commands, zero errors and zero MSI refusals. Writes during
this second run stayed private. A second boot with `--rtc=2026-12-29`
reached the same login without the warning. This is an offline test image with
no account provisioning or package upgrade setup.

## Compare with QEMU

The raw disk has 256 GiB of logical data. Only use this step on a
filesystem supporting sparse files or with room for the full image.
Choose a fresh output name and a private VARS copy. Snapshot mode
discards guest writes when QEMU exits.

```
build/osad/osad_raw --to-raw build/system.osad build/system.raw
cp "$VARS" build/compare-vars.fd
qemu-system-x86_64 -machine pc -accel tcg -cpu Haswell -smp 1 -m 1024M \
  -nodefaults -display none -serial mon:stdio -nic none -no-reboot \
  -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file=build/compare-vars.fd \
  -device VGA,addr=0x2 -device ich9-ahci,id=sata,addr=0x3 \
  -drive if=none,id=target,file=build/system.raw,format=raw,snapshot=on \
  -device ide-hd,drive=target,bus=sata.0,bootindex=1
```

QEMU 11.0.2 with TCG booted the same OsEmu installation from disk
alone, including the same missing CD label message. It reached
`AHCISETUP login:` on ttyS0. Use Ctrl-A then C to switch to the
monitor and enter `quit`.
