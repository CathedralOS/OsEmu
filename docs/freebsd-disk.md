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
