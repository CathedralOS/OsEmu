# FreeBSD offline installation experiment

Use the [same firmware](freebsd.md#firmware) as the boot-only
test with a new, disposable 8 GiB primary disk. The optical image
is different. The installer on Disc 1 uses offline pkgbase packages.
There is no need for an external network.

## Media and disk

Keep all generated files in `build/freebsd`. Start with the `D`,
`BASE`, `RUN`, SHA256 file and `display.rom` from the
[boot-only procedure](freebsd.md). Check the compressed and raw
Disc 1 bytes before execution.

```sh
F=FreeBSD-15.2-RELEASE-amd64-disc1.iso
ISO=$D/$F
curl -fsSL "$BASE/$F.xz" -o "$ISO.xz"
(cd "$D" && grep 'disc1.iso.xz)' SHA256 | sha256sum -c -)
xz -dk "$ISO.xz"
(cd "$D" && grep 'disc1.iso)' SHA256 | sha256sum -c -)
```

The verified raw ISO was 1,343,555,584 bytes with SHA-256
`ca434b4ab155ac8d68938ef19bcbbda18041dd7b67e3c9ce2ffa5ac2d5185b7a`.
The 64 KiB variable image contains zeros. Use fresh output names.
The [detached sparse disk](../devices/ata_stream/) has a 4 GiB
write budget. Keep the new OSAD and OSFC together after every save.

```sh
dd if=/dev/zero of="$D/vars.fd" bs=65536 count=1
"$RUN" --ram=1024 --piix-dma --boot=cd --progress=10000000 \
  --save-at=3750000000 --sparse=8,4096 --save-osad="$D/blank.osad" \
  --map-iso "$ISO" "$D/vars.fd" <"$D/display.rom" \
  >"$D/disk-menu.osfc" 2>"$D/disk-menu.log"
```

## Reference machine

For QEMU TCG, create a fresh raw disk and boot the same Disc 1.
Do not pass a host device or an existing disk. The installer
will replace the partition table on the guest's primary disk.

```sh
(set -C; : >"$D/qemu-fresh.raw") && truncate -s 8G "$D/qemu-fresh.raw" || exit 1
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 -nic none \
  -vga std -serial file:"$D/qdisk.serial" -nographic -boot order=d \
  -bios "$ROM" -cdrom "$ISO" -drive file="$D/qemu-fresh.raw",format=raw,if=ide,index=0 \
  -no-reboot -monitor stdio
```

Select Shell from the welcome dialog. Verify with `geom disk list`
that `ada0` is the new 8 GiB test disk and `cd0` is the 1.3 GB
release medium. Create `/tmp/p` inside the guest with `cat >/tmp/p`,
enter the following three lines, then press Ctrl+D on a fresh line.

```sh
PARTITIONS="ada0 { auto freebsd-ufs / }"
export BSDINSTALL_PKG_REPOS_DIR=/usr/freebsd-packages/repos/
export COMPONENTS=
```

Run `bsdinstall script /tmp/p`. FreeBSD 15.2 selects its minimal set,
kernel and pkg even with an empty COMPONENTS value. QEMU read the
local catalogue of 326 packages and selected 67 for installation.

QEMU 10.0.13 TCG reported installation complete and returned to the
shell. Run `sync` and `poweroff` in the guest and wait for QEMU to exit.
A cold boot with no CD, `-boot order=c` and `,snapshot=on` appended to
the drive argument reached the FreeBSD/amd64 login prompt on ttyv0.
To import the unmodified disk for a separate OsEmu test, run

```sh
omega build --build-dir build/osad tools/osad-raw/build.omg
build/osad/osad_raw --from-raw=4096 "$D/qemu-fresh.raw" "$D/qinstalled.osad"
"$RUN" --ram=1024 --piix-dma --progress=10000000 --save-at=4000000000 \
  --sparse=8,4096 --save-osad="$D/installed-boot.osad" \
  "$D/vars.fd" "$D/qinstalled.osad" <"$D/display.rom" \
  >"$D/installed-boot.osfc" 2>"$D/installed-boot.log"
```

The primary is the only boot device here. The reset runner accepts
`--boot` only when both a primary disk and an optical image are present.

## ATA probe

At 3,750,000,000 steps the Disc 1 welcome frame on OsEmu with
Silicon `3359b37` was byte-identical to the boot-only welcome frame.
SeaBIOS reported disk0. Inside the installer shell, however,
`geom disk list` only showed `cd0`. The command `dmesg | grep -i ata`
showed two failed SET_MULTI attempts, ATA command C6h with count
one, status 51h and error 04h. FreeBSD stopped probing the device.

After the [multiple mode change](../devices/ata/) in `6caa31a`,
resuming the failed guest and issuing `camcontrol rescan all`
discovered `ada0` on the primary channel. The console reported
`OsEmu PIO Disk 1.0`, UDMA/33 and 16,777,216 sectors of 512 bytes.
The rescan returned success on both buses. No media edits or guest
kernel changes were needed.

## Drive the installer from a checkpoint

The test used release Omega `67a11e155d7` with the PC from
OsEmu `6caa31a` and Silicon `e73bca5`. Build
[the keyboard tool](../tools/key-plan/) and keep the 1 GiB RAM
setting on every restore. The original run used the recovered
`disk-rescan` state above. Only proceed from a root shell on the
installer with the new 8 GiB disk confirmed as ada0.

For each input, use a new destination name. For example, the first
input opens `cat` inside the guest to write the installer preamble.

```sh
KEYS=build/key-plan/key_plan
PLAN=$("$KEYS" 15000000 200000 'cat >/tmp/p' --enter) || exit 1
"$RUN" --ram=1024 --load --save-at="$PLAN" \
  --load-osad="$D/disk-rescan.osad" --save-osad="$D/p0.osad" \
  --map-iso "$ISO" <"$D/disk-rescan.osfc" >"$D/p0.osfc" 2>"$D/p0.log"
```

Continue using the previous pair as input and the next as output.
For each row pass the literal text as one argument, preserving the
initial space in the second row. Use the same step count and delay
between key edges. Splitting the lines accommodates the 64-event
limit, including Shift presses.

| From | To | Text | Append `--enter` |
| --- | --- | --- | --- |
| p0 | p1 | `PARTITIONS="ada0 {` | No |
| p1 | p2 | ` auto freebsd-ufs / }"` | Yes |
| p2 | p3 | `export BSDINSTALL_` | No |
| p3 | p4 | `PKG_REPOS_DIR=` | No |
| p4 | p5 | `/usr/freebsd-packages/repos/` | Yes |
| p5 | p6 | `export COMPONENTS=` | Yes |

Inspect the guest screen and compare the three lines to the QEMU
plan. The next run sends Ctrl+D, then starts installation. This
partitions the disposable virtual disk.

```sh
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/p6.osad" \
  --map-iso "$ISO" <"$D/p6.osfc" >"$D/p6.ppm" 2>"$D/p6-frame.log"
# Expect status 1 with budget exhausted after the frame.
PLAN=$("$KEYS" 2000000000 200000 'bsdinstall script /tmp/p' --delay=5000000 --enter) || exit 1
CTRL_D='0:key:20:0:1,200000:key:35:0:1,400000:key:35:0:0,600000:key:20:0:0'
"$RUN" --ram=1024 --load --progress=10000000 \
  --save-at="2000000000,$CTRL_D,${PLAN#*,}" \
  --load-osad="$D/p6.osad" --save-osad="$D/install2b.osad" \
  --map-iso "$ISO" <"$D/p6.osfc" >"$D/install2b.osfc" 2>"$D/install2b.log"
```

At the first two-billion-step stop, OsEmu showed the same 326 packages
processed and the integrity check in progress. The partition table
and filesystem had been written, with 1,091 allocated 64 KiB pages
and zero PIIX DMA errors. The guest was still installing at this point.

### Diagnose a failed 128 KiB DMA write

On the rescan path, advancing another ten billion steps with
`6caa31a` produced five DMA errors and a UFS failure during
installation. To isolate the first error, replay from `install2b`
and save before it. Change to the runner built at `13df339`
for the second command. Keep the same Silicon and media.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=6900000000 \
  --load-osad="$D/install2b.osad" --save-osad="$D/pre-write.osad" \
  --map-iso "$ISO" <"$D/install2b.osfc" >"$D/pre-write.osfc" 2>"$D/pre-write.log"
"$UPDATED" --ram=1024 --load --progress=10000000 --save-at=500000000 \
  --load-osad="$D/pre-write.osad" --save-osad="$D/prd-test.osad" \
  --map-iso "$ISO" <"$D/pre-write.osfc" >"$D/prd-test.osfc" 2>"$D/prd-test.log"
```

All 690 progress records matched the original run. At step
12,945,000,000 there were no errors. A diagnostic build of the
old runner saved immediately after the first primary DMA error
at step 13,124,454,654. The table at physical address `033d5000`
still contained the two active entries below. Waiting for the
guest to report the problem loses this evidence to later reads.

| Buffer | Count and end marker | Length |
| --- | --- | ---: |
| `160f0000` | `00010000` | 65,536 |
| `16100000` | `80010000` | 65,536 |

The [corrected decoder](../devices/ide/) matched all 17 progress
samples before the failed write. At step 13,445,000,000 the guest
was extracting FreeBSD-rescue (26 of 67), with 5,050 allocated
pages and zero DMA errors. The failed run never exceeded 4,841 pages.

### Cold detection after the fix

A new boot with `6caa31a` and Silicon `e73bca5` showed
`Starting primary installer on ttyv0` at the same 3,750,000,000-step
stop. For this boot allow 50 million more steps before Right, then
choose Shell and type `geom disk list`. Use the original blank OSAD
and its matching OSFC, with no rescan. The guest detected both
`ada0` (8,589,934,592 bytes) and `cd0` (1,343,555,584 bytes).

```sh
PLAN=$("$KEYS" 120000000 200000 'geom disk list' --delay=85000000 --enter) || exit 1
MENU='50000000:key:116:1:1,54000000:key:116:1:0,58000000:key:90:0:1,62000000:key:90:0:0'
"$RUN" --ram=1024 --load --save-at="120000000,$MENU,${PLAN#*,}" \
  --load-osad="$D/blank.osad" --save-osad="$D/geom.osad" \
  --map-iso "$ISO" <"$D/disk-menu.osfc" >"$D/geom.osfc" 2>"$D/geom.log"
```

After verifying the disk in the frame, use the `geom` pair in
place of the earlier `disk-rescan` pair when preparing a new plan.

## Installed disk under OsEmu

OsEmu cold-booted the converted QEMU installation from the primary
disk alone. At four billion steps its console showed
`FreeBSD/amd64 (Amnesiac) (ttyv0)` and `login:`. The controller
reported no DMA errors. On this newly created, network-isolated
test VM, entering root opened the FreeBSD 15.2-RELEASE shell.
Configure credentials before connecting any such machine to a network.

```sh
PLAN=$("$KEYS" 90000000 500000 root --enter) || exit 1
"$RUN" --ram=1024 --load --save-at="$PLAN" \
  --load-osad="$D/installed-boot.osad" --save-osad="$D/firstlogin.osad" \
  <"$D/installed-boot.osfc" >"$D/firstlogin.osfc" 2>"$D/firstlogin.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/firstlogin.osad" \
  <"$D/firstlogin.osfc" >"$D/firstlogin.ppm" 2>"$D/firstlogin-frame.log"
```

After confirming the local prompt on this disposable disk, write a
marker, sync, and ask the guest to power off before exporting the disk.

```sh
PLAN=$("$KEYS" 85000000 250000 'echo 73192 >/root/proof;sync' --enter) || exit 1
"$RUN" --ram=1024 --load --save-at="$PLAN" \
  --load-osad="$D/firstlogin.osad" --save-osad="$D/marked.osad" \
  <"$D/firstlogin.osfc" >"$D/marked.osfc" 2>"$D/marked.log"
PLAN=$("$KEYS" 1200000000 250000 poweroff --enter) || exit 1
"$RUN" --ram=1024 --load --progress=10000000 --frame="$PLAN" \
  --load-osad="$D/marked.osad" --disk-out="$D/powered.osad" \
  <"$D/marked.osfc" >"$D/powered.ppm" 2>"$D/powered.log"
```

Require status zero and `ACPI power off`. A budget stop is insufficient.
This shutdown reported no DMA errors and the new OSAD occupied 391 MiB.
Start again from firmware without a CD, saved RAM or an OSFC input.

```sh
LOGIN=$("$KEYS" 4175000000 500000 root --delay=4000000000 --enter) || exit 1
READ=$("$KEYS" 4175000000 250000 'cat /root/proof' --delay=4090000000 --enter) || exit 1
"$RUN" --ram=1024 --piix-dma --progress=10000000 --save-at="$LOGIN,${READ#*,}" \
  --sparse=8,4096 --save-osad="$D/rebooted.osad" "$D/vars.fd" "$D/powered.osad" \
  <"$D/display.rom" >"$D/rebooted.osfc" 2>"$D/rebooted.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/rebooted.osad" \
  <"$D/rebooted.osfc" >"$D/rebooted.ppm" 2>"$D/rebooted-frame.log"
```

The power-cycle check passed with OsEmu `6caa31a` and Silicon
`e73bca5`. Firmware booted only the exported OSAD, FreeBSD logged
in on ttyv0 and the screen at 4,175,000,000 steps showed

```text
root@:~ # cat /root/proof
73192
root@:~ #
```

The boot reported zero DMA errors. This proves a file created inside
OsEmu survived a guest shutdown and a fresh boot on the same emulator.
The initial OS installation for this test was performed by QEMU TCG.

## Complete the installation inside OsEmu

Continue from the corrected `prd-test` checkpoint above using the
same runner (`13df339`, Silicon `e73bca5`). This run started with
the blank OsEmu disk, used `camcontrol rescan all` and changed runner
versions at checkpoint boundaries. It never used the QEMU installation.

```sh
"$UPDATED" --ram=1024 --load --progress=10000000 --save-at=12000000000 \
  --load-osad="$D/prd-test.osad" --save-osad="$D/installed.osad" \
  --map-iso "$ISO" <"$D/prd-test.osfc" >"$D/installed.osfc" 2>"$D/installed.log"
"$UPDATED" --ram=1024 --load --frame=1 --load-osad="$D/installed.osad" \
  --map-iso "$ISO" <"$D/installed.osfc" >"$D/installed.ppm" 2>"$D/installed-frame.log"
```

At 25,445,000,000 total steps the screen showed the config, entropy
and umount steps, `Installation Completed` and a shell prompt. The
controller reported 7,214 allocated pages and zero DMA errors.
Shut down the guest before exporting the primary disk.

```sh
PLAN=$("$KEYS" 1200000000 250000 'sync;poweroff' --enter) || exit 1
"$UPDATED" --ram=1024 --load --progress=10000000 --frame="$PLAN" \
  --load-osad="$D/installed.osad" --disk-out="$D/osinstalled.osad" \
  --map-iso "$ISO" <"$D/installed.osfc" >"$D/osinstalled.ppm" 2>"$D/osinstalled.log"
```

The runner returned status 0 with `ACPI power off` and zero DMA
errors. This run exported a 451 MiB OSAD with SHA-256
`3eaf348bd371bee2d36cda15f2706588fb811511559a7b2e7b12873ce75714ac`.
Boot it independently in each emulator with no CD or saved memory.

```sh
build/osad/osad_raw --to-raw "$D/osinstalled.osad" "$D/osinstalled.raw"
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 -nic none \
  -vga std -serial file:"$D/qown.serial" -nographic -boot order=c \
  -bios "$ROM" -drive file="$D/osinstalled.raw",format=raw,if=ide,index=0,snapshot=on \
  -no-reboot -monitor stdio
```

QEMU 10.0.13 TCG reported `FILE SYSTEM CLEAN` on ada0s1a.
The guest reached the ttyv0 login and accepted the local console
login on this disposable, network-isolated image. `uname -a`
reported FreeBSD 15.2-RELEASE, releng/15.2-n286809-188a89823921
GENERIC amd64. `df -h /` showed /dev/ada0s1a mounted at /, 7.7G
total, 441M used and 6.7G available. Shut down this snapshot with
`poweroff` in the guest.

For the separate OsEmu run, use the same unmodified OSAD as input.

```sh
LOGIN=$("$KEYS" 4400000000 500000 root --delay=4100000000 --enter) || exit 1
CMD=$("$KEYS" 4400000000 250000 'uname -a;df -h /' --delay=4220000000 --enter) || exit 1
"$UPDATED" --ram=1024 --piix-dma --progress=10000000 --save-at="$LOGIN,${CMD#*,}" \
  --sparse=8,4096 --save-osad="$D/ownboot.osad" "$D/vars.fd" "$D/osinstalled.osad" \
  <"$D/display.rom" >"$D/ownboot.osfc" 2>"$D/ownboot.log"
"$UPDATED" --ram=1024 --load --frame=1 --load-osad="$D/ownboot.osad" \
  <"$D/ownboot.osfc" >"$D/ownboot.ppm" 2>"$D/ownboot-frame.log"
```

At 4,400,000,000 steps OsEmu showed the local shell on ttyv0.
The release, build ID, architecture and root filesystem matched
the QEMU console above, including the 441M used and 6.7G available.
The controller reported zero DMA errors. The cold OsEmu run took
459.806 seconds including the scheduled login, commands and checkpoint
output on a shared host. This is a compatibility check. No equivalent
QEMU timing interval was measured.

## Fresh disk and compact keyboard replay

Boot Disc 1 with a fresh blank disk. This run used `13df339` with
Silicon `e73bca5` from the reset vector. The first checkpoint did
not use a disk rescan or the earlier recovery images.

```sh
CMD=$("$KEYS" 3870000000 200000 'geom disk list' --delay=3835000000 --enter) || exit 1
MENU='3800000000:key:116:1:1,3804000000:key:116:1:0,3808000000:key:90:0:1,3812000000:key:90:0:0'
"$UPDATED" --ram=1024 --piix-dma --boot=cd --progress=10000000 \
  --save-at="3870000000,$MENU,${CMD#*,}" --sparse=8,4096 \
  --save-osad="$D/fresh-geom.osad" --map-iso "$ISO" "$D/vars.fd" \
  <"$D/display.rom" >"$D/fresh-geom.osfc" 2>"$D/fresh-geom.log"
```

The disk and machine checkpoint matched the earlier two-stage
`geom` run byte for byte. Inspect the frame for the correct blank
ada0 and Disc 1 before preparing the destructive installer script.
Use this pair to repeat the seven 15-million-step inputs above,
keeping fresh output names. The final checkpoint was at step
3,975,000,000. To verify the same keyboard traffic without six
intermediate save/restore cycles, use the [compact format](../tools/key-plan/)
from `0112645` with a reset runner containing its timeline changes.

```sh
K=build/compact/key_plan
P0=$("$K" 105000000 200000 'cat >/tmp/p' --enter --compact) || exit 1
P1=$("$K" 105000000 200000 'PARTITIONS="ada0 {' --delay=15000000 --compact) || exit 1
P2=$("$K" 105000000 200000 ' auto freebsd-ufs / }"' --delay=30000000 --enter --compact) || exit 1
P3=$("$K" 105000000 200000 'export BSDINSTALL_' --delay=45000000 --compact) || exit 1
P4=$("$K" 105000000 200000 'PKG_REPOS_DIR=' --delay=60000000 --compact) || exit 1
P5=$("$K" 105000000 200000 '/usr/freebsd-packages/repos/' --delay=75000000 --enter --compact) || exit 1
P6=$("$K" 105000000 200000 'export COMPONENTS=' --delay=90000000 --enter --compact) || exit 1
PLAN="$P0,${P1#*,},${P2#*,},${P3#*,},${P4#*,},${P5#*,},${P6#*,}"
"$COMPACT" --ram=1024 --load --save-at="$PLAN" --map-iso "$ISO" \
  --load-osad="$D/fresh-geom.osad" --save-osad="$D/compact-p6.osad" \
  <"$D/fresh-geom.osfc" >"$D/compact-p6.osfc" 2>"$D/compact-p6.log"
cmp "$D/fresh-p6.osfc" "$D/compact-p6.osfc"
cmp "$D/fresh-p6.osad" "$D/compact-p6.osad"
```

The 1,284-byte plan matched both outputs with the timeline change
isolated on the same CPU and device revisions. In both runs the guest
was still reading the installer preamble. Ctrl+D and the installation
command are separate inputs.

## Repeat the installation without recovery

Continue the verified seven-input `fresh-p6` pair above with the same
`13df339` runner and Silicon `e73bca5`. The `combined-p6` replay with
`0112645` and Silicon `fdf99e2` also matched both files, but was not
used in this installation.

```sh
PLAN=$("$KEYS" 15500000000 200000 'bsdinstall script /tmp/p' --delay=5000000 --enter) || exit 1
CTRL_D='0:key:20:0:1,200000:key:35:0:1,400000:key:35:0:0,600000:key:20:0:0'
"$UPDATED" --ram=1024 --load --progress=10000000 \
  --save-at="15500000000,$CTRL_D,${PLAN#*,}" \
  --load-osad="$D/fresh-p6.osad" --save-osad="$D/fresh-installed.osad" \
  --map-iso "$ISO" <"$D/fresh-p6.osfc" >"$D/fresh-installed.osfc" 2>"$D/fresh-installed.log"
"$UPDATED" --ram=1024 --load --frame=1 --load-osad="$D/fresh-installed.osad" \
  --map-iso "$ISO" <"$D/fresh-installed.osfc" >"$D/fresh-installed.ppm" 2>"$D/fresh-installed-frame.log"
```

At step 19,475,000,000 the guest had completed config, entropy and
umount, printed `Installation Completed` and returned to the shell.
The run from the script preamble through checkpoint output took
1,216.249 seconds on the shared host. The controller reported 7,214
allocated pages, `0x06c0b7b8` DMA bytes read, `0x3b414000` written and
zero errors. The progress interval was ten million steps. The final
step count includes time idle at the shell.

```sh
PLAN=$("$KEYS" 1200000000 250000 'sync;poweroff' --enter) || exit 1
"$UPDATED" --ram=1024 --load --progress=10000000 --frame="$PLAN" \
  --load-osad="$D/fresh-installed.osad" --disk-out="$D/fresh-export.osad" \
  --map-iso "$ISO" <"$D/fresh-installed.osfc" >"$D/fresh-export.ppm" 2>"$D/fresh-export.log"
cmp "$D/fresh-installed.osad" "$D/fresh-export.osad"
```

The shutdown returned status 0 with `ACPI power off` and zero DMA
errors. The 451 MiB export matched the checkpoint disk. Its SHA-256
was `1252e01708e2f37adaeef716635e68f32fb05f083008463984586cdb6df3c5d9`.
This compares the disk before and after shutdown in a single run.
Independent installations produced different disk hashes.

Use the same 4,400,000,000-step login and command schedule as for
`ownboot`. Substitute `fresh-export.osad` for `osinstalled.osad` and
`fresh-login` for `ownboot`. The cold run had no optical media or
input RAM checkpoint. The prompt on ttyv0 accepted root and the two
commands. FreeBSD 15.2-RELEASE GENERIC amd64 reported `/dev/ada0s1a`
mounted at /, 7.7G total, 441M used and 6.7G available. The controller
reported zero DMA errors. This completes a repeat from blank disk
to installed login on a single revision.

## Two-core reference for the new export

Boot a temporary snapshot with a legacy VirtIO Ethernet card and
no network backend. The QEMU warning about the NIC having no peer
is expected.

```sh
build/osad/osad_raw --to-raw "$D/fresh-export.osad" "$D/fresh.raw"
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 \
  -smp 2,sockets=1,cores=2,threads=1 -nic none \
  -device virtio-net-pci,disable-modern=on,addr=4,mac=02:00:00:00:00:01 \
  -vga std -serial file:"$D/qdual.serial" -display none -boot order=c \
  -bios "$ROM" -drive file="$D/fresh.raw",format=raw,if=ide,index=0,snapshot=on \
  -no-reboot -monitor stdio
```

Use the monitor to send Enter at the loader, log in as root and run
`sysctl hw.ncpu` and `ifconfig vtnet0`. QEMU 10.0.13 TCG showed a
clean root filesystem, two CPUs, and active vtnet0 with the expected
MAC and MTU 1500. No packet transfer was tested in this reference.

## Exercise the installed system with two CPUs and Ethernet

Use the same firmware and exported UFS disk as the preceding reference.
The [bootstrap scheduler](smp.md#check-seabios-spin-lock-progress) must
allow the secondary CPU to acquire the firmware lock. Use fresh output
names. There is no CD or external network.

```sh
"$RUN" --ram=1024 --piix-dma --net --smp=2 --progress=10000000 \
  --save-at=5200000000 --sparse=8,4096 --save-osad="$D/pause-net.osad" \
  "$D/vars.fd" "$D/fresh-export.osad" <"$D/display.rom" \
  >"$D/pause-net.osfc" 2>"$D/pause-net.log"
KEYS=build/compact/key_plan
A=$("$KEYS" 700000000 500000 root --compact --delay=0 --enter) || exit 1
B=$("$KEYS" 700000000 500000 'sysctl hw.ncpu; ifconfig vtnet0' --compact --delay=145000000 --enter) || exit 1
C=$("$KEYS" 700000000 500000 'ifconfig vtnet0 inet 192.0.2.2/24 up; ping -c 2 192.0.2.1' --compact --delay=300000000 --enter) || exit 1
PLAN="$A,${B#*,},${C#*,}"
"$RUN" --ram=1024 --load --progress=10000000 --save-at="$PLAN" \
  --load-osad="$D/pause-net.osad" --save-osad="$D/nic.osad" \
  <"$D/pause-net.osfc" >"$D/nic.osfc" 2>"$D/nic.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/nic.osad" \
  <"$D/nic.osfc" >"$D/nic.ppm" 2>"$D/nic-frame.log"
```

The initial save reached the ttyv0 login prompt. FreeBSD had
started AP1 at physical address `0x9e000` and brought both CPUs
into long mode. The restored session printed `hw.ncpu: 2`, active
vtnet0 with MAC `02:00:00:00:00:01` and MTU 1500, matching the
TCG reference. Both 56-byte ICMP payloads returned from the
[isolated peer](net.md), with zero packet loss. The device reported
four transmitted frames, three received and zero misses. PIIX
reported zero DMA errors. This tests local traffic only.

Repeat the same schedule with a cut after the device received two
frames. At the cut the guest console had echoed the command and
the device had transmitted three frames. Resume for the remaining
320 million steps with no new input.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at="380000000,${PLAN#*,}" \
  --load-osad="$D/pause-net.osad" --save-osad="$D/nic-mid.osad" \
  <"$D/pause-net.osfc" >"$D/nic-mid.osfc" 2>"$D/nic-mid.log"
"$RUN" --ram=1024 --load --progress=10000000 --save-at=320000000 \
  --load-osad="$D/nic-mid.osad" --save-osad="$D/nic-end.osad" \
  <"$D/nic-mid.osfc" >"$D/nic-end.osfc" 2>"$D/nic-end.log"
cmp "$D/nic.osfc" "$D/nic-end.osfc"
cmp "$D/nic.osad" "$D/nic-end.osad"
```

Both comparisons passed at step 5,900,000,000 on the scheduler
prototype. The SHA-256 values for this run were
`877dffb3ea14ddbdea8abd2b2971996d6370a8b8fca7148c349cd6380fd2c125`
for OSFC and
`86875626757db07f9980dc75350c333f9b42a5fa86ffacf7ce69d7c83f3ffc04`
for OSAD. Use the same source disk for both runs. Fresh installations
can have different filesystem contents.

An uninterrupted cold boot on OsEmu `25ff96d` with Silicon `1f8a000`
produced exactly the same OSFC and OSAD. To reproduce it, schedule
all three keyboard sequences relative to reset.

```sh
A=$("$KEYS" 5900000000 500000 root --compact --delay=5200000000 --enter) || exit 1
B=$("$KEYS" 5900000000 500000 'sysctl hw.ncpu; ifconfig vtnet0' --compact --delay=5345000000 --enter) || exit 1
C=$("$KEYS" 5900000000 500000 'ifconfig vtnet0 inet 192.0.2.2/24 up; ping -c 2 192.0.2.1' --compact --delay=5500000000 --enter) || exit 1
"$RUN" --ram=1024 --piix-dma --net --smp=2 --progress=10000000 \
  --save-at="$A,${B#*,},${C#*,}" --sparse=8,4096 --save-osad="$D/joint-net.osad" \
  "$D/vars.fd" "$D/fresh-export.osad" <"$D/display.rom" \
  >"$D/joint-net.osfc" 2>"$D/joint-net.log"
cmp "$D/joint-net.osfc" "$D/nic-end.osfc"
cmp "$D/joint-net.osad" "$D/nic-end.osad"
```

### Replay full MTU traffic

Resume `nic` at cumulative step 5,900,000,000 on the same isolated
network with two CPUs. Exercise 256 ICMP requests at 10 ms intervals.
Each carries 1,472 bytes plus 8 bytes of ICMP and 20 bytes of IPv4,
filling the 1,500 byte MTU without fragmentation. Keep the first
120 million steps as a separate checkpoint in the second run.

```sh
PLAN=$("$KEYS" 420000000 500000 'ping -q -c 256 -i 0.01 -s 1472 192.0.2.1' --compact --enter) || exit 1
"$RUN" --ram=1024 --load --progress=10000000 --save-at="$PLAN" \
  --load-osad="$D/nic.osad" --save-osad="$D/echo-full.osad" \
  <"$D/nic.osfc" >"$D/echo-full.osfc" 2>"$D/echo-full.log"
"$RUN" --ram=1024 --load --progress=10000000 --save-at="120000000,${PLAN#*,}" \
  --load-osad="$D/nic.osad" --save-osad="$D/echo-mid.osad" \
  <"$D/nic.osfc" >"$D/echo-mid.osfc" 2>"$D/echo-mid.log"
"$RUN" --ram=1024 --load --progress=10000000 --save-at=300000000 \
  --load-osad="$D/echo-mid.osad" --save-osad="$D/echo-end.osad" \
  <"$D/echo-mid.osfc" >"$D/echo-end.osfc" 2>"$D/echo-end.log"
cmp "$D/echo-full.osfc" "$D/echo-end.osfc"
cmp "$D/echo-full.osad" "$D/echo-end.osad"
cmp <(grep -E '^(progress|AP1 steps)' "$D/echo-full.log") \
    <(grep -hE '^(progress|AP1 steps)' "$D/echo-mid.log" "$D/echo-end.log")
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/echo-full.osad" \
  <"$D/echo-full.osfc" >"$D/echo-full.ppm" 2>"$D/echo-full-frame.log" || test "$?" = 1
```

On OsEmu d4662b5 and Silicon 24deb1d, device totals progressed
from 4 TX / 3 RX to 88 / 87 at the cut and 260 / 259 at the end,
with no missed frames or PIIX errors. FreeBSD reported 256 transmitted,
256 received and 0.0% loss. Its mean guest round trip was 0.341 ms.
This measures the local peer only. All 42 samples for both CPUs and
both final files matched at step 6,320,000,000. For this source disk
the OSFC SHA-256 was
`d9eb5360619554dafb83875d6a7c214863b40ecaf03bd0728e031a01b13f5399`
and the OSAD SHA-256 was
`1ddb5fdf624435777135bdaf033be4bb40b83ecf37ed2c62661c6f5281589025`.

### Send a full UDP datagram

With the same two-CPU installation, restore `echo-full` from the
previous run. Exercise [UDP echo](net.md#check-udp-payload-delivery)
with the guest's own netcat and POSIX checksum utilities.

```sh
PLAN=$("$KEYS" 340000000 500000 'head -c 1472 /dev/zero | nc -u -w 1 192.0.2.1 7 | cksum' --compact --enter) || exit 1
"$RUN" --ram=1024 --load --progress=10000000 --save-at="$PLAN" \
  --load-osad="$D/echo-full.osad" --save-osad="$D/udp.osad" \
  <"$D/echo-full.osfc" >"$D/udp.osfc" 2>"$D/udp.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/udp.osad" \
  <"$D/udp.osfc" >"$D/udp.ppm" 2>"$D/udp-frame.log" || test "$?" = 1
```

Before UDP echo, the command returned `4294967295 0` and the device
reported 261 TX and 259 RX. With UDP echo it returned `737157184 1472`,
matching `head -c 1472 /dev/zero | cksum` on the host. The device
reported 261 TX, 260 RX and zero missed frames. Both runs reached
6,660,000,000 steps with zero PIIX DMA errors. The only network
endpoint was the in-memory peer. This test covers a single datagram.

### Replay a sequence through UDP echo

Restore the same `echo-full` checkpoint as the single datagram test.
FreeBSD writes the numbers 1 through 64, each followed by a newline.
One netcat process reads the pipe. The pipe can combine writes, so
check the received byte stream independently of the frame count.
Use Bash for the comparison below. Set `RUN` to the reset runner with
Silicon 24deb1d and `NEXT` to the one with Silicon 4dfced1. Both
use the PC devices from OsEmu e29ec60.

```sh
set -e
PLAN=$("$KEYS" 750000000 500000 'for i in $(jot 64); do echo $i; sleep .01; done | nc -u -w 1 192.0.2.1 7 | cksum' --compact --enter)
"$RUN" --ram=1024 --load --progress=10000000 --save-at="$PLAN" \
  --load-osad="$D/echo-full.osad" --save-osad="$D/udp-series.osad" \
  <"$D/echo-full.osfc" >"$D/udp-series.osfc" 2>"$D/udp-series.log"
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/udp-series.osad" \
  <"$D/udp-series.osfc" >"$D/udp-series.ppm" 2>"$D/udp-series-frame.log" || test "$?" = 1
seq 1 64 | cksum
"$NEXT" --ram=1024 --load --progress=10000000 --save-at="200000000,${PLAN#*,}" \
  --load-osad="$D/echo-full.osad" --save-osad="$D/udp-cut.osad" \
  <"$D/echo-full.osfc" >"$D/udp-cut.osfc" 2>"$D/udp-cut.log"
"$NEXT" --ram=1024 --load --progress=10000000 --save-at=550000000 \
  --load-osad="$D/udp-cut.osad" --save-osad="$D/udp-replay.osad" \
  <"$D/udp-cut.osfc" >"$D/udp-replay.osfc" 2>"$D/udp-replay.log"
cmp "$D"/udp-{series,replay}.osfc
cmp "$D"/udp-{series,replay}.osad
cmp <(grep -E '^(progress|AP1 steps)' "$D/udp-series.log") \
    <(grep -hE '^(progress|AP1 steps)' "$D"/udp-{cut,replay}.log)
```

FreeBSD and the host both reported `4034460882 183`. From a starting
260 TX and 259 RX, VirtIO reached 293 / 292 at the cut and 323 / 322
at the end. No frames were missed. The peer is local and in memory.
The split run on Silicon 4dfced1 reproduced all 75 paired CPU
samples, the full machine image and the sparse disk from the
uninterrupted 24deb1d run. At step 7,070,000,000 both builds reported
zero PIIX errors. The final SHA-256 values were
`b33d1373c8eb5ffd7357bd674ab5971121ab99c696705c72d6296691e21aa98d`
for OSFC and
`0dfad796f376771c7f4ea8ca62e136ae988d0de562ec2bf7e79c414c079aa8db`
for OSAD.

### Burst traffic and guest delivery

Tested with OsEmu 8cb6613 and Silicon 96d8c0f.

Use the same two-CPU `echo-full` checkpoint and isolated peer as above.
Compare two runs of 512 full-MTU pings. The first preloads all packets
before reading replies. The second requests 1 ms between sends. Use
the default reset build for `RUN` and [the profiled reset build](../tools/read-profile/README.md#compile-straight-line-spans)
for `NEXT`. A build with a different profile must be able to continue
the same execution. Use Bash and the same compact keyboard planner.

```bash
set -eu
resume_net() {
    "$1" --ram=1024 --load --progress=10000000 --save-at="$4" \
      --load-osad="$D/$2.osad" --save-osad="$D/$3.osad" \
      <"$D/$2.osfc" >"$D/$3.osfc" 2>"$D/$3.log"
}
burst=$("$KEYS" 350000000 500000 'ping -q -l 512 -c 512 -s 1472 -t 4 192.0.2.1' --compact --enter)
paced=$("$KEYS" 350000000 400000 'ping -q -c 512 -s 1472 -i 0.001 -t 4 192.0.2.1' --compact --enter)
resume_net "$RUN" echo-full burst "$burst"
resume_net "$RUN" echo-full paced "$paced"
stats=$("$KEYS" 240000000 400000 'netstat -s -p icmp; netstat -I vtnet0 -b; ping -h' --compact --enter)
resume_net "$RUN" burst icmpstats "$stats"
for name in burst paced icmpstats; do
    "$RUN" --ram=1024 --load --frame=1 --load-osad="$D/$name.osad" \
      <"$D/$name.osfc" >"$D/$name.ppm" 2>"$D/$name-frame.log" || test "$?" = 1
done

resume_net "$NEXT" echo-full burst-cut "50000000,${burst#*,}"
resume_net "$NEXT" burst-cut burst-in 10000000
resume_net "$NEXT" burst-in burst-replay 290000000
cmp "$D"/burst{,-replay}.osfc
cmp "$D"/burst{,-replay}.osad
cmp <(grep -E '^(progress|AP1 steps)' "$D/burst.log") \
    <(grep -hE '^(progress|AP1 steps)' "$D"/burst-{cut,in,replay}.log)
```

| Send mode | Guest ping replies | VirtIO TX / RX at finish | Missed |
| --- | ---: | ---: | ---: |
| Preload 512 | 42 / 512 | 772 / 771 | 0 |
| Paced | 512 / 512 | 772 / 771 | 0 |

In the preload run FreeBSD counted 770 ICMP echo replies, exactly
the 258 earlier replies plus all 512 new ones. The interface reported
771 input packets, zero input errors and zero input drops. The loss
seen by ping occurs after ICMP accounting. These observations do not
identify the specific socket or application limit. Use a paced control
and check both guest and device counters before attributing packet
loss to VirtIO. A burst larger than the 128-descriptor queue does not
prove the ring filled.

At 50 million steps the device still reported 260 TX and 259 RX.
At 60 million it reported 691 TX and 690 RX, with 431 of the new
replies delivered. Restoring there reproduced all 35 paired CPU
samples and both complete images at cumulative step 6,670,000,000.
The uninterrupted and restored runs had zero PIIX DMA errors.
The final SHA-256 values were
`deedda603a11724b095bcf825033da4b60aaa9216213fd52a901bce3b9be8453`
for OSFC and
`c3f5b88c2b6afe5e247da52171c9f7dd794d5da82a7fcc8539291614918a95e5`
for OSAD.

### Link-local IPv6

Start again at `echo-full` with the two CPUs, VirtIO and the Bash
`resume_net` helper above. FreeBSD starts with `IFDISABLED` on this
interface. Clear it and allow duplicate address detection to finish.
FreeBSD's [ping(8)](https://github.com/freebsd/freebsd-src/blob/releng/15.2/sbin/ping/ping.8)
normally asks for fragmentation above the IPv6 minimum MTU. Use
`-u` for unfragmented unicast at the Ethernet MTU. The isolated
peer ignores fragments.

```bash
plan=$("$KEYS" 700000000 400000 'ifconfig vtnet0 inet6 -ifdisabled;sleep 2;ping6 -q -u -c 256 -i 0.01 -s 1452 -t 6 fe80::1%vtnet0;ndp -an' --compact --enter)
resume_net "$RUN" echo-full full "$plan"
resume_net "$RUN" echo-full cut "370000000,${plan#*,}"
resume_net "$RUN" cut replay 330000000
cmp "$D"/{full,replay}.osfc
cmp "$D"/{full,replay}.osad
cmp <(grep -E '^(progress|AP1 steps)' "$D/full.log") \
    <(grep -hE '^(progress|AP1 steps)' "$D"/{cut,replay}.log)
"$RUN" --ram=1024 --load --frame=1 --load-osad="$D/full.osad" \
    <"$D/full.osfc" >"$D/full.ppm" 2>"$D/full-frame.log" || test "$?" = 1
```

With Silicon 738fc28 FreeBSD assigned itself `fe80::ff:fe00:1%vtnet0`
and learned `02:00:00:00:00:02` for `fe80::1`. It received 256 of
256 replies with 1,452 data bytes. A separate run with 1,232 bytes
and no `-u` also received all 256. Each run advanced from 260 TX
and 259 RX to 520 TX and 516 RX with zero misses. The additional
257 received packets include a neighbor advertisement.

The cut at 370 million steps showed 399 TX and 395 RX. All 70 paired
CPU samples and both files matched at cumulative step 7,020,000,000.
The final SHA-256 values were
`dc38248b1b113417624aca8beca4df7c9bb447678cdb143920081153868934fb`
for OSFC and
`ca06dd872cb4c708d07865bacf5defa8583011b25789c7391e96998e6e74c709`
for OSAD.

### UDP over link-local IPv6

Restore `full` from the preceding test, with its existing neighbor
entry. Use the same `resume_net` helper and a reset runner with
IPv6 UDP echo. Run a stream and a separate full-MTU datagram.

```bash
plan=$("$KEYS" 750000000 400000 'for i in $(jot 64); do echo $i; sleep .01; done | nc -6 -u -w 1 fe80::1%vtnet0 7 | cksum' --compact --enter)
resume_net "$RUN" full series "$plan"
resume_net "$RUN" full cut6 "200000000,${plan#*,}"
resume_net "$RUN" cut6 replay6 550000000
cmp "$D"/{series,replay6}.osfc
cmp "$D"/{series,replay6}.osad
cmp <(grep -E '^(progress|AP1 steps)' "$D/series.log") \
    <(grep -hE '^(progress|AP1 steps)' "$D"/{cut6,replay6}.log)
mtu=$("$KEYS" 340000000 400000 'head -c 1452 /dev/zero | nc -6 -u -w 1 fe80::1%vtnet0 7 | cksum' --compact --enter)
resume_net "$RUN" full mtu "$mtu"
for name in series replay6 mtu; do
    "$RUN" --ram=1024 --load --frame=1 --load-osad="$D/$name.osad" \
      <"$D/$name.osfc" >"$D/$name.ppm" 2>"$D/$name-frame.log" || test "$?" = 1
done
cmp "$D"/{series,replay6}.ppm
seq 1 64 | cksum
head -c 1452 /dev/zero | cksum
```

With Silicon da2e86d, the guest and host both printed
`4034460882 183` for the stream and `2239305937 1452` for the
single datagram. The 64 lines went through one pipe to nc.
VirtIO recorded 63 additional transmissions and replies, with 37
at the cut. The single datagram added one transmission and one reply.
Both runs reported zero missed frames and zero PIIX errors.

All 75 paired CPU samples, the final screen, the full machine
and the disk matched across the stream restore at cumulative step
7,770,000,000. The SHA-256 values were
`12b83d85961f52ae974170c77f883c5cf750986a2c26239bcb408a219c471b24`
for OSFC and
`84a1329c60b67adad8f7f6ec94d5308ab96637b2e2d66c2d49f582ec81d0e4fe`
for OSAD.

### Concurrent IPv4 and IPv6 at full MTU

Restore the same `full` checkpoint with two CPUs. Use the runner
from d59820a as `RUN` and a reset runner offering VirtIO transmit
checksum completion as `NEXT`. Both used Silicon da2e86d. The
checkpoint predates CSUM negotiation, so the guest continues to
supply complete checksums. This exercises compatibility across a
device change. Use a fresh boot to test the new feature.

```bash
plan=$("$KEYS" 1200000000 400000 'ping -q -c 1024 -s 1472 -i .002 -t 12 192.0.2.1 & ping6 -q -u -c 1024 -s 1452 -i .002 -t 12 fe80::1%vtnet0;wait;netstat -I vtnet0 -b' --compact --enter)
resume_net "$RUN" full dual "$plan"
resume_net "$RUN" full dual-cut "230000000,${plan#*,}"
resume_net "$NEXT" dual-cut dual-replay 970000000
cmp "$D"/dual{,-replay}.osfc
cmp "$D"/dual{,-replay}.osad
cmp <(grep -E '^(progress|AP1 steps)' "$D/dual.log") \
    <(grep -hE '^(progress|AP1 steps)' "$D"/dual-{cut,replay}.log)
```

Capture both final frames as above. Each ping process received
1,024 of 1,024 replies. The interface reported 2,564 input packets,
zero input errors and zero drops. At the cut VirtIO reported
1,662 TX and 1,658 RX, an increase of 1,142 in each direction.
Final counts were 2,568 TX, 2,564 RX and zero missed frames.
The final screens, 120 paired CPU samples and both complete files
matched at step 8,220,000,000. The SHA-256 values were
`ffa40e6e3619b450fe98521d50d397272c5c712d70ff2552ea07f25a5ad75699`
for OSFC and
`5ee411188a9311712648c7d77242da3e44de70b75cf6d912b3d390a5dde8f144`
for OSAD.

### Verify VirtIO transmit checksums

Repeat the uninterrupted two-CPU cold boot with the three keyboard
sequences through step 5,900,000,000. Use the reset runner offering
`VIRTIO_NET_F_CSUM` throughout. Save as `new` instead of `joint-net`.
FreeBSD listed both TXCSUM and TXCSUM_IPV6 in the active interface
options and received both IPv4 ping replies. Guest RAM and instruction
counts can change when a driver negotiates new capabilities.

Send two datagrams with 1,500-byte IP packets and read the guest
driver counters. Repeat the same input with two intermediate saves.
Use `resume_net` and the frame capture procedure above.

```bash
plan=$("$KEYS" 930000000 400000 'ifconfig vtnet0 inet6 -ifdisabled;sleep 2;head -c 1472 /dev/zero|nc -u -w 1 192.0.2.1 7|cksum;head -c 1452 /dev/zero|nc -6 -u -w 1 fe80::1%vtnet0 7|cksum;sysctl dev.vtnet.0|grep csum' --compact --enter)
resume_net "$RUN" new csum "$plan"
resume_net "$RUN" new between "320000000,${plan#*,}"
resume_net "$RUN" between during 90000000
resume_net "$RUN" during end 520000000
cmp "$D"/{csum,end}.osfc
cmp "$D"/{csum,end}.osad
cmp <(grep -E '^(progress|AP1 steps)' "$D/csum.log") \
    <(grep -hE '^(progress|AP1 steps)' "$D"/{between,during,end}.log)
head -c 1472 /dev/zero | cksum
head -c 1452 /dev/zero | cksum
```

With Silicon da2e86d both the guest and host printed `737157184 1472`
and `2239305937 1452`. FreeBSD reported 2 in both
`dev.vtnet.0.txq0.csum` and `dev.vtnet.0.tx_csum_offloaded`.
The transmit protocol mismatch and unknown EtherType counters were
zero. VirtIO reported 6 TX and 3 RX at the first cut, 7 TX and 4 RX
at the second, and 10 TX and 6 RX at the end. No frames were missed.

All 93 paired CPU samples, the final display and both files matched
at step 6,830,000,000. SHA-256 values were
`b6e1eaa20cc2978b0ce690926788593052edaebe42ff8832b32e7b5e69e7f964`
for OSFC and
`28fe678b8174f59d9bc229ead8e3ca399c678b4d2aad64cbbc167767160f3059`
for OSAD.

### Verify VirtIO ring events on both CPUs

Use the [same cold boot](#verify-virtio-transmit-checksums) through
step 5,900,000,000 with the event-capable adapter and Silicon
9ceb192. Keep the output name `joint-net` for this run. FreeBSD
15.2 returned both initial pings. The isolated adapter counted
four transmitted and three received frames. The little-endian
feature word was `0x20010021` at offset 8 of the
[network record](../machines/pc/net_state.omg), confirming
negotiation of EVENT_IDX along with CSUM, MAC and STATUS.

Use the Bash `resume_net` helper above. Enable IPv6, wait for
duplicate address detection, then run concurrent IPv4 and IPv6
echo traffic at the Ethernet MTU. Use new filenames in a private directory.

```bash
plan=$("$KEYS" 1700000000 400000 'ifconfig vtnet0 inet6 -ifdisabled;sleep 2;ping -q -c 1024 -s 1472 -i .002 -t 12 192.0.2.1 & ping6 -q -u -c 1024 -s 1452 -i .002 -t 12 fe80::1%vtnet0;wait;netstat -I vtnet0 -b' --compact --enter)
resume_net "$RUN" joint-net burst "$plan"
resume_net "$RUN" joint-net cut "480000000,${plan#*,}"
resume_net "$RUN" cut replay 1220000000
cmp "$D"/{burst,replay}.osfc
cmp "$D"/{burst,replay}.osad
cmp <(grep -E '^(progress|AP1 steps)' "$D/burst.log") <(grep -hE '^(progress|AP1 steps)' "$D"/{cut,replay}.log)
sha256sum "$D"/burst.{osfc,osad}
```

The cut at 6,380,000,000 steps landed inside the burst. The adapter
had completed 1,815 TX and 1,811 RX entries. Both guest ping
processes reported 1,024 transmitted, 1,024 received and 0.0% loss.
At step 7,600,000,000 the totals were 2,056 TX, 2,052 RX and zero
missed frames. All 170 pairs of CPU samples matched. The complete
OSFC and OSAD images matched with SHA-256 values
`8aadf9878f2a59076ff9c18b2cb4b3afd1d92fe894967154c930ca6f6eebbd92`
and
`d2c996e9e01947bf0ba99ad3547ed30cf9fc880fb748fbd544afbd1b65a418e2`.
