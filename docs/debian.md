# Debian 13 netinst through SeaBIOS

OsEmu and QEMU TCG produced the same 640 × 480 Debian installer menu
after pressing Down to select **Install**. The guest started at the x86
reset vector and read the unmodified amd64 ISO through the emulated
ATAPI drive. This check covers BIOS boot, PS/2 input, display and
checkpoint restore. The [offline installation](#finish-installation-and-export-the-primary-disk) later completed with an 8 GiB disk.

## Inputs

Run from the OsEmu checkout on Linux x86-64. The comparison used OsEmu
`2f2c0c1`, Silicon `c367b36`, Omega `67a11e155d7`, QEMU 10.0.13
and Debian SeaBIOS 1.16.3. Use the same system and VGA ROMs on both sides.
Keep the ISO, firmware and checkpoints under the ignored build directory.

The [Debian CD server](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/)
published the following SHA-512 in `SHA512SUMS`. If the current release
changes, obtain the same image from the [Debian CD archive](https://cdimage.debian.org/mirror/cdimage/archive/).

```sh
mkdir -p build/debian
D=build/debian
ISO=$D/debian-13.8.0-amd64-netinst.iso
echo "825d85a068532854f81c2d99a1890d8dfa969beeafd2ace976d86fb22ca5a3b0e4012f8b681682e668db3b883bd5f4e3dcdbdb2685f945a27aef0230558eaadb  $ISO" | sha512sum -c -
```

Require an `OK` result. The verified ISO contains 794,820,608 bytes.
Adjust the firmware directory below to the local QEMU installation.
The [VGA packer](seabios.md#add-a-vga-bios) adds a prefix that OsEmu
publishes through fw_cfg. QEMU loads the VGA ROM separately.

```sh
FW=/usr/share/seabios
ROM=$FW/bios-256k.bin
VGA=$FW/vgabios-stdvga.bin
omega build --build-dir build/reset apps/reset/build.omg
RUN=build/reset/osemu_reset
omega run tools/vga-rom/build.omg <"$VGA" >"$D/video.prefix"
cat "$D/video.prefix" "$ROM" >"$D/display.rom"
sha256sum "$ROM" "$VGA" "$D/display.rom"
```

| File | SHA-256 |
| --- | --- |
| bios-256k.bin | `fc6d2ea888862e6b26d53fb877ab712324726eb8f44eb6baf076c64a31f1c3fb` |
| vgabios-stdvga.bin | `88277c3ebff60fe83696d99d44b7eee4426112ee1763c87347c30a5b75781932` |
| display.rom | `6548bb23c854375636f6ad534d92f60c87d212b1f93be728347a90c5d56487ed` |

## Stop the countdown and select Install

Use one CPU, 512 MiB of RAM, the default PIIX controller and no hard disk.
Each save must exit 0. Resume with the same ISO. The step count and input
offsets on each restore start at zero relative to that checkpoint.

```sh
"$RUN" --ram=512 --progress=10000000 --save-at=50000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/boot.osfc" 2>"$D/boot.log"
"$RUN" --ram=512 --load --progress=10000000 --save-at=100000000 --map-iso "$ISO" \
  <"$D/boot.osfc" >"$D/150m.osfc" 2>"$D/150m.log"
"$RUN" --ram=512 --load --progress=10000000 \
  '--save-at=80000000,5000000:key:114:1:1,9000000:key:114:1:0' --map-iso "$ISO" \
  <"$D/150m.osfc" >"$D/earlydown.osfc" 2>"$D/earlydown.log"
"$RUN" --ram=512 --load --frame=1 --map-iso "$ISO" \
  <"$D/earlydown.osfc" >"$D/earlyshot.ppm" 2>"$D/earlyshot.log"
```

Check `boot.log` for `Booting from 0000:7c00` and
`ISOLINUX 6.04 20250413 ETCD`. The next log records VBE mode 4112.
The Down key uses extended set 2 scan code 114. Here the press and
release occurred at absolute steps 155,000,000 and 159,000,000.
The checkpoint at 230,000,000 occupied 3,584,400 bytes.
The frame command returns 1 with `budget exhausted` after one more
step. Check the reason in the log before using the image.

Input timing matters. Without the key, the menu at step 205,000,001
showed one second remaining before speech synthesis. Starting the key
sequence at step 205,000,000 was too late to reproduce the selection.
Avoid comparing countdown frames against a host wall-clock delay.

## Compare the screen with QEMU

```sh
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 512 -nic none \
  -vga std -serial file:"$D/qemu.serial" -nographic -boot order=d \
  -debugcon file:"$D/qemu.debug" -global isa-debugcon.iobase=0x402 \
  -bios "$ROM" -cdrom "$ISO" -no-reboot -monitor stdio
```

In the QEMU monitor, wait for the menu to appear and press Down before
the countdown expires. Allow the guest to redraw before capturing.
The reference run sent Down after three seconds and captured one
second later.

```
sendkey down
screendump build/debian/qemu-down.ppm
```

Use another terminal from the OsEmu root to compare the images.

```sh
cmp build/debian/earlyshot.ppm build/debian/qemu-down.ppm
sha256sum build/debian/earlyshot.ppm build/debian/qemu-down.ppm
```

Both P6 images contained 921,615 identical bytes with SHA-256
`70d4bcc6205b8d14c1ff9c9ef34da4123fc9b1452939f5caddf71d5335c938ce`.

## Inspect the boot arguments

Press Tab on the selected entry. The reference monitor received
`sendkey tab` one second after the Down capture. After another second
run `screendump build/debian/qemu-tab.ppm`, then `quit`.
In OsEmu, start from the selected entry and use set 2 scan code 13.

```sh
"$RUN" --ram=512 --load --progress=10000000 \
  '--save-at=15000000,0:key:13:0:1,4000000:key:13:0:0' --map-iso "$ISO" \
  <"$D/earlydown.osfc" >"$D/tab.osfc" 2>"$D/tab.log"
"$RUN" --ram=512 --load --frame=1 --map-iso "$ISO" \
  <"$D/tab.osfc" >"$D/tabshot.ppm" 2>"$D/tabshot.log"
cmp "$D/tabshot.ppm" "$D/qemu-tab.ppm"
```

The editor showed `/install.amd/vmlinuz` and `initrd=/install.amd/initrd.gz`.
The frame command again returned 1 with `budget exhausted`. Both images
had SHA-256 `c207015ff6b29af72478d383b0876b32089bdb04b8040b29a6d3a1d35124df5a`.
Capture before making any edits. This comparison does not exercise the
Linux kernel or installer userspace.

## Check continuity across restores

Reproduce the Tab checkpoint in a single cold run. The four keyboard
events now use absolute step counts from reset.

```sh
PLAN='245000000,155000000:key:114:1:1,159000000:key:114:1:0,230000000:key:13:0:1,234000000:key:13:0:0'
"$RUN" --ram=512 --progress=10000000 --save-at="$PLAN" --map-iso "$ISO" \
  <"$D/display.rom" >"$D/whole.osfc" 2>"$D/whole.log"
cmp "$D/whole.osfc" "$D/tab.osfc"
```

Both runs returned 0 and produced byte-identical 3,584,400-byte
checkpoints at step 245,000,000. Their SHA-256 was
`d1ffc1f38685858ca4c7a1681c0a11244a2a39a4ba0aeb60ffe7c08fdaa83ac0`.

As a negative control, passing the Alpine virt 3.22.2 x86-64 ISO instead
of the Debian ISO to the Tab frame command returned 2 with
`OSFC needs the original optical image` and produced zero image bytes.

## Start the text installer with an IDE disk

Use a fresh directory for the generated media. This experiment uses
1 GiB of RAM, a blank sparse 8 GiB primary disk with a 4 GiB write
budget, and PIIX DMA. The initial run used the PC and x86 changes in
OsEmu `fad3ac0` and Silicon `5b6bb27` with the bootstrap processor
from `5eb665f`. Keep each OSFC and OSAD pair together.

```sh
dd if=/dev/zero of="$D/ide-vars.fd" bs=65536 count=1 conv=excl
"$RUN" --ram=1024 --piix-dma --boot=cd --progress=10000000 \
  '--save-at=230000000,155000000:key:114:1:1,159000000:key:114:1:0' \
  --sparse=8,4096 --save-osad="$D/ide.osad" --map-iso "$ISO" "$D/ide-vars.fd" \
  <"$D/display.rom" >"$D/ide.osfc" 2>"$D/ide.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/ide.osad" \
  --map-iso "$ISO" <"$D/ide.osfc" >"$D/ide.ppm" 2>"$D/ide-frame.log"
"$RUN" --ram=1024 --load --progress=10000000 \
  '--save-at=1000000000,0:key:90:0:1,4000000:key:90:0:0' \
  --load-osad="$D/ide.osad" --save-osad="$D/kernel.osad" --map-iso "$ISO" \
  <"$D/ide.osfc" >"$D/kernel.osfc" 2>"$D/kernel.log"
```

For the QEMU reference create a disposable raw disk and use an overlay.

```sh
(set -C; : >"$D/new.raw") && truncate -s 8G "$D/new.raw" || exit 1
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 -nic none \
  -vga std -serial file:"$D/qide.serial" -display none -boot order=d \
  -bios "$ROM" -cdrom "$ISO" \
  -drive file="$D/new.raw",format=raw,if=ide,index=0,snapshot=on \
  -no-reboot -monitor stdio
```

Send `sendkey down 50` at the BIOS menu, wait for the redraw, then
`screendump build/debian/qide2.ppm`. This matched `ide.ppm` byte
for byte with SHA-256
`70d4bcc6205b8d14c1ff9c9ef34da4123fc9b1452939f5caddf71d5335c938ce`.
Send `sendkey ret 50` and wait for **Select a language**. The QEMU
reference reached the 1280 × 800 screen with English highlighted.

On OsEmu the Enter schedule loaded the kernel and initramfs via
SeaBIOS, switched to VGA mode 114 and entered long mode at
`0x100200`. The checkpoint at 1,230,000,000 steps had RIP
`0xffffffff98e8eb04` and no allocated hard disk pages.

## Time the optical transfer

The first four ten-million-step samples after Enter all reached
SeaBIOS at `0xfaa41`, a 32-bit address override followed by REP INSW.
For each runner, resume the **same** menu pair from step 230,000,000
and stop at 260,000,001. The odd budget allows stopping between the
port read and its pending store. The reference and candidate must
agree even if the checkpoint lands there.

```sh
# Set RUN to the executable and N to a fresh output basename for each run.
time taskset -c 4 "$RUN" --ram=1024 --load --progress=10000000 \
  '--save-at=30000001,0:key:90:0:1,4000000:key:90:0:0' \
  --load-osad="$D/ide.osad" --save-osad="$D/$N.osad" --map-iso "$ISO" \
  <"$D/ide.osfc" >"$D/$N.osfc" 2>"$D/$N.log"
# After the first measured pair with N=c1 and N=b1
cmp "$D/b1.osfc" "$D/c1.osfc"
cmp "$D/b1.osad" "$D/c1.osad"
cmp "$D/b1.log" "$D/c1.log"
```

The baseline used OsEmu `0112645` with Silicon `fdf99e2`. The
candidate added the optical transfer path and Silicon `a3aad0c`.
Both used release Omega `67a11e155d7`. Exclude one warm-up pair.
Alternate execution order starting with the candidate. Seconds include
restoring the machine and optical mapping, guest execution, and saving
the machine and disk. Other builds and guest work shared this host.

| Pair | Baseline elapsed | Candidate elapsed | Baseline user | Candidate user |
| --- | ---: | ---: | ---: | ---: |
| 1 | 14.314 | 6.754 | 7.553 | 4.130 |
| 2 | 11.523 | 5.546 | 7.436 | 4.045 |
| 3 | 20.145 | 6.203 | 8.170 | 4.168 |
| 4 | 17.204 | 5.503 | 8.134 | 4.133 |
| 5 | 11.993 | 6.818 | 8.606 | 4.277 |
| Median | 14.314 | 6.203 | 8.134 | 4.133 |

Every pair matched all three files. The OSFC SHA-256 was
`7b6a112ce8a60e2df351349f8c2656bcaa6df41b01121ac358f3d2db3c47f185`.
Median elapsed time fell 56.7% and user CPU time fell 49.2%. This
interval covers only part of the boot. QEMU has no corresponding
OsEmu step counter, so the result gives no TCG ratio.

The accelerated runner also repeated the one-billion-step Enter
schedule from `ide.osfc` with fresh `fast-linux` outputs. All three
files matched the original `kernel` outputs, including the switch
to long mode and the subsequent execution in Linux. The machine
checkpoint SHA-256 was
`87bb4c18219de01945c9f39fae4d5d4519e99568084e41a38f5300d613a61305`.

## Reach the Debian installer

Continue the IDE experiment without further keyboard input. The first
two runs here used the same runner as `kernel`. The final stage and
frame used the optical transfer candidate above. These runs used
paired checkpoints at each boundary. A single uninterrupted run
through all 10,230,000,000 steps remains to be checked.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=2000000000 \
  --load-osad="$D/kernel.osad" --save-osad="$D/init.osad" --map-iso "$ISO" \
  <"$D/kernel.osfc" >"$D/init.osfc" 2>"$D/init.log"
"$RUN" --ram=1024 --load --progress=10000000 --save-at=3000000000 \
  --load-osad="$D/init.osad" --save-osad="$D/installer.osad" --map-iso "$ISO" \
  <"$D/init.osfc" >"$D/installer.osfc" 2>"$D/installer.log"
"$RUN" --ram=1024 --load --progress=10000000 --save-at=4000000000 \
  --load-osad="$D/installer.osad" --save-osad="$D/stage2.osad" --map-iso "$ISO" \
  <"$D/installer.osfc" >"$D/stage2.osfc" 2>"$D/stage2.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/stage2.osad" \
  --map-iso "$ISO" <"$D/stage2.osfc" >"$D/stage2.ppm" 2>"$D/stage2-frame.log"
```

Both intermediate frames displayed
`mce: Unable to init MCE device (rc: -5)`. The warning did not
prevent the installer from starting. The final checkpoint reported
`0x1230c6` DMA bytes read, zero DMA errors and no allocated disk pages.
The frame command returned 1 with `budget exhausted` as expected.

On the QEMU reference above, use `screendump build/debian/qlang8.ppm`
after the language selector has drawn. Both 1280 × 800 PPMs showed
English selected, with matching controls and text. The files were
byte-identical with SHA-256
`28bf23c79e06344ad9910180c037d525f6427acdbca0b6930c3e3695212ab8bc`.

```sh
cmp "$D/stage2.ppm" "$D/qlang8.ppm"
sha256sum "$D/stage2.ppm" "$D/qlang8.ppm"
```

## Inspect storage from BusyBox

From the language selector, press left Alt+F2 and then Enter. This
uses the installer console provided by the unmodified ISO. Continue
with the same optical transfer runner and the [compact keyboard
planner](../tools/key-plan/).

```sh
KEYS=build/compact/key_plan
SWITCH='350000000,0:key:17:0:1,2000000:key:6:0:1,4000000:key:6:0:0,6000000:key:17:0:0,70000000:key:90:0:1,74000000:key:90:0:0'
"$RUN" --ram=1024 --load --progress=10000000 --save-at="$SWITCH" \
  --load-osad="$D/stage2.osad" --save-osad="$D/console.osad" --map-iso "$ISO" \
  <"$D/stage2.osfc" >"$D/console.osfc" 2>"$D/console.log"
CMD=$("$KEYS" 100000000 300000 'uname -a; cat /proc/partitions; ls /sys/block; cat /proc/cmdline' --compact --enter) || exit 1
"$RUN" --ram=1024 --load --progress=10000000 --save-at="$CMD" \
  --load-osad="$D/console.osad" --save-osad="$D/disks.osad" --map-iso "$ISO" \
  <"$D/console.osfc" >"$D/disks.osfc" 2>"$D/disks.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/disks.osad" \
  --map-iso "$ISO" <"$D/disks.osfc" >"$D/disks.ppm" 2>"$D/disks-frame.log"
```

BusyBox 1.37.0 opened an ash root prompt. At step 10,680,000,000
the guest reported Linux `6.12.117+deb13-amd64` on x86_64. The
kernel command line used `/install.amd/vmlinuz`, `vga=788` and
`/install.amd/initrd.gz`. Both `/sys/block` and `/proc/partitions`
showed the devices below. The disk was still blank.

| Device | Major | Minor | 1 KiB blocks |
| --- | ---: | ---: | ---: |
| sda | 8 | 0 | 8,388,608 |
| sr0 | 11 | 0 | 776,192 |

## Configure an isolated installation from the shell

Use only the disposable blank guest disk verified above. The following
settings let the installer replace the partition table without further
confirmation. Keep the NIC detached. The installer shell, checkpoint
and host argument list can expose typed credentials. Replace both
`TEMP-PASS` markers with the same throwaway test string. Never reuse
a real password or expose the resulting system to a network.

Start at `disks` and keep the same shell open across all saves. For
each line below generate one compact plan with Enter, using the
schedule below. Restore the preceding machine and disk pair as in
the BusyBox example. Keep mapping the same ISO. The installer requires
a filename argument to `debconf-set-selections` on this image.

```sh
echo 'd-i netcfg/get_hostname string orbit' >/tmp/p; debconf-set-selections /tmp/p; echo $?; debconf-get netcfg/get_hostname
p(){ printf 'd-i %s\n' "$@" >>/tmp/p; }; p 'debian-installer/locale string en_US.UTF-8' 'keyboard-configuration/xkb-keymap select us' 'netcfg/enable boolean false' 'time/zone string Etc/UTC'
p 'hw-detect/load_firmware boolean false' 'clock-setup/utc boolean true' 'clock-setup/ntp boolean false' 'passwd/root-login boolean false' 'passwd/user-fullname string Test' 'passwd/username string test'
p 'passwd/user-password password TEMP-PASS' 'passwd/user-password-again password TEMP-PASS' 'partman-auto/disk string /dev/sda' 'partman-auto/method string regular' 'partman-auto/choose_recipe select atomic'
p 'partman-partitioning/confirm_write_new_label boolean true' 'partman/choose_partition select finish' 'partman/confirm boolean true' 'partman/confirm_nooverwrite boolean true' 'apt-setup/use_mirror boolean false'
p 'apt-setup/cdrom/set-first boolean false' 'apt-setup/services-select multiselect' 'pkgsel/upgrade select none' 'pkgsel/run_tasksel boolean false' 'grub-installer/only_debian boolean true'
p 'grub-installer/bootdev string /dev/sda' 'finish-install/reboot_in_progress note' 'debian-installer/exit/poweroff boolean true'; cat /tmp/p
debconf-set-selections /tmp/p; echo seed-$?; debconf-get partman-auto/disk
```

| Output | Line | Additional steps | Initial delay | Key edge gap |
| --- | ---: | ---: | ---: | ---: |
| seed0 | 1 | 320000000 | 0 | 300000 |
| seed1 | 2 | 260000000 | 80000000 | 300000 |
| seed2 through seed6 | 3 through 7 | 180000000 each | 0 | 300000 |
| seeded | 8 | 2800000000 | 0 | 300000 |

Check the last frame for `seed-0` and `/dev/sda`. The disk still
had zero allocated pages. Switch back with Alt+F1 and accept English
using the following plan. At the next save the location selector
highlighted United States. Accept that default with the second plan.

```sh
ENGLISH='500000000,0:key:17:0:1,2000000:key:5:0:1,4000000:key:5:0:0,6000000:key:17:0:0,70000000:key:90:0:1,74000000:key:90:0:0'
US='500000000,0:key:90:0:1,4000000:key:90:0:0'
```

Continue from the location selection (`us`) without input for
2,000,000,000 steps. The `media` frame showed **Configure the
keyboard** with American English highlighted. Accept the selection,
then switch to the log console on tty4. These steps used OsEmu
`25ff96d` and Silicon `1f8a000` starting with the restore of `media`.

| Output | Input | Save plan |
| --- | --- | --- |
| keymap | media | `3500000000,0:key:90:0:1,4000000:key:90:0:0` |
| install-log | keymap | `120000000,0:key:17:0:1,2000000:key:12:0:1,4000000:key:12:0:0,6000000:key:17:0:0` |
| detect | install-log | `3500000000` |

The log warned about missing gzip and keyboard cache paths during
console setup. The installer continued. It mounted `/dev/sr0` as
ISO 9660, identified the official Debian 13.8.0 amd64 netinst
medium and selected `load-cdrom`. The package retriever warned
about missing uncompressed and contrib indices. The log showed
retrieval of `apt-cdrom-setup`, `apt-mirror-setup`, `apt-setup-udeb`
and `base-installer`. PIIX reported 0x376926 read bytes, no errors
and no writes to the blank primary disk.

Continue on tty4 with no new input. The `udeb` and `udeb2` checkpoints
each advanced 10,000,000,000 steps, followed by 20,000,000,000 for
`partman`. The names describe the packages shown in the log.

| Output | Input | Save plan |
| --- | --- | --- |
| udeb | detect | `10000000000` |
| udeb2 | udeb | `10000000000` |
| partman | udeb2 | `20000000000` |

At 65,080,000,000 cumulative steps anna had retrieved partitioning
components including partman-auto, partman-base and partman-ext3.
The last visible entry was retrieval of mtd-core-modules for kernel
6.12.117. The restored PPM SHA-256 was
`8e1b67ef3012d5d379b4c6e1ad12c6a4a1e9c84ee4a065a850101d9931126f8d`.
PIIX DMA reported 13,035,814 bytes read, zero written and no errors.
The installer had yet to write a partition table.

### Profile the next package retrieval

From `partman`, run OsEmu 9ece6b0 with Silicon dc25f04, release Omega
67a11e155d7 and the same ISO on Linux x86-64.

```sh
time taskset -c 4 "$RUN" --ram=1024 --load --profile --progress=10000000 \
  --save-at=150000000 --load-osad="$D/partman.osad" \
  --save-osad="$D/sample.osad" --map-iso "$ISO" \
  <"$D/partman.osfc" >"$D/sample.osfc" 2>"$D/sample.log"
```

Linear page 0x565355faf000 in context 0x3f62f000 accounted for
1,665 of 2,289 samples. The top PC at 0x565355fafb36 accounted for
35–36 samples. Many short register instructions share this page.

An experimental path reused the trailing bytes of a validated qword
to issue a second cached register instruction when the PC accepted
one more clock. One warm-up and three alternating pairs matched
the profile log, OSFC and OSAD byte for byte. Baseline elapsed times
were 12.503, 13.681 and 14.447 seconds. The experimental path took
14.636, 14.378 and 15.295 seconds. All three user CPU times also
increased. The change was discarded. These times include checkpoint
loading, ISO validation and output.

### Inspect hardware detection

Continue from the offline installation's `partman` checkpoint. Keep
the installer shell on tty2 open. The first continuation used the
earlier reset build with the PC platform from 25ff96d. The rest used
the 4,096-clock PC build (2ba57b6, Silicon 38fcd85).

| Output | Input | Save plan |
| --- | --- | --- |
| modules | partman | `15000000000` |
| tty1 | modules | `110000000,0:key:17:0:1,2000000:key:5:0:1,4000000:key:5:0:0,6000000:key:17:0:0` |
| ethdetect | tty1 | `2000000000` |
| network | ethdetect | `3500000000` |
| niclog | network | `120000000,0:key:17:0:1,2000000:key:12:0:1,4000000:key:12:0:0,6000000:key:17:0:0` |
| discover | niclog | `7000000000` |

The installer retrieved the XFS kernel modules. The log console
stopped at `Menu item 'ethdetect' selected` and tty1 was blank blue.
Switch to tty2 and inspect the last processes with a compact plan.
As before, keep shell captures private.

```sh
LIST=$("$KEYS" 160000000 600000 'clear; ps | tail -18' --compact --enter --delay=45000000) || exit 1
PLAN="160000000,0:key:17:0:1,2000000:key:6:0:1,4000000:key:6:0:0,6000000:key:17:0:0,${LIST#*,}"
```

Use `$PLAN` for `discover` to `procs`, then `250000000` from `procs`
to `processes`. At step 93,220,000,000 the console showed udpkg
configuring ethdetect, hw-detect and a running `depmod -a`. The log
alone could not distinguish module processing from a wait for input.
PIIX DMA reported 33,706,278 bytes read, no writes and no errors.
The blank sparse primary disk still matched `modules` byte for byte.

### Continue without an Ethernet adapter

Keep the same media and restore the `processes` checkpoint.
Switch to tty4 to follow the installer log. Then check the actual
question on tty1 before sending Return.

| Input | Output | Save plan |
| --- | --- | --- |
| processes | depmod | `15000000000,0:key:17:0:1,2000000:key:12:0:1,4000000:key:12:0:0,6000000:key:17:0:0` |
| depmod | nicprompt | `110000000,0:key:17:0:1,2000000:key:5:0:1,4000000:key:5:0:0,6000000:key:17:0:0` |
| nicprompt | nonic | `500000000,0:key:90:0:1,4000000:key:90:0:0` |

The log reported the loopback interface and no missing firmware in
loaded modules. At 108,330,000,000 steps the network hardware dialog
offered a driver list with `no ethernet card` selected. Return
dismissed it. At 108,830,000,000 steps the installer showed an
empty blue surface. PIIX DMA reported 34,736,486 bytes read, zero
written and zero errors. The primary disk still matched `processes`.

Switch to OsEmu 8502efd and Silicon e2f8f8f. Continue from `nonic`
for 2,000,000,000 steps to `offline`. The installer reported
`No network interfaces detected` with Continue highlighted.
Send `1000000000,0:key:90:0:1,4000000:key:90:0:0` to save
`netcfg`. At step 111,830,000,000 the installer displayed the
hostname prompt with `debian` in the field despite the earlier
`orbit` selection. The primary disk remained blank.

### Reach account setup

Use the same runner. For each Return use key 90 down at step 0 and
up at step 4,000,000 of the indicated interval. Check tty1 after each
answer. The installer asked for credentials interactively.

| Input | Output | Steps | Action |
| --- | --- | ---: | --- |
| netcfg | hostname | 500,000,000 | Accept debian with Return |
| hostname | users | 1,500,000,000 | Wait for the root password dialog |
| users | lockroot | 200,000,000 | Return on the empty field |
| lockroot | confirmroot | 300,000,000 | Confirm empty with Return |
| confirmroot | fullname | 300,000,000 | Use `key_plan 300000000 3000000 Test --compact --enter` |
| fullname | username | 200,000,000 | Accept test with Return |

At step 114,830,000,000 tty1 prompted for the new user's password.
PIIX DMA still reported 34,736,486 bytes read, zero written and
zero errors. The primary disk matched `netcfg` byte for byte.

Enter a disposable password twice, checking that the second prompt
asks for verification. For each entry use the compact key plan with
300,000,000 steps, 1,000,000 spacing and Return. This run used 20
lowercase hexadecimal characters. Treat the key events and all guest
artifacts as sensitive. Continue without input for 2,000,000,000
steps. At 117,430,000,000 steps the installer offered US time zones
with Eastern highlighted. The disk still matched `username`.

### Long-mode decode availability

From the time zone menu use
`--save-at=3000000000,0:key:90:0:1,4000000:key:90:0:0`.
Resume twice more for 6,000,000,000 steps each with no input.
Name the first of the two six-billion-step results `discoverdisk`.
At cumulative step 132,430,000,000 tty1 still showed a blue screen.
PIIX DMA reported 36,157,926 bytes read with no writes or errors.
The primary disk matched `username`. The installer was still
running and no partition table had been written.

Measure from cumulative step 126,430,000,000 with Silicon dbffe40,
OsEmu 98d1e3e and the same build with the new profiler.

```sh
"$RUN" --ram=1024 --load --profile --progress=10000000 \
  --save-at=200000000 --load-osad="$D/discoverdisk.osad" \
  --save-osad="$D/$N.osad" --map-iso "$ISO" \
  <"$D/discoverdisk.osfc" >"$D/$N.osfc" 2>"$D/$N.log"
```

Both OSFCs, both OSADs and the logs excluding the additional
`profile long_mode=` line matched byte for byte. Three user pages
accounted for 2,485 of 3,045 samples. The [decode snapshot](../apps/profile/)
reported 2,074 direct, 367 scalar, 533 memory and 23 general secondary
matches. Another 39 matched the primary bank alone, nine lacked a
matching short decode and none were unavailable. A larger secondary
bank could therefore improve coverage by at most 1.6 percentage points
in this interval. These samples do not measure host CPU time.

### Check disk detection on the log console

From 132,430,000,000 steps, run for 5,000,000,000 steps and then
8,000,000,000 more without input. At 145,430,000,000 steps tty1
was still blue. The disk matched the checkpoint before both runs.
Switch to tty4 with
`--save-at=120000000,0:key:17:0:1,2000000:key:12:0:1,4000000:key:12:0:0,6000000:key:17:0:0`.
At 145,550,000,000 steps the log showed a temporary name resolution
failure during clock setup, then disk detection and selection of
`partman-base`. The installer fetched LVM and encryption components
from the CD. PIIX DMA reported 37,478,886 bytes read, zero writes
and zero errors. The primary disk still had zero allocated pages.
Retrieval of partitioning components does not imply that a partition
table exists. The tty4 PPM SHA-256 was
`87f84ac927e5a441b4d76e2e7696f5beb0586ac12609cfd4e8f996c10d5841b3`.

### Starting the partitioner

Resume the log console for 20,000,000,000 more steps with the
d4662b5 PC and Silicon 24deb1d. At 165,550,000,000 steps tty4
reported Btrfs, JFS and XFS support. Restore on the e29ec60 PC
with Silicon 4dfced1 and send Alt+F1 using
`--save-at=110000000,0:key:17:0:1,2000000:key:5:0:1,4000000:key:5:0:0,6000000:key:17:0:0`.
The installer displayed “Starting up the partitioner” at 34%.
The tty1 frame SHA-256 was
`573dfc1a7315251ba11de98fde98339ea72b7caa713167e24bfd4b47c68de201`.

Profile the next 1,000,000,000 steps with `--profile` and
`--progress=10000000`. At 166,660,000,000 steps PIIX still reported
37,478,886 bytes read, zero writes and zero errors. The disk matched
the log console checkpoint. Three user pages accounted for 12,608
of 15,258 samples. Only 39 samples lacked a short decode and 122
matched only the primary bank. The sequence at `0x7fd6efbabcd8`
and `0x7fd6efbabcdf` contained MOV, SHL and a scaled LEA. Silicon
87024d0 added it to the native translation verifier. These installer
measurements used the normal reset runner.

### Guided partitioning on a disposable disk

Starting at 166,660,000,000 steps, continue with no input for
5,000,000,000 and then 25,000,000,000 steps. The partitioner went
from 39% to the method selection screen. At 196,660,000,000 steps
the primary disk still had zero allocated pages. The menu PPM SHA-256
was `4fa609ed3b6733cef9a34799449074e6fb4bfc0f512be0da7fb2b14214189390`.

Keep the original disk checkpoints. Each run reads the preceding OSFC
and OSAD and writes a fresh pair. Use only the blank 8 GiB test disk.
For each row send Enter with
`--save-at=STEPS,0:key:90:0:1,4000000:key:90:0:0` and inspect tty1.

| Starting selection | Steps | Result |
| --- | ---: | --- |
| Guided – use entire disk | 500000000 | One ATA OsEmu PIO Disk at sda |
| 8.6 GB disk | 1500000000 | Scheme selection |
| All files in one partition | 3000000000 | Proposed ext4 root and swap |

At 201,660,000,000 steps the preview showed an 8.1 GB primary root
partition and 503.3 MB of logical swap. The PPM SHA-256 was
`a66c10381731662afcb32073a5eb95e7f8c3c25594611c8f28cfda8551112390`.
No pages had been allocated on the disk.

### First writes and replay

Select “Finish partitioning and write changes to disk” with the same
Enter schedule for 700,000,000 steps. Continue 2,000,000,000 steps
without input. The confirmation screen defaults to No. At this point
the OSAD SHA-256 was
`24ab3348e81b321190bb0284d7758521e89604a0e42bbb4ff3d7eb8f410959b5`.
The disk still had zero allocated pages.

On this disposable image only, select Yes with Left and Enter. Keep the
same two input files and separate destinations for both runners.

```sh
set -e
umask 077
PLAN='3000000000,0:key:107:1:1,4000000:key:107:1:0,20000000:key:90:0:1,24000000:key:90:0:0'
for name in baseline candidate
do
  "build/bench/$name" --ram=1024 --load --progress=10000000 \
    --save-at="$PLAN" --load-osad="$D/confirmpart.osad" \
    --save-osad="$D/$name.osad" --map-iso "$ISO" \
    <"$D/confirmpart.osfc" >"$D/$name.osfc" 2>"$D/$name.log"
done
for ext in log osfc osad
do
  cmp "$D/baseline.$ext" "$D/candidate.$ext"
done
```

Using the e29ec60 PC with Silicon 4dfced1 and the 7d612f0 address loop
candidate, the 300 progress samples, entire log, machine and disk
matched. At step 207,360,000,000 the controller reported 51,352,230
bytes read, 199,819,264 written and zero errors. The 8 GiB disk used
3,063 sparse pages. The OSAD SHA-256 was
`69d82b8f33e653fb640662c3bb8e513fc554b796e955322d62e38815d63177b9`.
This verifies writes across a replay of the installer. It does not
establish that the disk is bootable.

Resume that OSFC with the matching OSAD for 10,000,000,000 steps
without input. At step 217,360,000,000 tty1 displayed “Installing the
base system” at 6% and “Validating tzdata”. PIIX reported 92,668,582
bytes read, 231,419,904 written and zero errors. The sparse disk held
3,533 pages. The frame SHA-256 was
`31032917ad10dc8c32f1e8c16fb40ac9ac84a381d8ffb8046b1859f334e2511f`.

After another 50,000,000,000 steps without input, tty1 displayed
“Unpacking the base system...” at 48%. At step 267,360,000,000 PIIX
reported 101,630,630 bytes read, 705,884,160 written and zero errors.
The disk held 7,826 sparse pages. The frame SHA-256 was
`49627e374afe246d54fadc869591f321ea066661cac7db50569724de73d78944`.

Continue 10,000,000,000 more steps with no input, using the saved
machine and disk together. At step 277,360,000,000 tty1 reached 54%
and displayed “Unpacking libpopt0:amd64...”. The disk held 8,156
pages. PIIX reported 101,630,630 bytes read, 783,491,072 written and
zero errors. The PPM SHA-256 was
`f3e11b80e0a9a2ab80a36cd526389e60b8fd2bd8503624300356e2656dbe2d3e`.
All 1,000 progress records at ten-million-step intervals matched the
same portion of an interrupted run from the 48% checkpoint. That run
had no final disk or memory image available for comparison.

After another 10,000,000,000 steps without input, tty1 displayed
“Configuring ifupdown...” at 68%. At step 287,360,000,000 PIIX
reported 101,630,630 bytes read, 860,979,200 written and zero errors.
The disk held 8,676 pages. The PPM SHA-256 was
`a0dd2cd6ad7d8d4af73c579129df3f2db73b8402ad481244c084767bb1b29487`.
Progress records 1,001 through 2,000 of the uninterrupted prefix also
matched across the intermediate save and restore.

At step 297,360,000,000, another 10,000,000,000 steps without input,
the base installer reached 75% and displayed “Installed locales (amd64)”.
PIIX reported 107,119,270 bytes read, 903,036,928 written and zero
errors. The disk held 9,080 pages. The PPM SHA-256 was
`6c8692cf6ab267aa15f17ccd1488aa33c9c1356aaba67861b264593e213aab01`.
The last 888 available progress records matched, covering the entire
2,888-record prefix through step 296,240,000,000.

Another 10,000,000,000 steps without input reached 79% at step
307,360,000,000. The installer displayed “Installing initramfs-tools
(amd64)”. PIIX reported 108,898,982 bytes read, 923,549,696 written
and zero errors. The disk held 9,193 pages. The PPM SHA-256 was
`63a3e46a6c2d649f26ec3a5ce08933420b8cc16ff5af5c3fea90510367ff04c2`.

At step 327,360,000,000, after a further 20,000,000,000 steps
without input, the installer reached 83% and displayed “Unpacking
linux-image-6.12.117+deb13-amd64 (amd64)”. PIIX reported 218,100,390
bytes read, 1,021,104,128 written and zero errors. The disk held
10,074 pages. The PPM SHA-256 was
`0e9666e005b3209ff733f6763d21cb2ea3807e18f656a2d17860949b5936e4c2`.

After another 20,000,000,000 steps without input the indicator
remained at 83% but advanced to “Configuring linux-image-6.12.117+deb13-amd64
(amd64)”. At step 347,360,000,000 PIIX reported 218,100,390 bytes read,
1,113,513,984 written and zero errors. The disk held 10,735 pages.
The PPM SHA-256 was
`a212d403b18d9afc288936dc2880589c15cb5edb6018e3a8e70c5d89b65fcc4f`.

A further 10,000,000,000 steps without input reached step
357,360,000,000. The framebuffer was unchanged. PIIX writes rose to
1,114,939,392 bytes with no errors and the same read and page counts.
All 1,000 progress records at 10,000,000-step intervals matched the
first third of an interrupted 30,000,000,000-step run. The interrupted
run had no final checkpoint to compare.

At step 377,360,000,000, 20,000,000,000 steps later, the same
kernel configuration screen remained visible. PIIX reported
218,100,390 bytes read, 1,150,296,064 written and zero errors.
The disk held 11,130 pages. The remaining 2,000 progress samples
also matched, covering the entire 30,000,000,000-step interval
across the intermediate checkpoint.

Resume without input for 20,000,000,000 more steps. At step
397,360,000,000 the PPM still matched the 83% kernel configuration
screen. PIIX reported 218,743,462 bytes read, 1,208,188,928 written
and zero errors. The disk allocation grew to 11,835 pages. These
additional writes show storage activity while the screen stayed
unchanged. Kernel configuration had yet to finish.

A further 20,000,000,000 steps without input reached step
417,360,000,000. The base-system progress bar advanced to 98%
and displayed “Installing extra packages - retrieving and installing
console-setup...”. PIIX reported 222,065,318 bytes read, 1,281,232,896
written and zero errors. The disk held 12,651 pages. The PPM SHA-256
was `2bec8862c2233fbfc6f59684b7f764f0ae1888ab7ce0a64e37d8fbdf07f5406e`.

Before continuing, the [larger-bank reset runner](roadmap.md#larger-decode-bank-in-the-reset-runner)
from f3f413c with Silicon a78b59b replayed the first 150,000,000
steps from the preceding checkpoint at 397,360,000,000. All 15
progress records matched. It also restored the 98% checkpoint
and produced the frame above. Use this runner below.

### Continue package configuration without a mirror

Restore both machine and drive at every cut. Keep the ISO attached,
use the runner above, and use `--progress=10000000`. Key times are
relative to each restore. The blank blue screen at 427,360,000,000
was transient. Wait for the next prompt before sending input.

| Cumulative steps | Argument | Observed screen |
| ---: | --- | --- |
| 427,360,000,000 | `--save-at=10000000000` | Blue installer background |
| 431,360,000,000 | `--save-at=4000000000` | Configure the package manager, scan extra installation media, No selected |
| 433,860,000,000 | `--save-at=2500000000,0:key:90:0:1,4000000:key:90:0:0` | Debian archive mirror country |
| 434,160,000,000 | `--save-at=300000000,0:key:13:0:1,4000000:key:13:0:0,20000000:key:90:0:1,24000000:key:90:0:0` | Continue without a network mirror, No selected |
| 439,660,000,000 | `--save-at=5500000000,0:key:107:1:1,4000000:key:107:1:0,20000000:key:90:0:1,24000000:key:90:0:0` | Select and install software, 10%, retrieving file 1 of 1 |

The mirror country prompt appeared despite the preseed. Tab and Enter
activated Go Back. The two disk images on either side of that action
were identical. Left and Enter confirmed Yes to a minimal installation
without a mirror. At the last cut PIIX reported 234,436,774 bytes read,
1,320,902,656 written, 12,971 allocated pages and zero errors.
The confirmation and subsequent progress PPMs had SHA-256
`9d3cffd932663e554393bcbd361b72068e9528fb3b1e2926005f887862d2e9f4`
and `89e46baf40145de9dbf34a48f3eb28614f662c55b2d4843d3851d4f611c076e7`.

Continue for 10,000,000,000 steps without input. At step 449,660,000,000
the installer asked about participation in the package usage survey.
Leave No selected. Use `--save-at=4000000000,0:key:90:0:1,4000000:key:90:0:0`.
At step 453,660,000,000 software installation showed 15% and
“Installed tasksel-data (amd64)”. The PPM SHA-256 was
`e436bf60593e19ae7fe64548cf657e81013f4fbeee4f7b22634b26bd07452d06`.
PIIX reported 236,386,758 bytes read, 1,353,113,600 written and
zero errors. The disk held 13,081 pages.

After another 5,000,000,000 steps without input the installer
offered software selection. At 458,660,000,000 the only item was
“standard system utilities”, selected by default. The PPM SHA-256 was
`37908e0e9759ea24640c2b394181320939077a447a79ad1749e5fc13ec94b445`.
PIIX reported 236,480,966 bytes read, 1,356,455,936 written,
13,083 allocated pages and zero errors. An earlier run from the
survey response was interrupted after 311 progress reports. Repeating
from the same saved machine and drive reproduced all 311 lines.

Keep the selection. Tab to Continue and press Enter with
`--save-at=6000000000,0:key:13:0:1,4000000:key:13:0:0,20000000:key:90:0:1,24000000:key:90:0:0`.
At 464,660,000,000 software installation reached 31% while
unpacking python3.13-minimal (amd64). PIIX reported 267,123,238
bytes read, 1,373,442,048 written, 13,152 allocated pages and
zero errors. The PPM SHA-256 was
`a454dcf8d8f75633f55de180875a849b7f3ca0b09eba1c933ff49dce0eff9bbf`.

### Resume unattended package installation

Use [cpu_replay --relay](../tools/cpu-replay/#resume-a-long-unattended-iso-run)
from 504bc91, the same reset runner and ISO, the 31% image as
`current.osfc` and its external primary as `seed.osad`. Run with
`--relay --ram=1024 --save-at=5000000000 479660000000`. To inspect a
completed interval, open the committed image on stdin with
`--ram=1024 --load --frame=1 --map-iso cd.iso`. From the first commit
onward the OSFC includes the primary. Each new process logged the
preceding step and continued with a progress sample 10,000,000 steps
later. All three cuts below reported zero PIIX errors.

| Step | Software installation | PIIX bytes read | PIIX bytes written | PPM SHA-256 |
| ---: | --- | ---: | ---: | --- |
| 469,660,000,000 | 34%, unpacking libpython3.13-stdlib | 267,487,782 | 1,396,224,000 | `591977981bc2522efbdc64123d0b83cc48daf968b63faa885ab6451bd6659dd0` |
| 474,660,000,000 | 43%, unpacking libcbor0.10 | 267,495,974 | 1,452,695,552 | `09b1b7125ff8fd6c08f5e0926f8672e627cf21dc391e8b277b6f1d91dfca465f` |
| 479,660,000,000 | 49%, unpacking python3-debian | 267,500,070 | 1,530,109,952 | `5182f5cc52bd695deeab29b9adb55675fd6b3eb7128ec2b337334ebdb028f5a0` |

Repeat the same command with target `499660000000` from the
previously committed image. No additional input is needed to
advance package installation.

| Step | Software installation | PIIX bytes read | PIIX bytes written | PPM SHA-256 |
| ---: | --- | ---: | ---: | --- |
| 484,660,000,000 | 62%, unpacking publicsuffix | 267,586,086 | 1,595,191,296 | `ca4a6edc6f8b19521a1a089decb3aa5136f55952c5e504bd0dcfe81e1815f729` |
| 489,660,000,000 | 82%, configuring python3.13 | 268,073,510 | 1,612,197,888 | `c42f8c3acc11ea5094fbd84f3a7b6d243863a4ea4cf001be7b0f73df96c44dee` |
| 494,660,000,000 | 85%, configuring ca-certificates | 268,806,694 | 1,624,010,752 | `24fba389f477c556722553c4c540695be6d40674a1341369c4e2d2c6699a6e6c` |
| 499,660,000,000 | 90%, configuring python3-debianbts | 270,387,750 | 1,635,438,592 | `8c3303653446c5d099aa8c2088e63120047d081c310427caa0d42d481b4e1c9f` |

Continue the relay with target `519660000000`. At 504,660,000,000
and 509,660,000,000 the package dialog had cleared to a plain
background. The two frames matched byte for byte (PPM SHA-256
`96697dd7a7b461c3ce1413406cb77e78f7ca202a7b61533d3330a57c558b2b56`).
PIIX counters advanced from 270,514,726 bytes read and 1,643,876,352
written to 275,540,710 read and 1,661,984,768 written without errors.

From the second image, inspect tty4 in a separate run with OsEmu
39d8ccb and Silicon 0e8512b. This sends Alt+F4 only to the replay.

```sh
"$RUN" --ram=1024 --load \
  --frame=120000000,0:key:17:0:1,2000000:key:12:0:1,4000000:key:12:0:0,6000000:key:17:0:0 \
  --map-iso cd.iso <current.osfc >log.ppm || test "$?" = 1
```

The installer log showed the target unpacking `grub-common`.
The PPM SHA-256 was
`f698b0234b710fd642f7cbe4b6164331e2f840c52cd9c55d73fe895a1a6aaf03`.

At 514,660,000,000 the main frame was still identical, with PIIX
at 275,544,806 bytes read, 1,689,608,192 written and zero errors.
Repeat the same tty4 replay. The log showed setup of `grub-common`
and `os-prober`, then `update-initramfs` generating the kernel
image. The replay frame SHA-256 was
`7eef4b1a39ee8bb5b6eb4b3256cc87090496185f35475d184af5a7ac5386d453`.
This does not yet verify installation of the boot sector.

At 519,660,000,000 the relay completed its fourth interval with
the same plain display. PIIX recorded 278,059,750 bytes read,
1,711,198,208 written and zero errors.

Point the relay at the 39d8ccb reset runner with Silicon 0e8512b.
Run `--relay --ram=1024 --save-at=10000000000 539660000000`.
Both intervals committed. From each commit the tty4 inspection
above matched the earlier initramfs frame. The following counters
include the extra 120,000,000 steps on the inspection branch.
Neither inspection reported a PIIX error.

| Committed step | Replay bytes read | Replay bytes written |
| ---: | ---: | ---: |
| 529,660,000,000 | 281,594,598 | 1,761,660,928 |
| 539,660,000,000 | 281,938,662 | 1,775,620,096 |

Repeat with target `559660000000`. From step 549,660,000,000
the separate tty4 replay showed `grub-installer` identifying
the msdos partition label. It logged warnings about removal of
absent GRUB variants. The inspection reached 283,031,462 bytes
read and 1,815,543,808 written without PIIX errors. PPM SHA-256
was `88b1e7e6c4d3886dea3b2f184785181ab3da429e8c7e8a277465d42b77463f61`.

At the end of that run return to inspecting tty1 with `--frame=1`.
Use `--save-at=5000000000 569660000000` for the next two relay
intervals. All three frames below had zero PIIX errors.

| Step | GRUB installer | PIIX bytes read | PIIX bytes written | PPM SHA-256 |
| ---: | --- | ---: | ---: | --- |
| 559,660,000,000 | 16%, looking for other operating systems | 283,082,758 | 1,818,484,736 | `b7e3c43973664fe208cfb4638e463eca1c8472ea45baa70f6a08aa9dc95a6000` |
| 564,660,000,000 | 16%, unpacking grub2-common | 285,832,294 | 1,822,285,824 | `46828e6efcddbe4102a9b616e7f95ba82d5567f2b06e435358f9003ad3c5471e` |
| 569,660,000,000 | Install on primary drive, Yes highlighted | 286,959,846 | 1,840,922,624 | `66a241de1bd238da6f107cc1f4a07c53a56ca2f6b4d078e44aa19fb29ab78538` |

On this disposable disk, send Enter. Inspect with
`--frame=200000000,0:key:90:0:1,4000000:key:90:0:0`. The device
menu highlighted manual entry with `/dev/sda` immediately below.
PPM SHA-256 was
`ee5aa330cdeca9ab2586b5295b71f2d7cb368c1e0e06899ff78112ba4bf0380e`.

Replay from the confirmation prompt and select the guest's
`/dev/sda` by pressing Down and Enter. The initial Enter is part
of this schedule. Keep the new file separate until verified.

```sh
P=3000000000,0:key:90:0:1,4000000:key:90:0:0,200000000:key:114:1:1,204000000:key:114:1:0,224000000:key:90:0:1,228000000:key:90:0:0
"$RUN" --ram=1024 --load --progress=10000000 --save-at="$P" \
  --map-iso cd.iso <current.osfc >grub572.osfc
"$RUN" --ram=1024 --load --frame=1 --map-iso cd.iso \
  <grub572.osfc >grub572.ppm || test "$?" = 1
```

At 572,660,000,000 the installer was at 66% running `update-grub`.
The PPM SHA-256 was
`3aaca74a4b5d2e162d551eabd3e11d17ad73fcc704038b625fce67a35fcd3967`.
PIIX reported 320,641,382 bytes read, 1,871,429,632 written and
zero errors.

Use the verified result as `current.osfc` with the same relay,
5,000,000,000-step intervals and successive targets `582660000000`
and `592660000000`. These are the installer’s finalization steps.
All four inspections had zero PIIX errors. Adding `--sparse=8,4096`
immediately before `--map-iso` at the second cut reported 17,439
allocated pages out of 65,536.

| Step | Finishing the installation | PIIX bytes read | PIIX bytes written | PPM SHA-256 |
| ---: | --- | ---: | ---: | --- |
| 577,660,000,000 | 7%, setting users and passwords | 323,725,670 | 1,879,134,208 | `8650f79bfa917112521505a07eb8750902a192bbaa0cb36852dd09baab8bd1a1` |
| 582,660,000,000 | 25%, retrieving file 2 of 2 | 342,270,598 | 1,893,810,176 | `cc64493e601d56fa9aca6604bfd29b62aefaa76faf2c6b2b5e18bc9b59718f09` |
| 587,660,000,000 | 25%, installed intel-microcode | 345,240,198 | 1,925,357,568 | `479294b71fa8cd34a1dc757b81ceefaf1a4b0d2d0e694fda7e4269910c54dd94` |
| 592,660,000,000 | Same frame | 346,100,358 | 1,949,216,768 | Same |

Return to 10,000,000,000-step intervals with target `612660000000`.
At 602,660,000,000 the main frame was unchanged. The separate
tty4 inspection showed setup of `iucode-tool` and `intel-microcode`
followed by another `update-initramfs` run. Its PPM SHA-256 was
`18160b1f83fdf8fa625e0efc33b7b29ceacd8de36f96a9e7196f02e4c408451d`.
Both inspections recorded 362,025,606 bytes read, 2,027,941,888
written and zero PIIX errors.

At 612,660,000,000 the main frame still matched the 25% image
with 362,091,142 bytes read and 2,043,727,872 written. Use the
same interval with targets `632660000000` then `652660000000`.
At 622,660,000,000 the installer showed 39%, running
`update-initramfs`. All four inspections through 652,660,000,000
produced the same PPM SHA-256
`68f9979cf8cbe0706e6701459bd1f25bfbfb6d213b8ccf7770b26f924d15b401`.
PIIX writes rose from 2,091,302,912 to 2,249,535,488 bytes
without errors during these four intervals.

## Finish installation and export the primary disk

From 652,660,000,000 use one more interval with
`--relay --ram=1024 --save-at=5000000000 657660000000`.
The measured run targeted 662,660,000,000 and stopped the extra
no-input child after the first commit. At 657,660,000,000 the
installer displayed **Installation complete** with **Continue**
selected. PPM SHA-256 was
`98f518de2910f2dbf847c33f0e0712cd55ba1077909afff7f79686e970e09319`.
PIIX reported 363,187,942 bytes read, 2,260,512,768 written and
zero errors.

With OsEmu 39d8ccb and Silicon 0e8512b, send Enter to finish.
Use a new disk path and inspect the exit reason before booting.

```sh
rc=0
"$RUN" --ram=1024 --load --progress=10000000 \
  --frame=12000000000,0:key:90:0:1,4000000:key:90:0:0 \
  --sparse=8,4096 --disk-out=installed.osad --map-iso cd.iso \
  <current.osfc >shutdown.ppm 2>shutdown.log || rc=$?
test "$rc" = 1 && grep -F 'guest requested a machine reset' shutdown.log
```

This run ended on a guest-requested reset after 289 progress
samples. A budget exit also returns 1 and cannot verify this
transition. PIIX reported 363,343,590 bytes read, 2,280,247,296
written and zero errors. The exported 8 GiB disk had 21,015
allocated pages and occupied 1,377,409,536 bytes in OSAD format.
Treat this as a private installation with local account data.

## Cold boot the installed disk

Keep the original OSAD unchanged. Use the same reset and processor
revisions as for export. Omit the optical drive, boot selector and
any previous CPU state. Set `D` to the private directory containing
the disk, the original zero-filled VARS template and the packed
display firmware.

```sh
"$RUN" --ram=1024 --piix-dma --progress=10000000 --save-at=10000000000 \
  --sparse=8,4096 --save-osad="$D/firstboot.osad" \
  "$D/ide-vars.fd" "$D/installed.osad" <"$D/display.rom" \
  >"$D/firstboot.osfc" 2>"$D/firstboot.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/firstboot.osad" \
  <"$D/firstboot.osfc" >"$D/f10.ppm" || test "$?" = 1
```

SeaBIOS transferred control to 0000:7c00. GRUB loaded and Linux
reported `/dev/sda1: clean` with 30,224 of 493,856 files and
235,552 of 1,973,504 blocks. The screen also reported
`mce: Unable to init MCE device (rc: -5)`. The CPU profile has
both MCE and MCA clear in CPUID leaf 1 EDX. The PPM SHA-256 was
`474cb52ac8d0405c75e6697b2e711fa3063ee3b69b782ef61b8e1be7e2cf21af`.
PIIX reported 25,552,896 bytes read, 8,192 written and zero errors.

For an independent check, convert the original export with the
[Omega disk tool](../tools/osad-raw/) and use a QEMU overlay.

```sh
build/osad/osad_raw --to-raw "$D/installed.osad" "$D/installed.raw"
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 -nic none \
  -vga std -serial file:"$D/qd.serial" -display none -boot order=c \
  -bios "$ROM" -drive file="$D/installed.raw",format=raw,if=ide,index=0,snapshot=on \
  -no-reboot -monitor stdio
```

QEMU 10.0.13 TCG reached GRUB and reported the same clean filesystem
counts without the MCE warning. It reached the Debian GNU/Linux 13
tty1 login prompt. Use `screendump` from the monitor to inspect
the console and `quit` to discard writes. This is a compatibility
check. CPU affinity changed during the QEMU run.

Continue the OsEmu boot with no input.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=15000000000 \
  --load-osad="$D/firstboot.osad" --save-osad="$D/boot25.osad" \
  <"$D/firstboot.osfc" >"$D/boot25.osfc" 2>"$D/boot25.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/boot25.osad" \
  <"$D/boot25.osfc" >"$D/f25.ppm" || test "$?" = 1
```

At 25,000,000,000 steps OsEmu also showed the Debian GNU/Linux
13 tty1 login prompt. PIIX recorded 50,408,448 bytes read,
19,574,784 written and zero errors. The two 1280 × 800 images
differed only in the 8 × 2 cursor rectangle at (112, 62).
All 16 pixels there differed.

| Login frame | PPM SHA-256 |
| --- | --- |
| OsEmu | `a133ce40106d30b793c6219cb0680faafd1c81339c4b21250850e5cde24deb5a` |
| QEMU | `085b0840f9493748df954e14830c0a792ed4b40638acf9dab8b82fbeb7a507b0` |

### Sign in and write a marker

Use the disposable guest account created during setup. Keep the
compact schedules private. They encode every character, including
credentials. The key planner takes the step limit, key gap, text,
optional `--delay=N`, then `--enter --compact`. The schedules
below are relative to their input images. Join multiple plans by
keeping only the first step limit and appending each remaining
comma-separated event list in order.

From `boot25`, send the account name with a gap of 1,000,000 steps.
An inspection with `--frame` at 150,000,000 was too early for the
password prompt. At 225,000,000 the prompt was ready. At 250,000,000
without further input, login had already timed out after 60 guest
seconds. Idle time can advance faster than the instruction count.

Repeat from `boot25` using the same name schedule followed by the
disposable password at 225,000,000 with gap 50,000. Use
`--save-at` with a total limit of 1,500,000,000 and save the new
machine and disk as `login`. At 26,500,000,000 the guest displayed
its Linux banner and a shell prompt. Continue from this pair using
the following command as input to the same planner, gap 400,000,
no delay and 900,000,000 steps. Save the new pair as `marked`.

```sh
echo uid=$(id -u);uname -r;findmnt -no SOURCE /;echo persisted73192 >osemu-proof;sync;cat osemu-proof
```

At 27,400,000,000 steps the console reported UID 1000,
`6.12.117+deb13-amd64`, `/dev/sda1` and `persisted73192`.
PIIX recorded 60,804,096 bytes read, 24,760,320 written and
zero errors. Always use a fresh guest home for this marker.

### Shut down from the installed system

On a separate branch, `systemctl poweroff` failed with a missing
`pkttyagent` and access denied. That run stopped on its step limit.
Discard its disk. From `marked`, send `sudo systemctl poweroff`
with gap 400,000 and Return. At 450,000,000 the sudo password
prompt was visible. Repeat from `marked`, adding the same private
password plan at 450,000,000 with gap 50,000 and Return. Use a
combined limit of 9,000,000,000 steps. With the result in `P`, run

```sh
"$RUN" --ram=1024 --load --progress=10000000 --frame="$P" \
  --load-osad="$D/marked.osad" --disk-out="$D/powered.osad" \
  <"$D/marked.osfc" >"$D/powered.ppm" 2>"$D/powered.log"
```

Require status zero and `ACPI power off`. This run logged 149
progress samples and stopped at retired count `0x69afe139d`.
The exported disk held 21,090 pages. PIIX recorded 69,307,392
bytes read, 28,426,240 written and zero errors.

### Read the marker after a cold boot

Start a new machine with the disk exported at ACPI shutdown.
Supply neither the installer nor a machine checkpoint.

```sh
"$RUN" --ram=1024 --piix-dma --progress=10000000 --save-at=25000000000 \
  --sparse=8,4096 --save-osad="$D/reboot.osad" \
  "$D/ide-vars.fd" "$D/powered.osad" <"$D/display.rom" \
  >"$D/reboot.osfc" 2>"$D/reboot.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/reboot.osad" \
  <"$D/reboot.osfc" >"$D/rebootFrame.ppm" || test "$?" = 1
cmp "$D/f25.ppm" "$D/rebootFrame.ppm"
```

Both tty1 frames matched byte for byte. PIIX reported 54,414,336
bytes read, 17,240,064 written and zero errors on the new boot.
The password prompt was again ready 225,000,000 steps after
starting the username schedule.

Repeat both private login schedules from `reboot` with a combined
limit of 2,200,000,000. Append the following third plan at
1,500,000,000 with gap 400,000 and Return. Keep the joined plan in
`P`. The command supplies no marker value.

```sh
cat osemu-proof;findmnt -no SOURCE /;id -u
```

```sh
"$RUN" --ram=1024 --load --progress=10000000 --frame="$P" \
  --load-osad="$D/reboot.osad" <"$D/reboot.osfc" \
  >"$D/verified.ppm" 2>"$D/verified.log" || test "$?" = 1
grep 'budget exhausted' "$D/verified.log"
```

The guest printed `persisted73192`, `/dev/sda1` and `1000` on
successive lines and returned to the shell. PIIX reported
63,331,328 bytes read, 19,451,904 written and zero errors.
This verifies persistence across an orderly shutdown on one
offline installation. Crash recovery remains untested.

## Two processors and isolated VirtIO networking

Use the same installed Debian 13 disk as the first cold boot. Retain
the original OSAD. Run OsEmu 39d8ccb with Silicon 83b18ca, release
Omega 67a11e155d7. Enable two processors and the local Ethernet
responder. No ISO, external network or previous checkpoint is needed.

```sh
umask 077
"$RUN" --ram=1024 --piix-dma --net --smp=2 --progress=10000000 \
  --save-at=30000000000 --sparse=8,4096 --save-osad="$D/dual30.osad" \
  "$D/ide-vars.fd" "$D/installed.osad" <"$D/display.rom" \
  >"$D/dual30.osfc" 2>"$D/dual30.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/dual30.osad" \
  <"$D/dual30.osfc" >"$D/dual30.ppm" || test "$?" = 1
```

The second CPU accounted for 8,372,982,537 steps. The console
matched the earlier single-CPU tty1 PPM hash. PIIX transferred
50,437,120 bytes in and 10,784,768 out without errors.

Repeat the [private login schedule](#sign-in-and-write-a-marker)
from `dual30` with the same relative times and a 2,100,000,000-step
limit. Save the resulting machine and disk as `dualLogin`.
Use `--load --frame="$P"` on this pair with the same RAM setting
and a separate private output for each experiment. A frame run
returns status 1 at budget exhaustion. The following command at
step zero with gap 400,000, Return and a 700,000,000-step limit
reported 2, 0-1, enp0s4 DOWN, UID 1000 and /dev/sda1.

```sh
nproc;cat /sys/devices/system/cpu/online;ip -br link;id -u;findmnt -no SOURCE /
```

From `dualLogin` again, send `sudo ip link set enp0s4 up` with the
same gap and Return. Verify the password prompt separately before
including the private password plan at 450,000,000, gap 50,000.
At 1,500,000,000 send the following line, gap 400,000 and Return.
Use 2,900,000,000 total steps. The link came up with the expected
address and both IPv4 replies arrived.

```sh
sudo ip addr add 192.0.2.2/24 dev enp0s4;ip -br addr;ping -c 2 192.0.2.1
```

Repeat from the same pair, changing the limit to 3,800,000,000
and replacing only the last command line with this one.

```sh
sudo ip addr add 192.0.2.2/24 dev enp0s4;sudo ping -q -c 512 -i 0.002 -s 1472 192.0.2.1 & sudo ping -6 -q -c 512 -i 0.002 -s 1452 fe80::1%enp0s4;wait;ip -s link show enp0s4
```

Both streams returned 512 out of 512 at MTU 1500. Linux reported
1,026 RX and 1,034 TX packets with no errors or drops. OsEmu
counted 1,035 TX, 1,026 RX and zero missed. The transmit counts
differ by one between the guest sample and the end of the run.
PIIX reported 55,131,136 bytes read, 15,273,984 written and no
errors. These pings exercise the local responder only.

Run the final schedule a second time with the identical `dualLogin`
machine and disk. Both the full progress log and PPM matched byte
for byte. PPM SHA-256 was
`8fdcb53da766c0764bcc9565aea5365fd4fb937c92929005a78253843d97ab86`.
