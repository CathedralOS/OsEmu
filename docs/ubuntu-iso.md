# Ubuntu Server 24.04.4 amd64 from optical media

The reference [Ubuntu release](https://releases.ubuntu.com/24.04/)
is `ubuntu-24.04.4-live-server-amd64.iso`, 3,405,469,696 bytes.
Its SHA-256 is
`e907d92eeec9df64163a7e454cbc8d7755e8ddc7ed42f99dbc80c40f1a138433`.
The runners keep a private copy of the whole disc in host RAM.
Reads use at most 8 MiB per transfer and check for EOF at the recorded
size. Keep the source unchanged while it loads.

## Cold boot into the initramfs

Use the [firmware pair and GRUB tool](reset-frame.md) with the following
three lines in `serial.cfg`, including a final LF. The tool changes the
GRUB configuration on a separate copy. Keep the original ISO for the
live root test.

```text
linux /casper/vmlinuz console=ttyS0 nokaslr noapic nosmp rdinit=/bin/sh ---
initrd /casper/initrd
boot
```

```
build/grub/grub_config ubuntu-24.04.4-live-server-amd64.iso < serial.cfg > serial.iso
build/reset/osemu_reset --ram=4096 \
  '--shell=b=/bin/busybox; $b uname -mr; $b mkdir -p /proc /sys /dev /cdrom; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b cat /proc/partitions; $b mount -t iso9660 -o ro /dev/sr0 /cdrom && $b cat /cdrom/.disk/info; echo DISC-$((6*7))' \
  --cdrom serial.iso "$VARS" < "$CODE"
```

The copy hashed to
`38acde341ee502a4e26fd4c43a7c05ec691404922c88c1c1c1e05f0412231bff`.
OVMF started the secondary master. The EFI stub loaded the initrd and
Linux reported `6.8.0-100-generic x86_64` and 3,325,654 KiB on `sr0`.
The mounted disc identified itself as Ubuntu Server 24.04.4 LTS
Noble Numbat, release amd64 (20260210). The shell printed `DISC-42`
and returned to the prompt. This uses the initramfs as root.

## Cold boot into the live root

For the full Casper handoff, put these lines in `casper.cfg`, ending
with LF. This selects the GA kernel and asks the live root to run a
shell as PID 1. OVMF reads the disc, GRUB loads the kernel, and the
initramfs mounts the installer filesystem before handing off.

```text
linux /casper/vmlinuz console=ttyS0 nokaslr noapic nosmp boot=casper ro init=/bin/sh
initrd /casper/initrd
boot
```

```
build/grub/grub_config ubuntu-24.04.4-live-server-amd64.iso < casper.cfg > casper.iso
build/reset/osemu_reset --ram=4096 --steps=100000000000 \
  '--shell=uname -r; readlink /proc/1/exe; grep " / " /proc/mounts; cat /etc/lsb-release; cat /cdrom/.disk/info; echo LIVE-$((7*6))' \
  --cdrom casper.iso "$VARS" < "$CODE" > build/casper.serial 2> build/casper.log
```

The private copy hashed to
`5e5d30d3b320a0c5ce87394a5a10507bbd20e207ab805d5a566aef63a1c445e4`.
On a cold boot from reset with a fresh OVMF store, Linux reported
`6.8.0-100-generic`, `/usr/bin/dash` as PID 1 and a writable root
overlay backed by four SquashFS layers. The top layer was
`ubuntu-server-minimal.ubuntu-server.installer.generic.squashfs`.
The guest read the Noble release from both the live root and the
disc, printed `LIVE-42` and returned to the prompt. Status was 0.
This ran for 31 minutes on a shared Apple silicon host. The clock
and the kernel-specific top layer differ from the direct HWE run.
Neither shell test starts the installer UI.

## Boot the live system through systemd

Use this `system.cfg` with a final LF to keep the normal init process,
enable the APIC and select the serial installer console.

```text
linux /casper/vmlinuz console=ttyS0,115200n8 nokaslr nosmp boot=casper ro ---
initrd /casper/initrd
boot
```

The private ISO copy had SHA-256
`97486dedfeba28417dc826074ac127abd636696ee7b9c05a767e382f1f29ea6c`.
The guest uses a SATA CD, a blank 64 GiB SATA disk, 4 GiB of RAM and a
single baseline x86-64 CPU. Start with fresh firmware variables.

```
build/grub/grub_config ubuntu-24.04.4-live-server-amd64.iso < system.cfg > system.iso
build/reset/osemu_reset --ram=4096 --ahci-cd --tsc-per-pit=1024 \
  --steps=200000000000 '--save-dialog=Login Prompts.' --sparse=64,1024 \
  --cdrom system.iso "$VARS" < "$CODE" > build/getty.osfc 2> build/getty.log
build/reset/osemu_reset --ram=4096 --load --steps=40000000000 --save-stop \
  --cdrom system.iso < build/getty.osfc > build/tty.osfc 2> build/tty.log
```

On macOS arm64, OVMF and GRUB loaded Linux 6.8.0-100-generic.
Casper started systemd 255.4-1ubuntu8.12 as PID 1. The first run
started `serial-getty@ttyS0.service` and reached `getty.target` at
step 76,762,721,555. The resume printed
`Ubuntu 24.04.4 LTS ubuntu-server ttyS0` and finished its full step
budget at 115,967,728,624 retired instructions. The SATA disk and
optical command error counts were both zero.

### Enter Subiquity over COM1

Starting with the saved serial console, wait for the installer to finish
drawing its rich mode prompt. The final cursor escape sequence makes a
useful stop even though the menu itself contains padding and color codes.
These commands use shell ANSI-C quoting. Check both pipeline exit codes
and keep the checkpoint private.

```
build/reset/osemu_reset --ram=4096 --load --steps=100000000000 \
  $'--save-dialog=\x1b[22;29H\x1b[?25h' --cdrom system.iso \
  < build/tty.osfc 2> build/chooser.log | gzip -1 > build/chooser.osfc.gz
gzip -dc build/chooser.osfc.gz | build/reset/osemu_reset --ram=4096 --load \
  --steps=3000000000 $'--send=\n\x1b[10;19H\x1b[?25h' --cdrom system.iso \
  > build/language.serial 2> build/language.log
omega build --build-dir build/terminal tools/terminal/build.omg
build/terminal/terminal_grid < build/language.serial > build/language.grid
build/terminal/terminal_grid --ppm < build/language.serial > build/language.ppm
```

After `waiting for cloud-init` the rich mode prompt appeared at
step 185,195,075,839. The empty first line of `--send` presses Enter
on the restored prompt. Subiquity displayed the multilingual welcome
page with English selected. Both the 80 × 24 text grid and 960 × 480
render matched the [ARM64 installer](../firmware/arm64/) and its
ARM64 QEMU reference byte for byte using the same Omega terminal.
The language PPM had SHA-256
`0bb100966f963f9b718cdab2255f27d3b64ac4f6f5addce72298c9a470eff5af`.
This comparison covers the installer screen across architectures.
The x86 run used the edited GRUB configuration above.

### Reach the guided storage page

From the rich mode checkpoint, use Subiquity's cursor sequences to
pace the answers. Each empty send line presses Enter. The choices were
rich mode, English, English (US) keyboard, Ubuntu Server, continue
without network, blank proxy and the default archive mirror. The
installer reported that it could not check the mirror offline.

Use the [expanded sparse budget](../devices/ata_stream/#increase-the-write-budget-of-a-saved-disk)
for the blank SATA disk. The host needs room for two large compressed
states, guest memory, the ISO and disk pages. Reserve each output name
for one invocation and check pipeline status before reusing its result.

```
gzip -dc build/chooser.osfc.gz | build/reset/osemu_reset --ram=4096 --load \
  --steps=14000000000 \
  $'--save-send=\n\x1b[10;19H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[22;29H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[?25h' \
  --sparse=64,16384 --cdrom system.iso 2>build/update.log | gzip -1 >build/update.osfc.gz
gzip -dc build/update.osfc.gz | build/reset/osemu_reset --ram=4096 --load \
  --steps=10000000000 $'--save-send=\n\x1b[6;4H\x1b[?25h' \
  --cdrom system.iso 2>build/guided.log | gzip -1 >build/guided.osfc.gz
```

The first command stopped on **Continue without updating** at step
189,062,145,628. The second selected it and reached **Guided storage
configuration** at step 190,734,519,925. Subiquity offered
`OsEmu_SATA_Disk_CATHEDRAL-LAB-DATA` as a 64.000G local disk with
LVM selected. The AHCI counters showed zero disk writes through this
point. The checkpoint precedes partitioning. From here five Tabs
focus **Done**. Both the page text and cursor coordinates depend on
the specific installer version and terminal size.

### Review storage and start the offline install

Use the blank emulated disk from the preceding commands. Check the
proposed layout before confirming. The following first run selected
**Done** twice and stopped at **Confirm destructive action** with
**No** selected at step 0x2ce5ea5ec8.

```
gzip -dc build/guided.osfc.gz | build/reset/osemu_reset --ram=4096 --load \
  --steps=10000000000 $'--save-send=\t\t\t\t\t\n\x1b[21;36H\x1b[?25h\n\n\x1b[?25h' \
  --cdrom system.iso 2>build/confirm.log | gzip -1 >build/confirm.osfc.gz
build/terminal/terminal_grid $'--until=\x1b[21;36H\x1b[?25h' <build/confirm.log
```

The proposed EFI partition was 1.049G FAT32. The installer assigned
2.000G ext4 to `/boot` and 30.472G ext4 to `/` in `ubuntu-vg`.
The next command selects **Continue** and authorizes the installer to
partition the guest disk. The named ISO stays read-only.

```
gzip -dc build/confirm.osfc.gz | build/reset/osemu_reset --ram=4096 --load \
  --steps=10000000000 $'--save-send=\t\n\x1b[8;27H\x1b[?25h' \
  --map-iso system.iso 2>build/profile.log | gzip -1 >build/profile.osfc.gz
```

The profile form opened at step 0x2d410ea452. To fill it privately,
open the decompressed checkpoint in the [serial desktop](../apps/desktop/#use-a-serial-console)
with its matching transcript and ISO. Use disposable guest credentials.
Typed secrets can remain in checkpoints, recorded inputs and process
arguments. Keep those files private.

To test field navigation without submitting the form, use a separate
restore and [literal COM1 input](reset-frame.md#type-without-pressing-enter).
The following sent a name, one Tab and a hostname. Subiquity repainted
the name as `Test Lab` and showed `omegavm` in the focused server name
field. This run stops at the echoed hostname and discards its changes.

```
gzip -dc build/profile.osfc.gz | build/reset/osemu_reset --ram=4096 --load \
  --steps=4000000000 $'--send-raw=Test Lab\tomegavm\nomegavm' \
  --sparse=64,16384 --map-iso system.iso >build/fields.serial 2>build/fields.log
```

The tested choices were **Skip Ubuntu Pro setup for now**, then Tab
and Enter from the unchecked **Install OpenSSH server** box. The
installer advanced directly to **Installing system** and began
configuring APT. These steps use a PC without a network adapter.

## Direct Linux with the unmodified disc

Use the matching netboot `amd64/linux` and `amd64/initrd`. Both files
matched the disc's `casper/hwe-vmlinuz` and `casper/hwe-initrd` byte for
byte by SHA-256. This path starts the kernel directly with 1 GiB of RAM.
Casper runs as part of the original initramfs. The requested final init
is a shell so the test can inspect the installed layers.

```
omega build --build-dir build/linux-app apps/linux/build.omg
build/linux-app/osemu_linux \
  '--casper-shell=uname -r; readlink /proc/1/exe; grep " / " /proc/mounts; cat /etc/lsb-release; cat /cdrom/.disk/info; echo LIVE-$((7*6))' \
  amd64/initrd ubuntu-24.04.4-live-server-amd64.iso < amd64/linux
```

The QEMU comparison uses `-machine pc -cpu Haswell -m 1024M -smp 1`,
the same kernel and initrd, a read-only IDE CD at index 2 and
`console=ttyS0 nokaslr noapic nosmp boot=casper ro init=/bin/sh`.
Check for an overlay mounted on `/`, Ubuntu's release label and the
calculated marker. An initramfs fallback prompt alone is insufficient.

With kernel `6.17.0-14-generic`, OsEmu completed Casper's live user
setup, imported the disc's package lists and started `/usr/bin/dash`
as PID 1. The guest reported a writable root overlay at `/`, four
SquashFS lower layers, `/cow/upper`, Ubuntu 24.04.4 LTS and `LIVE-42`.
The 654 bytes from the first prompt through the next prompt matched
QEMU 11.0.2 exactly, including the command echo. The boot logs and
guest clock values differed. This exercises the live root without
launching systemd as PID 1 or running Subiquity.

## Resume a live boot

The [OSCD record](../machines/checkpoint/README.md#optical-checkpoints)
holds the direct Linux machine and PIIX CD state. Give it the **same**
ISO on every restore. A GRUB edit changes the fingerprint even when the
image size stays the same. No kernel or initrd is needed after capture.
Use separate paths for input and output. Check for status 0 before
using a saved file.

```
build/linux-app/osemu_linux --save-casper-at=7100000000 amd64/initrd ubuntu-24.04.4-live-server-amd64.iso < amd64/linux > stage.oscd
build/linux-app/osemu_linux --resave-casper ubuntu-24.04.4-live-server-amd64.iso < stage.oscd > prompt.oscd
build/linux-app/osemu_linux '--load-casper-shell=uname -r; grep " / " /proc/mounts; echo LIVE-$((7*6))' ubuntu-24.04.4-live-server-amd64.iso < prompt.oscd
```

Use `--save-casper` to go straight from the kernel to the first prompt.
`--resave-casper-at=N` advances a snapshot to a later absolute attempt
number. The entire boot has a 100 billion attempt limit across restores.
`--load-casper-shell=COMMAND` also accepts intermediate snapshots, waits
for the prompt when necessary and sends the command through COM1.
When saving, serial and diagnostics go to stderr and stdout carries
only the binary checkpoint. On a command run stdout carries serial data.

For reproducible replay, use the same executable for capture, resume
and the uninterrupted control. Compare the full checkpoint with `cmp`.

```
build/linux-app/osemu_linux --save-casper amd64/initrd ubuntu-24.04.4-live-server-amd64.iso < amd64/linux > control.oscd
cmp control.oscd prompt.oscd
```

Two tested builds each reproduced the uninterrupted control exactly.
The first resumed at 7,100,000,000 attempts and produced a 301,080,688-byte
prompt checkpoint. The second resumed at 7,100,100,000 and produced
301,876,864 bytes. Each restored prompt returned the same 652 bytes as
the live root test above, excluding the prompt already printed. A
same-size disc with a GRUB edit was rejected with status 2 and no stdout.

The builds differed in optical command handling. Restoring the first
build's intermediate image on the second build still reached the shell,
but took 40,320 additional attempts. These sizes and counts describe
the tested revisions. Device changes can affect later builds.

## Stock BIOS boot with a NoCloud disk

This run keeps the ISO and GRUB configuration unchanged. Use the
[Debian firmware preparation](debian.md#inputs) to set `ROM`, pack
`display.rom` and build `RUN`. Set `DISPLAY_ROM` to the packed file.
Use a **new disposable directory**. The installer is configured to
repartition its only disk, including the seed partition. Keep the
password, disk images and checkpoints private.

```sh
set -e
umask 077
D=$(mktemp -d build/ubuntu.XXXXXX)
ISO=build/ubuntu/ubuntu-24.04.4-live-server-amd64.iso
omega build --compare-tests --build-dir build/seed tools/seed-disk/build.omg
omega build --build-dir build/osad tools/osad-raw/build.omg
printf 'instance-id: iid-osemu-disposable\n' >"$D/meta-data"
openssl rand -hex 10 >"$D/lab-password"
HASH=$(openssl passwd -6 -stdin <"$D/lab-password")
cat >"$D/user-data" <<EOF
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  refresh-installer:
    update: false
  source:
    id: ubuntu-server-minimal
    search_drivers: false
  identity:
    hostname: orbit
    username: test
    password: "$HASH"
  network:
    version: 2
    ethernets: {}
  apt:
    geoip: false
    fallback: offline-install
  storage:
    layout:
      name: direct
      match:
        path: /dev/sda
  ssh:
    install-server: false
  shutdown: poweroff
EOF
unset HASH
build/seed/seed_disk "$D/meta-data" <"$D/user-data" >"$D/seed.raw"
test "$(stat -c%s "$D/seed.raw")" = 9437184
truncate -s 16G "$D/seed.raw"
build/osad/osad_raw --from-raw=6144 "$D/seed.raw" "$D/seed.osad"
dd if=/dev/zero of="$D/vars.fd" bs=65536 count=1 conv=excl
"$RUN" --ram=3072 --piix-dma --boot=cd --progress=10000000 \
  --save-at=120000000 --sparse=16,6144 --save-osad="$D/menu.osad" \
  --map-iso "$ISO" "$D/vars.fd" "$D/seed.osad" <"$DISPLAY_ROM" >"$D/menu.osfc"
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/menu.osad" \
  --map-iso "$ISO" <"$D/menu.osfc" >"$D/menu.ppm" || test "$?" = 1
```

Use a separate copy for QEMU. Capture the menu with
`screendump build/ubuntu/uq4.ppm` in the monitor and send `sendkey ret`.
With the stock command line, expect a confirmation before installation.

```sh
cp --sparse=always "$D/seed.raw" "$D/qtest.raw"
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -cpu Haswell -m 3072 \
  -nic none -vga std -serial file:"$D/qtest.serial" -display none \
  -boot order=d -bios "$ROM" -cdrom "$ISO" \
  -drive file="$D/qtest.raw",format=raw,if=ide,index=0 -no-reboot -monitor stdio
```

On Linux x86-64, Omega `67a11e155d7`, Silicon `80d23c5` and OsEmu
`2ba18ba` with the longer register grants reached **Try or Install
Ubuntu Server**. The 720 × 400 PPM had SHA-256
`e364d271d612b7fb1dca092717f6e0f1098504edd6d50a1383345bc5f059c8c0`.
QEMU TCG 10.0.13 showed the same menu. All 59 differing pixels fell
within the countdown digits at (531,354), 17 × 10 pixels. OsEmu showed
30 seconds and QEMU showed 27. This comparison covers firmware and
GRUB. It does not establish installer or cloud-init success.

Resume the OsEmu checkpoint and press Enter with PS/2 scancode 90.

```sh
"$RUN" --ram=3072 --load --progress=10000000 \
  '--save-at=4500000000,0:key:90:0:1,4000000:key:90:0:0' \
  --load-osad="$D/menu.osad" --save-osad="$D/linux.osad" \
  --map-iso "$ISO" <"$D/menu.osfc" >"$D/linux.osfc"
```

On this schedule the last 32-bit progress sample was at cumulative
step 1,210,000,000. Linux entered long mode at RIP `0x1000200` before
the next sample at 1,220,000,000. At 4,620,000,000 steps the controller
reported 4,158 DMA bytes read, no writes and no errors. Restore the
checkpoint to inspect the Linux console.

```sh
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/linux.osad" \
  --map-iso "$ISO" <"$D/linux.osfc" >"$D/linux.ppm" || test "$?" = 1
```

The guest reported loading its X.509 certificates, initializing RAS
and freeing the unused kernel image at guest time 25.633801. The
frame SHA-256 was
`a563ce7510978f0c56527b1a4e98c64b002d64ef525f10e1e306b2aaaed6b999`.
The original disk still contained only its three populated seed pages.

### Casper and seed discovery

Continue from the Linux checkpoint with OsEmu `c9e53ab` and Silicon
`80d23c5` on the same host.

```sh
"$RUN" --ram=3072 --load --progress=10000000 --save-at=6500000000 \
  --load-osad="$D/linux.osad" --save-osad="$D/casper.osad" \
  --map-iso "$ISO" <"$D/linux.osfc" >"$D/casper.osfc"
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/casper.osad" \
  --map-iso "$ISO" <"$D/casper.osfc" >"$D/casper.ppm" || test "$?" = 1
```

At 11,120,000,000 cumulative steps the console showed four loop
devices, an overlay mount, completion of the SSL certificate and
preseed steps and `Begin: Adding live session user...`. The frame
SHA-256 was `56add54df50d031316a6d9a853962cf53545f4e234a3ef31f03e08b65e58f798`.
PIIX DMA reported 20,208,446 bytes read, zero written and zero errors.

Continue through the transition from Casper to the live system with
the same executable. Use the checkpoint from the 6.5 billion step run.

```sh
"$RUN" --ram=3072 --load --progress=10000000 --save-at=15000000000 \
  --load-osad="$D/casper.osad" --save-osad="$D/rootfs.osad" \
  --map-iso "$ISO" <"$D/casper.osfc" >"$D/rootfs.osfc"
cmp "$D/casper.osad" "$D/rootfs.osad"
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/rootfs.osad" \
  --map-iso "$ISO" <"$D/rootfs.osfc" >"$D/rootfs.ppm" || test "$?" = 1
```

At 26,120,000,000 cumulative steps the restored display showed
systemd-journald running, udev coldplug starting and successful
module loads for DRM, EFI pstore, FUSE and loop. The raw PPM SHA-256
was `bb68349c162cc6f9b115ae1bd8022bc536863ce56d783b3d481660c2c59b9d33`.
PIIX DMA reported 44,919,710 bytes read, no writes and no errors.
The OSAD disk matched the Casper checkpoint byte for byte.

Continue another 20 billion steps with the same runner.

```sh
"$RUN" --ram=3072 --load --progress=10000000 --save-at=20000000000 \
  --load-osad="$D/rootfs.osad" --save-osad="$D/udev.osad" \
  --map-iso "$ISO" <"$D/rootfs.osfc" >"$D/udev.osfc"
cmp "$D/rootfs.osad" "$D/udev.osad"
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/udev.osad" \
  --map-iso "$ISO" <"$D/udev.osfc" >"$D/udev.ppm" || test "$?" = 1
```

At 46,120,000,000 steps, the live system had mounted the Subiquity
snap, started udev and begun the cloud-init local stage. The console
reported a failed systemd-resolved start followed by a successful retry.
The raw PPM SHA-256 was
`15e88cf98fc9a9406a14fc31d022d757df358498b32194b11e419f8e82089fab`.
PIIX DMA reported 65,420,190 bytes read, no writes and no errors.
The seed disk was unchanged. Installation remains unverified.

Continue the same runner for another 20,000,000,000 steps, using
`udev` as input and `services` as output. Render with OsEmu 8502efd
and Silicon e2f8f8f. At 66,120,000,000 steps the console showed
snapd's AppArmor profiles loaded, a successful resolved retry
and systemd-update-done starting. The PPM SHA-256 was
`dc4b8de83a24cff8ace33ef1750d394fc19cde093ce1dfab3ff8918c300c0325`.
PIIX DMA reported 85,515,166 bytes read, zero writes and zero
errors. The three allocated pages still matched the seed.

Resume `services` for another 20,000,000,000 steps as `next`.
At 86,120,000,000 steps cloud-init had finished its local stage,
systemd-networkd was running and cloud-init had started its network
stage. Rendering with OsEmu d4662b5 and Silicon 24deb1d gave PPM SHA-256
`4902cedf1f82de46d272a1f9034d98aecc3cbcf4fda92f3a329ee324bd214d2c`.
PIIX DMA reported 100,123,646 bytes read, zero writes and zero
errors. The disk still matched `services` byte for byte.

Resume `next` with the same runner for 20,000,000,000 steps as
`network`. At 106,120,000,000 steps cloud-init had completed the
network stage and the console reported the start of the config
stage. PIIX DMA counted 100,762,622 bytes read, zero writes and
zero errors. The disk matched `next` byte for byte. Render one step
from `network` with Silicon 4dfced1 and the e29ec60 PC. The PPM
SHA-256 was
`b00d816eefe3d24ca46d6586d006b94eab42f6a300d760a4a34553c0a34c5793`.
The systemd network target alone does not establish connectivity.

With the same CPU and PC, continue for 25,000,000,000 steps. At
131,120,000,000 steps tty1 reported completion of cloud-config.service
and was waiting for snapd. The disk matched `network` byte for byte.
PIIX DMA read 123,409,406 bytes with no writes or errors. The PPM
SHA-256 was
`8aaf3045bc1f9262053615b261f039a61111c60342fc420913ac0bf784d18688`.
Switch to Silicon 7e12dc4 and send Alt+F2 with
`--save-at=350000000,0:key:17:0:1,2000000:key:6:0:1,4000000:key:6:0:0`.
The second console reported that getty had started.

Continue for 5,000,000,000 steps. The live console displayed Ubuntu
24.04.4 LTS on tty2 and kernel 6.8.0-100-generic. For the next window
use the [key plan](../tools/key-plan/) tool to enter a command as the
ordinary live user. This reads only the instance ID and checks file
existence without printing the autoinstall configuration.

```sh
PLAN=$(build/compact/key_plan 3000000000 400000 \
  'cat /var/lib/cloud/data/instance-id;ls /autoinstall.yaml;id' \
  --delay=1000000000 --enter --compact)
"$RUN" --ram=3072 --load --progress=10000000 --save-at="$PLAN" \
  --load-osad="$D/getty.osad" --save-osad="$D/liveid.osad" --map-iso "$ISO" \
  <"$D/getty.osfc" >"$D/liveid.osfc" 2>"$D/liveid.log"
cmp "$D/seed.osad" "$D/liveid.osad"
```

At step 139,470,000,000 the shell returned `iid-osemu-disposable`
and UID 1000 as `ubuntu-server`. The instance ID matched the QEMU
control. The disk matched the original seed and `/autoinstall.yaml`
was absent. Seed discovery succeeded. Installer acceptance is still
unverified at this point. The PPM SHA-256 was
`89a8d4abbd2f8a2f87e4c01e135ab849634c46323c2893d2b369d3912c67d50c`.

Continue from `liveid` for 4,500,000,000 steps using the same command
pattern with this plan. Restrict the output to the hostname because
the configuration also contains the account's password hash.

```sh
PLAN=$(build/compact/key_plan 4500000000 400000 \
  'sudo grep hostname /var/lib/cloud/instance/user-data.txt;cloud-init status;systemctl --failed --no-pager' \
  --delay=5000000 --enter --compact)
```

At step 143,970,000,000 tty2 showed `hostname: orbit` and cloud-init
reported `running`. The two failed units were polkit and udisks2.
The disk still matched the original seed. The PPM SHA-256 was
`a606bd4a2240906f840b38f5374be1ad30d704cdf435c684f496f70b2e25c4bf`.

At 147,470,000,000 steps, `systemctl list-jobs --no-pager` listed
10 jobs. Both snapd.service and snapd.seeded.service were running.
cloud-final.service and cloud-init.target were waiting. The end of
`/var/log/cloud-init.log` recorded a successful modules-config stage.
The disk still matched the seed. The PPM SHA-256 was
`1732d5e6705949b12e5c1dd0f6704caa734d3c8daf06850528a3c64335783bda`.

### Watch cloud-init finish

After the 147,470,000,000-step checkpoint, return to tty1 with Alt+F1
and advance 35 billion steps. The console still showed the server
banner. Switch back to tty2 and inspect services without printing
the contents of any installation or credential file.

```sh
P=$(build/compact/key_plan 3500000000 400000 \
  'cloud-init status;systemctl list-jobs --no-pager;systemctl is-active snapd snapd.seeded subiquity;ls /var/log/installer' \
  --delay=450000000 --enter --compact)
"$RUN" --ram=3072 --load --progress=10000000 \
  --save-at="3500000000,0:key:17:0:1,2000000:key:6:0:1,4000000:key:6:0:0,6000000:key:17:0:0,${P#*,}" \
  --load-osad="$D/snapwait.osad" --save-osad="$D/postseed.osad" --map-iso "$ISO" \
  <"$D/snapwait.osfc" >"$D/postseed.osfc" 2>"$D/postseed.log"
```

At step 185,970,000,000 the first command reported `status: done`.
Restore for another 4,500,000,000 steps without new input. At step
190,470,000,000 only systemd-timedated and casper-md5check had jobs
listed. Both snapd and snapd.seeded were active. The plain subiquity
unit was inactive and the installer directory listing was empty.
The sparse disk still matched the seed. The last two restores used
8cb6613 and Silicon 96d8c0f. The final PPM SHA-256 was
`d2624fc7bcf02b3a62374cea0f937346987243e63c2eeef4d7693a593c1c1f42`.
Check the snap-specific units before inferring installer state.

From tty2, use the same key planner with a 100,000,000-step initial
delay, 400,000-step event spacing and a 5,500,000,000-step budget.
Send the following line and Enter.

```sh
systemctl list-units --all "*subiquity*" --no-pager;systemctl --failed --no-pager;ls /snap;ls /autoinstall.yaml
```

At 195,970,000,000 steps both `snap.subiquity.subiquity-server.service`
and `snap.subiquity.subiquity-service.service` were active and running.
Revision 7020 was mounted. The failed units were polkit and udisks2.
`/autoinstall.yaml` was still missing, PIIX reported zero bytes written
and the sparse disk matched the seed byte for byte. The tty2 PPM
SHA-256 was
`b664c24b0b7aba316f1f55fb05ee25119d54c9a37d6ec9f96407cfbec5ec7ce4`.

Return to tty1 with Alt+F1 at step 195,970,000,000. Advance
10,000,000,000 steps, then another 25,000,000,000 without input.
At 230,970,000,000 tty1 showed Ubuntu Server and a successful
systemd-timedated start. PIIX reported 164,672,510 bytes read,
zero written and zero errors. The PPM SHA-256 was
`b050d0bda8b21d102de12d08e42da7376f3fa01e11b4999be43e8182907219a1`.

Repeat the Alt+F2 schedule above with the 3,500,000,000-step
budget and replace the command with the following.

```sh
ps -eo pid,stat,time,comm --sort=-time | head -20;ls -l /var/log/installer;ls /run/subiquity /autoinstall.yaml
```

At 234,470,000,000 the process list showed systemd-udevd with
11 minutes and 32 seconds of accumulated CPU time, ssh-keygen with
3 minutes and 33 seconds and two runnable python3.10 processes.
The installer log directory was empty. Both /run/subiquity and
/autoinstall.yaml were absent. PIIX reported 165,590,014 bytes
read, zero written and zero errors. The disk still matched the seed.
The PPM SHA-256 was
`dc39f439ef55050ae93ce995d46a47b94bd688e966b1b34f4a31fee012bafd72`.

Use Alt+F1 with the four key edges at steps 0, 2,000,000,
4,000,000 and 6,000,000 and a budget of 7,000,000,000.
At 241,470,000,000 tty1 displayed “connecting...” and “waiting for
cloud-init...”. PIIX reported 169,188,350 bytes read, zero written
and zero errors. The disk matched the seed. The first 676 progress
records matched all available samples from an interrupted attempt.
The PPM SHA-256 was
`caa4e3194046673297ec6ef1293a820b085ffc0553d3f5905a91f5534d6f903c`.

Continue for 9,000,000,000 steps without input. At step 250,470,000,000
tty1 still displayed “waiting for cloud-init...” with a spinner.
PIIX reported 174,300,158 bytes read, zero written and zero errors.
The disk still matched the seed. The PPM SHA-256 was
`5230c33608d2c6a457d1e738e78958f967fe9e3b98a04a26b954542e7ff883be`.

### Subiquity reads the seed and netplan exits 1

Run 15,000,000,000 more steps without input. At 265,470,000,000
tty1 showed Subiquity finishing `load_autoinstall_config`, applying
the configuration and completing a filesystem probe. The network
handler reported that `netplan apply` returned nonzero exit status 1.
PIIX recorded 183,762,014 bytes read, zero written and zero errors.
The seed disk was unchanged. PPM SHA-256 was
`5cec5c83d4385584b1e32378ad03d2dfd851eca20277cd15f5219a056bf9512b`.

Restore this pair with f3f413c and Silicon a78b59b. Switch to tty2
and request only diagnostic phrases from the installer log. Avoid
printing the configuration or complete log lines.

```sh
P=$(build/compact/key_plan 6000000000 400000 \
  'sudo grep -iEo "connection timed out|call failed|permission denied|network is unreachable|no such file or directory" /var/log/installer/subiquity-server-debug.log|tail;ls /autoinstall.yaml;sudo netplan apply >/dev/null 2>&1;echo apply-$?' \
  --delay=1000000000 --enter --compact)
"$RUN" --ram=3072 --load --progress=10000000 \
  --save-at="6000000000,0:key:17:0:1,2000000:key:6:0:1,4000000:key:6:0:0,6000000:key:17:0:0,${P#*,}" \
  --load-osad="$D/install265.osad" --save-osad="$D/netdiag.osad" \
  --map-iso "$ISO" <"$D/install265.osfc" >"$D/netdiag.osfc" 2>"$D/netdiag.log"
```

At 271,470,000,000 the query returned “Call failed” and “Connection
timed out”. The file `/autoinstall.yaml` now existed. Resume for
4,000,000,000 steps without input. At step 275,470,000,000 tty2
displayed `apply-0` and a new prompt. PIIX reported 185,683,038
bytes read, zero written and zero errors. Both disk images matched
the original seed. The PPM SHA-256 was
`6faa4b5dc2d0210dca849141512d8a3e136af4d88459b592596f9566d4239c1d`.

The [QEMU control](#qemu-seed-control) with instruction counting
at shift 4 also saw an installer failure followed by success at
the shell. The filtered output cannot associate a specific log line
with a process. It does not establish the cause of the failure.

At the tty2 prompt, use the same compact key planner to restart
the installer on the disposable guest.

```sh
P=$(build/compact/key_plan 6000000000 400000 'sudo snap restart subiquity;echo restart-$?' \
    --delay=5000000 --enter --compact)
```

Use `--save-at="$P"` with the preceding machine, primary and ISO.
At 281,470,000,000 the console reported “Restarted.” and `restart-0`.
The PPM SHA-256 was
`305840721eb523879fc1347c5641e5b1051e7f89858b2c2498e9cf0f5a079cf1`.
PIIX reported 187,276,382 bytes read, zero writes and zero errors.
The disk still matched the seed. This confirms the service restart
only.

Switch to tty1 with Alt+F1 using the following schedule.

```sh
P=4000000000,0:key:17:0:1,2000000:key:5:0:1,4000000:key:5:0:0,6000000:key:17:0:0
```

At 285,470,000,000 the display showed the Ubuntu 24.04.4 LTS
tty1 banner. The PPM SHA-256 was
`77071885d7018d380bdb48a6a6340842bf41622d56920c2d2a472261d6b8e432`.
PIIX reported 188,718,174 bytes read, zero writes and zero errors.
The primary still matched the seed.

Continue without input for another 6,000,000,000 steps. At
291,470,000,000 the tty1 image was byte-identical. PIIX reads
reached 191,077,470 bytes without writes or errors. The disk
still matched the seed.

After 10,000,000,000 more steps without input, at 301,470,000,000
the same tty1 frame persisted. Reads reached 194,878,558 bytes
without writes or errors and the primary still matched the seed.

Use 39d8ccb with Silicon 0e8512b. Repeat the tty2 diagnostic
schedule above, changing both 6,000,000,000-step limits to
4,000,000,000. Use the following text as the key planner input.

```text
systemctl is-active snap.subiquity.subiquity-server snap.subiquity.subiquity-service;sudo tail -120 /var/log/installer/subiquity-server-debug.log|grep -iEo "timeout|netplan|traceback|cloud-init|autoinstall|fail|timezone"|tail;echo diag-end
```

At 305,470,000,000 both services reported active. The log tail
included netplan and failure messages. The primary matched the
seed and PIIX recorded 196,320,350 bytes read without writes or
errors. The PPM SHA-256 was
`e4858a5ba2aae2f8121aeab38b428b978b45ace580701c481652265dea8a62bf`.

Inspect the timestamps on a separate branch. Give the planner
3,000,000,000 steps, gap 400000, the following text and
`--delay=5000000 --enter --compact`. Use its output with
`--frame="$P"` instead of saving.

```text
date -u;sudo stat -c "%y %s" /var/log/installer/subiquity-server-debug.log;systemctl show snap.subiquity.subiquity-server -p ActiveEnterTimestamp -p CPUUsageNSec;ps -eo comm,time,stat --sort=-time|head;echo stamp-end
```

The guest reported 19:18:42 UTC. The log timestamp of 19:04:25
preceded service activation at 19:12:35, so the tail cannot
confirm a new failure. Two Python processes were runnable.
The PPM SHA-256 was
`483e7e22420cce96c760842ef08b3c0df26a9959acdbbc9338a16183c833f0b8`.

From the 305,470,000,000 image, repeat the Alt+F1 schedule
with a limit of 20,000,000,000. At step 325,470,000,000 the
restarted installer showed “connecting...” and “waiting for
cloud-init...”. PPM SHA-256 was
`81c0fb35ad08de05ba0430af9e11576c1b4134f88bc3d6b782fd029985c6e804`.
PIIX reported 209,165,406 bytes read and zero writes or errors.
The disk remained identical to the seed.

Run another 15,000,000,000 steps without input. At 340,470,000,000
Subiquity had started installation and failed in the network
configuration handler. The screen again showed `netplan apply`
returning status 1, a network failure report and an offer to
start a shell. This is a new observed failure after the restart.
PPM SHA-256 was
`b4f8b65f10b3e2c01a7905645e487e66cf0679f59b113696fd8cedeab78e4edb`.
PIIX recorded 363,842,750 bytes read and zero writes or errors.
The primary still matched the seed.

### Repeat with 1,024 TSC ticks per PIT tick

With the same stock BIOS inputs in a separate disposable directory,
add `--tsc-per-pit=1024` after `--boot=cd` in the initial command.
Use the reset runner from d4f3954 with the default Silicon ed78cca
profiles. This runs sixteen times as many CPU attempts per PIT tick
as the first experiment. At 120,000,000 steps the display still
showed “Booting from DVD/CD...”. Resume the machine and disk with
the later Enter schedule below.

```sh
"$RUN" --ram=3072 --load --progress=10000000 \
  '--save-at=5000000000,350000000:key:90:0:1,354000000:key:90:0:0' \
  --load-osad="$D/menu.osad" --save-osad="$D/linux.osad" \
  --map-iso "$ISO" <"$D/menu.osfc" >"$D/linux.osfc"
```

The first long-mode sample was at step 1,580,000,000. At step
5,120,000,000 the kernel reported freeing unused read-only data
at guest time 1.628664. The disk matched the seed. The PPM SHA-256
was `912b3e39a65563e3e5f8644ec536ccfeef785e8bdc1841fc96f626b4b496bb5e`.
The changed Enter schedule and kernel address randomization make
this a separate boot. Compare service readiness and installer stages
instead of expecting identical intermediate checkpoints.

Resume the machine and disk for 30,000,000,000 more steps without
input. At step 35,120,000,000 the display showed the Subiquity
revision 7020 snap mounted, cloud-init-local starting and the system
time target reached. PIIX reported 57,973,662 bytes read, zero written
and zero errors. The disk matched the seed. The PPM SHA-256 was
`117501bab500e19afab558c16a5768d682da13fd2fad8a651e5ae3b330ca4559`.

After 15,000,000,000 additional steps without input the console
showed the time synchronization and name resolution services
started and AppArmor profiles loaded. At step 50,120,000,000
PIIX reported 83,475,422 bytes read, zero written and zero errors.
The disk still matched the seed. All 1,500 progress samples matched
the same interval before a host interruption. The PPM SHA-256 was
`3b5bf5876f74f71c60c6488bbee0b9ae4b205420678f6b79450739f8e3e6d1d3`.

Continue without input for another 15,000,000,000 steps. At step
65,120,000,000 cloud-init had finished its local stage, systemd had
reached the network target and the cloud-init network stage was
starting. PIIX recorded 101,286,910 bytes read, zero written and
zero errors. The disk matched the seed. The first 438 progress
records matched the remaining samples of the interrupted run,
covering all 1,938 samples across the restore. The PPM SHA-256 was
`96e36e7161e5c5f8e5796c0d71f73dbc2d310bd973e7be57cca692afc3823b5f`.

After 20,000,000,000 more steps without input the guest reached
the login target and finished cloud-init's configuration stage.
The console also showed snapd and snapd.seeded starting. At step
85,120,000,000 the disk matched the seed and PIIX reported 121,590,782
bytes read, zero writes and zero errors. Restore this image and disk
with OsEmu f3f413c and Silicon a78b59b for subsequent runs. The PPM
SHA-256 was
`79de61ebbc840bcb82cd0b581f6fedcd4002f4cb3f3edf49e56e36534eebfc3e`.

Advance 8,000,000,000 steps without input. At step 93,120,000,000
the console reported that the Snap Daemon had started and the
refresh hold service had finished. PIIX reported 126,780,414 bytes
read with zero writes and zero errors. The disk still matched the
seed. The PPM SHA-256 was
`6fd6555c3329724be54beae916bd6ed712100f7c4ffd6f0cf6e5e73166208a6a`.
All 800 progress lines at 10,000,000-step intervals matched the
corresponding prefix of a longer interrupted run from the same input.

Restore and repeat the same interval. The first 730 lines matched
the remainder of the interrupted log. This reproduced all 1,530
recorded samples across the new checkpoint boundary. At step
101,120,000,000 the time and date service had started. The console
PPM SHA-256 was
`0c81a669e4ca35f7e1a1788dacfd269c232b28d57bd29a560400968fdf1dc0b1`.
PIIX reported 133,608,446 bytes read, zero writes and zero errors.
The disk was byte-identical to the seed.

Repeat with another 10,000,000,000 steps and no input. At
111,120,000,000 the console showed the tty1 banner after the time
and date service. The PPM SHA-256 was
`41f7b5068f5fbbcc3bad43c54f9d853db080ec8a7f08a87e9a5e6bbea6752e60`.
PIIX reported 143,631,358 bytes read, zero writes and zero errors.
The primary still matched the seed.

At 121,120,000,000 after another 10,000,000,000 steps without
input, the frame again matched the 101,120,000,000 image exactly.
PIIX reads reached 150,578,174 bytes, with zero writes or errors.
The disk still matched the seed.

Resume at the same rate with OsEmu 39d8ccb and Silicon 0e8512b.
After another 20,000,000,000 steps the 141,120,000,000 frame
matched the 101,120,000,000 frame. PIIX reported 153,572,350 bytes
read without writes or errors and the disk still matched the seed.

Continue another 20,000,000,000 steps. At 161,120,000,000
Subiquity showed “connecting...” and “waiting for cloud-init...”.
PPM SHA-256 was
`7087d5fd36f410b5650661a38f98826815c11d5d5c972968807b81c20103e025`.
PIIX reads rose to 637,047,806 bytes with zero writes or errors.
The primary matched the seed.

After 15,000,000,000 further steps at the faster setting, the
176,120,000,000 console still showed the cloud-init wait. PPM
SHA-256 was
`7ee5ed8875940ea7008bbbef397f148680133df5f2c33d7cf67897ac5a6d62e3`.
PIIX reads reached 1,069,405,182 bytes. The primary was unchanged
with zero writes or errors.

At 191,120,000,000 after another 15,000,000,000 steps, Subiquity
had progressed to applying the autoinstall configuration. The
console showed the start of Network's `wait_for_apply` and the
completion of the filesystem probe. Neither confirms successful
network setup. PPM SHA-256 was
`5e39ecc7911e4700519079c73e94506505cb0e5f90c989fdc5945dcfa23891e8`.
PIIX reads reached 1,461,742,686 bytes. The disk still matched
the seed, with zero writes or errors.

After another 10,000,000,000 steps, the 201,120,000,000 console
showed `Continue with autoinstall? (yes|no)`. It had advanced
past the earlier network configuration failure without manual
intervention. PPM SHA-256 was
`39b8dedf21855be28e574a0954a892b0c834a55edabfe26cfaf645195da7a293`.
PIIX reported 1,795,042,398 bytes read, zero writes and zero
errors. The primary still matched the seed byte for byte.
Keep this pair for a repeat from the confirmation prompt.

On the **disposable** 16 GiB installation target only, confirm
with the compact key planner. Keep the input pair as `fast201`
and direct both outputs to fresh paths.

```sh
P=$(build/compact/key_plan 10000000000 1000000 yes --enter --compact) || exit 1
"$RUN" --ram=3072 --load --progress=10000000 --save-at="$P" \
  --load-osad="$D/fast201.osad" --save-osad="$D/fast211.osad" \
  --map-iso "$ISO" <"$D/fast201.osfc" >"$D/fast211.osfc" 2>"$D/fast211.log"
```

At 211,120,000,000 the console showed completion of
`subiquity/apply_autoinstall_config`. The primary still matched
the seed. PIIX reported 2,019,718,238 bytes read and no writes
or errors. PPM SHA-256 was
`771feb41d91521cac6e35f82db5e6cee1a08143a8a3aa46bbccc3cd0d2d45317`.

Resume with Silicon 83b18ca and the same PC runtime, no input
and a 30,000,000,000-step limit. At 241,120,000,000 Subiquity
had finished configuring APT and started Curtin's initial step.
PIIX reported 3,058,701,406 bytes read with no writes or errors.
The primary still matched the seed. PPM SHA-256 was
`e3fc09d725d03a0a69510e88e8af5d34d2bdf90f04269a09a2152ffdbcb82065`.

After another 20,000,000,000 steps without input, at 261,120,000,000,
Curtin had finished the initial step and entered the partitioning
stage. The disk still matched the seed byte for byte. PIIX reported
3,410,292,862 bytes read with zero writes and zero errors. PPM SHA-256
was `7dff382f8265d729a970aad6b6063f6d585e245017dcef727069b80933db2191`.

### Partitioning and the start of extraction

Continue for another 30,000,000,000 steps on the same disposable
disk. The 10,000,000-step progress samples first showed more
allocated pages at 265,680,000,000, when the count rose from
3 to 26. At 291,120,000,000 the console showed partitioning
complete and Curtin in the extract step. PPM SHA-256 was
`6fbcf7c23493106ab159c42f26fa6c1863d2b51f5495171b411bfb06fd3d75ca`.
The 16 GiB primary held 5,479 allocated pages. PIIX reported
3,452,761,214 bytes read, 365,637,632 written and zero errors.

Check a separate sparse raw export without mounting the guest
filesystem. Use a new destination in the private directory.

```sh
build/osad/osad_raw --to-raw "$D/fast291.osad" "$D/fast291.raw"
blkid -p -s PTTYPE "$D/fast291.raw"
od -An -tu8 -j584 -N8 "$D/fast291.raw"
od -An -tu4 -j592 -N8 "$D/fast291.raw"
od -An -tu8 -j1056 -N16 "$D/fast291.raw"
od -An -tu8 -j1184 -N16 "$D/fast291.raw"
blkid -p -O 2097152 -s TYPE "$D/fast291.raw"
```

The GPT entries started at LBA 2 with 128 slots of 128 bytes.
The BIOS boot partition occupied LBAs 2,048–4,095 and the second
partition occupied 4,096–33,552,383. The latter contained ext4.
These checks establish the on-disk layout. Extraction and bootloader
installation still need separate verification.

### Profile the extraction step

Continue the preceding installation for 40,000,000,000 more steps.
At 331,120,000,000, Curtin was still extracting. The primary held
6,703 allocated pages. PIIX DMA reported 3,472,761,982 bytes read,
453,984,256 written and zero errors. The one-step PPM SHA-256 was
`b068612bd6f0947dc02aa4a04c5052c56fadfc9882aef4cdf228fa223baf498c`.

Use that OSFC and its matching OSAD for an independent experiment.
Build the measurement runners with OsEmu 39c4f23, Silicon 9ceb192
and release Omega 67a11e155d7. Use a private directory. The profile
and logs can include guest data. The training run returns 1 on
budget exhaustion.

```bash
rc=0
"$RUN" --ram=3072 --load --train --progress=10000000 --steps=100000007 \
  --load-osad="$D/fast331.osad" --map-iso "$ISO" <"$D/fast331.osfc" \
  >"$D/train.out" 2>"$D/train.log" || rc=$?
test "$rc" = 1 && grep 'budget exhausted' "$D/train.log"
sed -n 's/^train //p' "$D/train.log" >"$D/rows"
"$TRAINER" --train <"$D/rows" >"$D/span.omg"
```

Two kernel pages in the same address space accounted for 1,468
of 1,536 samples. The [trainer](../tools/read-profile/#learn-straight-line-spans-from-samples)
accepted 504 records and selected eight spans. The loop selector
returned 2. The span module SHA-256 was
`314042bbbc979d0920120f7f188a2dd0b383558c72e00efd4cb7275b8162527f`.

Use the default build A and replace only the private span module
for build B. Repeat the training interval from the original save
using `--profile --progress=1000000 --save-at=100000007` and a
separate `--save-osad` after `--load-osad`. Both complete OSFC
images and logs matched after excluding B's compiled span line
from the logs. The OSADs matched the starting disk. B committed
24,435,078 steps in 4,249,200 span calls.

Restore A's resulting OSFC and OSAD in both runners. Use
`--progress=10000000 --steps=1000000007` without profiling or saving.
Pin the runner and [progress observer](../tools/progress-time/) to
CPU 4. Subtract the first timestamp from the last for 990 million
steps excluding load. Discard one AB warm-up. All complete logs
and serial streams matched. The host recorded 19 more throttled
periods including warm-up.

| Order | Default seconds | Profiled seconds |
| --- | ---: | ---: |
| BA | 19.233867 | 18.890086 |
| AB | 18.816147 | 18.186851 |
| BA | 20.080055 | 18.529125 |
| Median | 19.233867 | 18.529125 |

The median fell 3.7%. This compares one following interval from
the same installation and excludes the cost of building B.

In a private variant allow trailing register copies, address
calculations and ordinary loads after the last arithmetic flag
writer. Retrain on the same records. The OSFC, disk and adjusted
logs matched again. Coverage fell to 23,108,018 steps in 4,167,504
calls. Keep the existing selector. This variant was not timed.

### Curtin post-installation hooks

From fast331 run another 120,000,000,000 steps with the same media,
TSC and disk settings. Use separate output files for fast451.
The saved step was 451,120,000,000. The primary had 15,025 allocated
pages. PIIX DMA counters were 4,105,847,934 bytes read, 1,038,090,240
written and zero errors. Use the [mapped loader](installer-menu.md#map-a-checkpoint)
at 978c0dd with Silicon 2d485aa to check the screen. Expect status 1
and budget exhaustion.

```bash
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/fast451.osad" \
  --map-osfc="$D/fast451.osfc" --map-iso "$ISO" \
  >"$D/fast451.ppm" 2>"$D/fast451-frame.log"
```

The one-step PPM SHA-256 was
`d9cdfc83287cf392144f17eec9d16acef9a234b689431277e5fb4cfeb36a2ece`.
The console had advanced from extraction to Curtin's curthooks
stage, showing iSCSI, mdadm, NVMe and kernel setup. This checkpoint
does not establish that installation finished or that the target boots.

Continue with the mapped loader and `--save-at=40000000000`, adding
`--save-osad` after `--load-osad`. At 491,120,000,000 the one-step PPM
was identical. The read and write counters reached 4,387,947,646 and
1,038,241,792 bytes respectively, with zero DMA errors.

Repeat with 80,000,000,000 more steps. At 571,120,000,000 the
installer still displayed the same kernel installation screen.
PIIX DMA had read 4,418,770,046 bytes and written 1,753,612,288
with no errors. The primary held 25,846 pages. The unchanged
screen alone does not indicate a stall or a successful install.

Resume for 60,000,000,000 more steps with OsEmu c960e27 and
Silicon c6cee4f. At 631,120,000,000 Curtin displayed service
configuration including iSCSI and mdadm. DMA read 4,452,631,678
bytes and wrote 2,433,228,800 with zero errors. The disk held
35,122 pages. The one-step frame from OsEmu 2dd5a3f had SHA-256
`3a22ca5bbc44e38fe8921afc89c213342582301ca521c49991976f39f9db20c6`.

For further intervals, use the [shutdown-aware checkpoint action](../devices/ata_stream/#keep-the-disk-when-an-installer-powers-off).
It preserves a primary disk if the installer powers off before the
next cut. Keep the ISO attached until the shutdown.

```sh
"$RUN" --ram=3072 --load --progress=10000000 --save-until=80000000000 \
  --load-osad="$D/fast631.osad" --save-osad="$D/fast711.osad" \
  --map-osfc="$D/fast631.osfc" --map-iso "$ISO" </dev/null \
  >"$D/fast711.osfc" 2>"$D/fast711.log"
```

### Ubuntu self-installation through ACPI power-off

The run above reached 711,120,000,000 with a resumable checkpoint.
At that point the console reported a failed unmount of
`cdrom.mount`. A separate one-billion-step frame probe showed the
same screen. Keep the ISO attached and resume the original cut
without sending keys. Use OsEmu 2dd5a3f and Silicon c6cee4f.

```sh
set -eu
umask 077
"$RUN" --ram=3072 --load --progress=10000000 --save-until=20000000000 \
  --load-osad="$D/fast711.osad" --save-osad="$D/installed-here.osad" \
  --map-osfc="$D/fast711.osfc" --map-iso "$ISO" </dev/null \
  >"$D/stop.osfc" 2>"$D/stop.log"
test ! -s "$D/stop.osfc"
grep '^ACPI power off retired=' "$D/stop.log"
cmp "$D/fast711.osad" "$D/installed-here.osad"
```

The last progress sample was at 715,420,000,000 steps. The runner
exited 0 on ACPI power-off after 708,625,663,909 retired instructions.
PIIX DMA read 4,572,259,998 bytes and wrote 2,641,453,056 with no
errors. The 16 GiB disk held 37,467 pages and matched the 711 billion
cut byte for byte. The 2,455,739,392-byte OSAD had SHA-256
`061eae0256bb03b07fe95cad02ff90f944eeaf4b408e5a880f038b3ad54ef0ae`.
The Ubuntu 24.04.4 Server ISO was unmodified. This path used the
disposable NoCloud disk, the earlier interactive confirmation and
multiple checkpoint restores.

For an independent boot check, export with
`build/osad/osad_raw --to-raw "$D/installed-here.osad" "$D/from-os.raw"`.
Use the [installed disk command](#boot-the-installed-disk-without-the-iso)
with this new raw file, fresh snapshot overlay and no optical drive.
On QEMU TCG 10.0.13 with the default clock, the guest reported a
wait-online failure without a network device. Switch to tty2 and
send Return after cloud-init finishes. The console showed
`Ubuntu 24.04.4`, `tty2` and `orbit login:`.

### Profile kernel setup

Repeat the [extraction profile](#profile-the-extraction-step) from
fast451 with `--map-osfc`. Use OsEmu 978c0dd and Silicon 2d485aa
for the baseline. Of 1,536 samples, 1,300 were direct dispatches.
The trainer received 486 records. Use the same records with the
original span selector and with Silicon 4d89812. The second module
had SHA-256 `11396208d896e66de7a317a26a30f8788c86f1854c739249c8c5aba89142c368`.
Keep both private.

Save at 100,000,007 with profiling on and a progress line every
10,000,000 steps. The original spans ran 792,147 steps in 168,551
calls. Allowing plain rotates raised coverage to 875,671 steps in
168,464 calls. The three machines produced the same OSFC SHA-256
`154f4911051449c8f14e4fb22f42e8fcf92a3db0f5f6f4ff5d124819e54a1deb`.
Each OSAD matched the starting disk and the logs matched after
removing only the compiled span counter.

Restore fast451 each time on CPU 4. Use `--steps=1100000007` with
profiling off and the same progress interval. Subtract the timestamp
at 110 million steps from that at 1.1 billion. Rotate the order as
shown. All serial output and diagnostic logs matched.

| Order | Default s | Original spans s | With rotates s |
| --- | ---: | ---: | ---: |
| Default, original, rotates | 31.021980 | 31.223724 | 31.448798 |
| Rotates, default, original | 34.100061 | 37.850560 | 31.846653 |
| Original, rotates, default | 28.242091 | 33.469559 | 28.113997 |

The additional coverage was under 0.1 percentage point. The host
recorded 3,109 more throttled periods. The default had the lowest
median. Keep the guest profile out of the default runner.

### QEMU seed control

On QEMU, use `sendkey ret` at the menu and `sendkey alt-f2` after
the live system starts. Check just the following fields at the shell
to avoid exposing the password hash.

```sh
cat /var/lib/cloud/data/instance-id
sudo grep hostname /var/lib/cloud/instance/user-data.txt
```

QEMU returned `iid-osemu-disposable` and `hostname: orbit`. This
verifies discovery of both files by cloud-init in the QEMU guest.
The live system listed a failed `snapd.seeded.service` and both
Subiquity services subsequently appeared active in `snap services`.
The shell checks alone establish neither installer acceptance nor
seed discovery in OsEmu.

On the same no-NIC QEMU run, Subiquity reached the language screen
with a warning that cloud-init had timed out after ten minutes. On
tty2, `cloud-init status` later returned `done`. Only casper-md5check
and fwupd-refresh were listed by `systemctl list-jobs`. The installer
had no /autoinstall.yaml. Record seed discovery, cloud-init completion
and installer acceptance separately when comparing OsEmu with TCG.
The warning alone does not identify which stage caused the delay.

After dismissing the warning and continuing offline through the mirror
screen, the Subiquity server logged a block probing TimeoutError. The
guided storage API returned FAILED. The live shell still showed the
16 GiB sda and 8 MiB sda1 in `lsblk`. A failed probe does not by itself
establish that the guest failed to enumerate the disk. This run used
the default QEMU clock on a busy host.

On a new copy of the seed disk, repeat the no-NIC QEMU command with
`-icount shift=4,sleep=off -rtc clock=vm`. This gives 16 ns per
instruction outside idle periods. On tty2 the instance ID again
matched, cloud-init returned `done`, and both Subiquity services
appeared active. The live shell listed sda and sda1, but polkit and
udisks2 were failed. After an hour of guest uptime there was still
no `/autoinstall.yaml` or `/run/subiquity`. The server process was
runnable and its journal showed language initialization. At this
point the QEMU monitor's `info blockstats` reported 5,569,024 bytes
read and zero written on ide0-hd0. Service activation alone is
insufficient evidence that the installer is accepting requests.

Later the same QEMU boot reached Subiquity's autoinstall data
handlers on tty1. The timezone handler failed when
`timedatectl list-timezones` exited 1. Subiquity wrote an error
report and offered a shell. On tty2 a later
`timedatectl list-timezones | head` printed ten zones, starting
with Africa/Abidjan. Running `sudo snap restart subiquity` reported
`Restarted.` This separates the observed installer failure from
an OsEmu-only problem. It does not establish the cause or a
successful installation.

On tty1 after the service restart the timezone handler completed.
Subiquity began applying the autoinstall configuration and logged
network setup, filesystem probing and the start of the install
handler. These are progress markers. Verify actual disk writes and
a cold boot before claiming an installed system.

The install handler then reported a failure running `netplan apply`.
On tty2 a subsequent `sudo netplan apply` returned zero. A second
`sudo snap restart subiquity` succeeded and tty1 again showed
`waiting for cloud-init...`. The next attempt also failed. The
server debug log showed `Call failed: Connection timed out` on
netplan stderr about 68 guest seconds after the command started.
QEMU reported 9,959,936 bytes read and zero written on ide0-hd0.

Repeat on another fresh seed copy with QEMU TCG 10.0.13 and
`-icount shift=0,sleep=off -rtc clock=vm` (1 ns per instruction
outside idle periods). In this run cloud-init reported `done` on
tty2. Return with `sendkey alt-f1`. Answer `yes` at the autoinstall
prompt only on the disposable disk. Curtin completed partitioning,
mounting and extraction, then started installing grub-pc. At that
point `info blockstats` showed 54,112,768 bytes read and 919,003,136
bytes written on ide0-hd0. This checks that the offline seed can
drive installation under TCG. Curtin subsequently reported that
grub-pc had finished and kernel installation had started. The guest
powered off and the monitor exited successfully.

### Boot the installed disk without the ISO

Use the powered-off 16 GiB raw disk from the shift=0 control.
Keep the original unchanged. In QEMU 10.0.13 use

```sh
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -cpu Haswell -m 3072 \
  -nic none -vga std -serial file:"$D/cold.serial" -display none \
  -boot order=c -bios "$ROM" \
  -drive file="$D/qslow.raw",format=raw,if=ide,index=0,snapshot=on \
  -no-reboot -monitor stdio
```

The default-clock TCG guest reported a clean ext4 filesystem on sda2
and mounted it. It reached systemd and cloud-init. Journal flush, udev,
time sync, name resolution and network wait all reported failures during
startup. Some services restarted. The guest had no network adapter.
Switch to tty2 with `sendkey alt-f2`. It eventually presented
`Ubuntu 24.04.4 LTS orbit tty2` and accepted the seed account.
At the shell, `id` returned UID 1000 for test, `uname -r` printed
`6.8.0-100-generic` and `findmnt -n -o source /` returned `/dev/sda2`.
The snapshot was discarded after this check.

Import the same raw disk with the Omega tool. With Silicon 7e12dc4,
the e29ec60 PC and the same packed firmware as the installer, use
the following commands. With only one drive omit `--boot`. That option
selects between optical media and a hard disk when both are present.

```sh
set -e
umask 077
build/osad/osad_raw --from-raw=6144 "$D/qslow.raw" "$D/installed.osad"
"$RUN" --ram=3072 --piix-dma --progress=10000000 --save-at=15000000000 \
  --sparse=16,6144 --save-osad="$D/osdisk15.osad" \
  "$D/vars.fd" "$D/installed.osad" <"$DISPLAY_ROM" \
  >"$D/osdisk15.osfc" 2>"$D/osdisk15.log"
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/osdisk15.osad" \
  <"$D/osdisk15.osfc" >"$D/osdisk15.ppm" || test "$?" = 1
```

The imported disk had 33,580 allocated pages. A separate frame run
stopped at 2.5 billion steps in long mode with a black display.
The longer boot took 1,023 seconds including disk import into memory
and checkpoint output. At 15 billion steps the restored console showed
successful journal flush, swap activation and the local filesystems
target. PIIX DMA reported 64,291,840 bytes read, 8,163,328 bytes written
and zero errors. The resulting disk held 33,645 pages. This boot used
neither an ISO nor a kernel override. The installer itself ran in QEMU.

Continue the installed guest with the same CPU and PC.

```sh
"$RUN" --ram=3072 --load --progress=10000000 --save-at=35000000000 \
  --load-osad="$D/osdisk15.osad" --save-osad="$D/osdisk50.osad" \
  <"$D/osdisk15.osfc" >"$D/osdisk50.osfc" 2>"$D/osdisk50.log"
"$RUN" --ram=3072 --load --frame=1 --load-osad="$D/osdisk50.osad" \
  <"$D/osdisk50.osfc" >"$D/osdisk50.ppm" 2>"$D/osdisk50-frame.log" || test "$?" = 1
```

At 50 billion steps tty1 displayed `Ubuntu 24.04.4 LTS orbit tty1`
and `orbit login:`. Cloud-init 25.2 reported completion after 722.06
guest seconds. PIIX DMA totals were 164,361,216 bytes read and
32,661,504 written with zero errors. The disk held 33,672 pages.
The PPM SHA-256 was
`71ebfa30f9845fcf27717ff71e4458c65fb38709e5a4dd2a14c8eaaa6d99eb40`.

### Verify the installed Ubuntu account

Restore `osdisk50` and send three compact keyboard groups to tty1.
All times below are relative to that restore. Use a disposable password
on an isolated host. Command arguments, key schedules and checkpoints
can reveal credentials. Keep them private and disable shell tracing.

| Text followed by Enter | First edge | Gap between edges |
| --- | ---: | ---: |
| `test` | 5,000,000 | 400,000 |
| Disposable seed password | 30,000,000 | 200,000 |
| `id;uname -r;findmnt -n -o source /` | 3,500,000,000 | 400,000 |

Check the username alone first. At 30 million steps the console
displayed the password prompt. At 70 million steps the same run
reported a login timeout. The guest clock advances through idle time.
Use the [group format](../tools/key-plan/) and replace the leading
step count with `3000000000+5000000000+6700000000` for a multi-frame
capture. Pass this plan to `--frame` with the same RAM, OSFC and OSAD
as above. No ISO or installation seed is attached.

The first frame showed the `test@orbit:~$` prompt. The second showed
UID 1000 and GID 1000 for test, kernel `6.8.0-100-generic`, root
device `/dev/sda2` and a new prompt. All three results matched TCG.
The second 1280 × 800 PPM, including its header, had SHA-256
`0dd6ca0e1e79f31b5676d20866f8511708ad3c7437d30a2f09a4a4bf5f7d021c`.
This checks the installed system through login. It does not exercise
the full installation process on OsEmu.

### Write a file and shut down the installed guest

Starting from the same `osdisk50` pair, repeat the three input groups
with a 15 billion step bound. Keep the same login delays. At 3.5
billion steps send this shell line followed by Enter.

```sh
echo roundtrip-73192 > ~/proof;sync;cat ~/proof;systemctl poweroff
```

Pass the compact plan as `--frame="$plan"` with `--ram=3072 --load`,
`--progress=10000000`, `--load-osad="$D/osdisk50.osad"` and
`--disk-out="$D/powered.osad"`. Redirect the OSFC to stdin and
capture stdout in a private PPM. The console reached the power-off
target and displayed the shutdown message. OsEmu exited successfully
on ACPI power-off after 778 progress samples. The retired count was
`0xd341b2912`. PIIX DMA reported 214,094,848 bytes read, 63,721,472
written and zero errors. The disk contained 33,911 sparse pages.

| Output | SHA-256 |
| --- | --- |
| Final 1280 × 800 PPM | `4b9f10d99cba1303ada69713c990e477304a6eeb846469b240d831b485854d85` |
| Powered-off OSAD | `04cb0f51084cfa7d6bdecc52c15c5bc23a74ae0a6fd677847178ed15e3a0c3dd` |

Start a new PC with only the powered-off disk. Use the same firmware
and empty variable store. Leave the ISO and installation seed detached.

```sh
"$RUN" --ram=3072 --piix-dma --progress=10000000 --save-at=50000000000 \
  --sparse=16,6144 --save-osad="$D/roundtrip.osad" \
  "$D/vars.fd" "$D/powered.osad" <"$DISPLAY_ROM" \
  >"$D/roundtrip.osfc" 2>"$D/roundtrip.log"
```

### Verify persistence on a fresh PC

The disk-only cold boot above reached `orbit login:` at 50 billion
steps. The runner used the PC clock changes from e92700c and the
x86 CPU implementation from Silicon dd8ce9b. There was no restored
CPU or RAM state from the previous boot. The new checkpoint includes
33,986 allocated disk pages. PIIX DMA recorded no errors.

Restore the new `roundtrip` pair. Use the same private login procedure
as above. Verify the password prompt with just the first input group
at 30 million steps. From the same checkpoint repeat all three groups
with the last one at 3.5 billion steps and capture the frame at 5.5
billion steps. Replace the command with the following read-only check.

```sh
cat ~/proof;id;uname -r;findmnt -n -o source /
```

The first output line was `roundtrip-73192`. The guest reported UID
1000 as `test`, kernel `6.8.0-100-generic` and root on `/dev/sda2`.
The shell prompt returned. The login banner also reported that it
could not reach the Ubuntu release service. The final PPM SHA-256 was
`92fb5b0739c0922aab41d6f84fe48c2e7d4b5bd8a9414c380f01757037e7397b`.
This verifies a write, clean shutdown, fresh boot and read on OsEmu.
The initial installation was performed in QEMU.

## Measure descending byte transfers

During this stock BIOS boot, samples after the Enter key clustered at
`0xc6a3` through `0xc6ae`. Disassembly showed a 32-bit loop subtracting
one from an index, branching on borrow, loading and storing a byte via
the index and jumping back. Silicon `25da4c2` recognizes this instruction
sequence with variable register assignments and validates eight trips.
The PC requires a quiet grant of at least 40 instructions and two plain
RAM spans. It moves a word only when the transfer order is equivalent.
A stale fetch, alias with the instruction page, unsafe overlap, debug
trap or imminent clock boundary leaves execution to the ordinary path.

Use the same initial menu and seed for both builds. Set `N` to a fresh
name for each invocation. Run the baseline and candidate once to warm
the host. Alternate order starting with the candidate for measured pair 1.
For each pair compare the machine, disk and log with `cmp`.

```sh
time taskset -c 4 "$RUN" --ram=3072 --load --progress=10000000 \
  '--save-at=100000003,0:key:90:0:1,4000000:key:90:0:0' \
  --load-osad="$D/menu.osad" --save-osad="$D/$N.osad" \
  --map-iso "$ISO" <"$D/menu.osfc" >"$D/$N.osfc" 2>"$D/$N.log"
```

Both runners used Omega `67a11e155d7` and the same PC register grants.
The baseline used Silicon `80d23c5`. The candidate added the transfer
path. The host also ran builds and other guests on different CPUs.
Times in seconds include checkpoint and ISO loading and saving outputs.

| Pair | Baseline elapsed | Candidate elapsed | Baseline user | Candidate user |
| --- | ---: | ---: | ---: | ---: |
| 1 | 26.191 | 21.136 | 19.698 | 15.781 |
| 2 | 26.842 | 23.642 | 20.589 | 17.878 |
| 3 | 25.460 | 22.910 | 19.320 | 17.379 |
| 4 | 23.330 | 18.591 | 17.434 | 14.172 |
| 5 | 25.737 | 20.705 | 19.751 | 15.847 |
| Median | 25.737 | 21.136 | 19.698 | 15.847 |

Median elapsed time fell 17.9% and median user time fell 19.6%.
Every pair matched on all three outputs, including the warm-up.
The warm-up OSFC SHA-256 was
`a2ff9c13a2776c90b8398bedbe37662ea3de61ee0b3ae68a5a5ee798c93e479c`.
The interval ends inside the boot loader. It has no equivalent step
counter in QEMU.

As a longer correctness check the accelerated build also repeated
the 4,500,000,000-step Enter schedule above. The 450 progress samples,
the full log, the 326 MiB machine image and the sparse disk matched
the baseline byte for byte at cumulative step 4,620,000,000.

### Login and write on the OsEmu installation

Use the [disk installed here](#ubuntu-self-installation-through-acpi-power-off)
and the same reset executable. Leave out both the optical image and
the installation seed. Start with the original empty variable file.

```sh
"$RUN" --ram=3072 --piix-dma --progress=10000000 --save-at=50000000000 \
  --sparse=16,6144 --save-osad="$D/self50.osad" \
  "$D/vars.fd" "$D/installed-here.osad" <"$DISPLAY_ROM" \
  >"$D/self50.osfc" 2>"$D/self50.log"
"$RUN" --ram=3072 --load --progress=10000000 --save-at=10000000000 \
  --load-osad="$D/self50.osad" --save-osad="$D/self60.osad" \
  --map-osfc="$D/self50.osfc" </dev/null >"$D/self60.osfc" 2>"$D/self60.log"
```

At 50 billion steps a one-step frame still showed cloud-init.
At 60 billion it showed Ubuntu 24.04.4, the login prompt and
cloud-init completion. PIIX DMA read 168,354,816 bytes and wrote
36,691,968 with zero errors. The disk held 37,560 pages.

Repeat the [three private keyboard groups](#verify-the-installed-ubuntu-account)
on self60 with a single 6,700,000,000-step frame. The shell reported
UID and GID 1000, Linux 6.8.0-100-generic and root on sda2.
The PPM SHA-256 was
`192806dc269bb7eef45705085927accbb5e7e0b0d6a1fb59f7c2d478de44892b`.

Restore self60 again. Use the [15 billion step write procedure](#write-a-file-and-shut-down-the-installed-guest)
with a new output selfWrite.osad. Enter this line in the guest.

```sh
echo proof-$((706*103)) > ~/osemu-install;sync;cat ~/osemu-install;systemctl poweroff
```

The guest powered off after 66,737,326,784 retired instructions.
PIIX DMA read 217,814,016 bytes and wrote 68,747,264 with zero errors.
The disk held 37,928 pages. SHA-256 was
`1995a83ba2a60bde93a7a98ebe3e4e17268a5e47082c1ef8624b17f55ef48dfd`.
Independently read the file using the Omega ext4 reader.

```sh
build/osad/osad_raw --read-ext4=/home/test/osemu-install "$D/selfWrite.osad" \
  >"$D/marker"
printf 'proof-72718\n' | cmp - "$D/marker"
```

This returned 0 and all 12 bytes matched. Reading the same path
on installed-here.osad returned 2 with empty stdout.

### Read the marker after a fresh disk-only boot

Start a new PC from the powered-off disk. Supply the original empty
variable file and display ROM. Leave out the ISO, seed and all earlier
machine checkpoints. Allow space for a new 2.4 GiB disk and the OSFC.

```sh
"$RUN" --ram=3072 --piix-dma --progress=10000000 --save-at=50000000000 \
  --sparse=16,6144 --save-osad="$D/reopen50.osad" \
  "$D/vars.fd" "$D/selfWrite.osad" <"$DISPLAY_ROM" \
  >"$D/reopen50.osfc" 2>"$D/reopen50.log"
```

OsEmu 2dd5a3f with Silicon c6cee4f reached the Ubuntu 24.04.4 login
prompt by 50 billion steps. PIIX DMA read 173,671,424 bytes and wrote
32,894,976 with zero errors. The new disk held 37,996 pages.

Restore the new reopen50 pair with OsEmu cf42ab7 and Silicon 89fb4b8.
Use the [three private keyboard groups](#verify-the-installed-ubuntu-account)
over 6,700,000,000 steps. Enter the following command after login.

```sh
cat ~/osemu-install;id;uname -r;findmnt -n -o source /
```

The guest printed `proof-72718` on its own line and reported UID
and GID 1000, kernel 6.8.0-100-generic and root on sda2. The frame
SHA-256 was
`73947a77cb3624dedbedb495df467c040a7204fb8fad4514bd85eca89c22dfa6`.
The powered-off selfWrite.osad retained its original SHA-256 and
the independent ext4 reader still returned the same 12 bytes.
