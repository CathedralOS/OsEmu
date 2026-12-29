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
