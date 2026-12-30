# Drive a stock installer menu under OVMF

Use the [unmodified Ubuntu Server 24.04.4 amd64 ISO](ubuntu-iso.md)
and the [Homebrew QEMU 11.0.2 firmware pair](reset-frame.md). This
exercise boots the PC from reset, changes the GRUB selection with
PS/2 keys and compares the resulting machine state across runners.
It stops in GRUB before changing the guest disk.

## Save the menu

Run from the repository root. Reserve space for private copies of the
ISO, guest RAM and the [sparse disk](../devices/ata_stream/). Here the
guest sees 64 GiB of storage with a 1 GiB write budget. Keep the ISO
unchanged and the checkpoints private.

For a longer installation, size the write budget for the installed
system. To keep disk pages outside the 8 GiB checkpoint limit, add
[`--save-osad=NEW.osad`](../devices/ata_stream/#save-a-sparse-disk-beside-a-checkpoint)
after `--sparse` and provide the matching `--load-osad` on each restore.
The examples below use the default packed format.

```
omega build --build-dir build/reset apps/reset/build.omg
omega build --build-dir build/desktop apps/desktop/build.omg
FW=/opt/homebrew/share/qemu
CODE="$FW/edk2-x86_64-code.fd"
VARS="$FW/edk2-i386-vars.fd"
ISO=build/ubuntu/ubuntu-24.04.4-live-server-amd64.iso
build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --ahci-cd-msi \
  --boot=cd-once --rtc=2026-12-29 --save-at=8700000000 --sparse=64,1024 \
  --cdrom "$ISO" "$VARS" < "$CODE" > build/menu.osfc 2> build/menu.log
```

Check for status 0 before resuming. The firmware loaded the SATA
CD on port 1. The reference run reached GNU GRUB 2.12 with **Try or
Install Ubuntu Server** selected and 12 seconds left. Steps depend on
the firmware, media, clock and emulator build. If the menu has not
appeared, advance a trusted checkpoint with `--ram=4096 --load
--save-at=STEPS --cdrom "$ISO"` using a new output path. All times
below start at the saved step.

Open the [desktop](../apps/desktop/) for live interaction or use the
frame tests below. With `--save`, close the window to save a new state.

```
build/desktop/osemu_desktop --save build/menu.osfc "$ISO" > build/interactive.osfc
```

## Check the guest screen

The first command advances one step to capture the menu. The second
presses and releases Down, set 2 scan code 114 with the extended flag.
The highlight moves to **Ubuntu Server with the HWE kernel** and the
countdown disappears.

```
build/reset/osemu_reset --ram=4096 --load --frame=1 --cdrom "$ISO" \
  < build/menu.osfc > build/menu.ppm 2> build/menu-frame.log
build/reset/osemu_reset --ram=4096 --load \
  '--frame=100000000,10000000:key:114:1:1,14000000:key:114:1:0' --cdrom "$ISO" \
  < build/menu.osfc > build/down.ppm 2> build/down.log
```

These [frame runs](reset-frame.md) return 1 with `budget exhausted`.
Check the stop reason in each log. Replacing the ISO with the Alpine
virt image on resume returned 2 and wrote no picture.

## Record, replay and compare the editor state

Add a press and release of **e** to the Down sequence. Use a new
journal path. The desktop needs a graphical host session even with a
hidden window.

```
PLAN='200000000,10000000:key:114:1:1,14000000:key:114:1:0,110000000:key:36:0:1,114000000:key:36:0:0'
build/desktop/osemu_desktop --hidden --save --schedule="$PLAN" \
  --record=build/hwe.osin build/menu.osfc "$ISO" > build/editor.osfc
build/desktop/osemu_desktop --hidden --save --replay=build/hwe.osin \
  build/menu.osfc "$ISO" > build/playback.osfc
build/reset/osemu_reset --ram=4096 --load --save-at="$PLAN" \
  --cdrom "$ISO" < build/menu.osfc > build/scheduled.osfc 2> build/scheduled.log
cmp build/editor.osfc build/playback.osfc
cmp build/editor.osfc build/scheduled.osfc
build/reset/osemu_reset --ram=4096 --load --frame=1 --cdrom "$ISO" \
  < build/editor.osfc > build/editor.ppm 2> build/editor.log
```

The guest editor displayed `/casper/hwe-vmlinuz` and `/casper/hwe-initrd`.
The journal held four events in 184 bytes. All three 56,684,664-byte
checkpoints at step 8,900,000,000 matched exactly on macOS arm64.
Each 1280 × 800 P6 picture was 3,072,016 bytes.

| Picture | SHA-256 of PPM |
| --- | --- |
| Initial menu | `496a47d41566b9f356c1a082f0f84d881b075c874e05ad6231c6b5d007d28b0a` |
| After Down | `b31951ec039c20cfcf2fe8db553da83fd0117fe17efbc3533c6bf119d77c1b38` |
| HWE editor | `b26a90e0b8116a55e184d068344a32ccf25fb00fd5bb46edada21c221e29f6e0` |

## Map the installer ISO

The reset runner accepts `--map-iso IMAGE.iso` in place of
`--cdrom IMAGE.iso` on boot and resume. The desktop accepts a
[standalone switch](../apps/desktop/#map-large-optical-images).
Use a stable regular file. The mapping is read-only to the emulator.
Host modifications can still affect the guest. Truncating the file
can crash the host process. Leave it untouched until the runner exits.
Omit this option when you need a private copy. A copied PC disc can
be up to 8 GiB and a mapped one up to 16 GiB. Both sizes require
whole 2,048-byte sectors. The OSFC file limit stays at 8 GiB.

The following comparison used the stock disc and variables above.
On macOS arm64 each run reached the frame limit with status 1, RIP
`0xbeb439f1`, retired count `0x1ff3c1fab` and zero AHCI errors.

```
/usr/bin/time -l build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --ahci-cd-msi \
  --boot=cd-once --rtc=2026-12-29 --frame=8700000000 --sparse=64,1024 \
  --cdrom "$ISO" "$VARS" < "$CODE" > build/copied.ppm 2> build/copied.log
/usr/bin/time -l build/reset/osemu_reset --ram=4096 --cpu=x86-64-v2 --ahci-cd-msi \
  --boot=cd-once --rtc=2026-12-29 --frame=8700000000 --sparse=64,1024 \
  --map-iso "$ISO" "$VARS" < "$CODE" > build/mapped.ppm 2> build/mapped.log
cmp build/copied.ppm build/mapped.ppm
```

| Input | Maximum resident set size in bytes |
| --- | ---: |
| Copied | 3,487,924,224 |
| Mapped | 87,097,344 |

Both PPMs had SHA-256
`496a47d41566b9f356c1a082f0f84d881b075c874e05ad6231c6b5d007d28b0a`.
The firmware read only part of the disc. Later boot stages can touch
more pages. Checkpoint creation and restore still read the complete
image for the media checksum. Mappings and file handles stay outside
the saved machine. A copied-media checkpoint can resume with a mapped
ISO and vice versa.

### Check the final sector above 8 GiB

The large-media check used a sparse copy of the
[APIC Alpine ISO](../devices/fw_cfg/#check-the-pci-interrupt-route-under-linux).
Use a fresh output name on a filesystem with sparse-file support.
This extends the device to 16 GiB. The ISO filesystem itself keeps
its original length.

```
cp build/apic.iso build/large.iso
printf 'OSEMU-16-GIB-FINAL' | dd of=build/large.iso bs=2048 seek=8388607 conv=notrunc,sync
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --ahci-cd-msi --steps=8100000000 \
  '--save-shell=b=/bin/busybox; $b mkdir -p /proc /sys /dev; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sr_mod; $b cat /sys/class/block/sr0/size; $b dd if=/dev/sr0 bs=2048 skip=8388607 count=1 | $b head -c 18; echo END-$((8*8))' \
  --sparse=64,256 --map-iso build/large.iso "$VARS" <"$CODE" >build/large.osfc 2>build/large.log
```

Linux reported 33,554,432 sectors of 512 bytes and read the 18-byte
marker at optical LBA 8,388,607 with zero AHCI errors. Saving took a
full pass over the disc. File-backed pages can count toward peak RSS.
Both PC runners resumed for 10,000 steps with the original ISO and
produced byte-identical OSFC files. Both rejected an ISO with the last sector changed and
wrote no checkpoint. The media checker accepted the padded Alpine
image and refused a file one optical sector over the limit.

## Map a checkpoint

With `--load`, use `--map-osfc=PATH` to read a regular file up to
8 GiB in place of stdin. The runner maps the file read-only, verifies
the checkpoint and copies the saved pages into private guest RAM.
It still reads the entire file for validation. This avoids a second
private buffer the size of the checkpoint.

Keep the file unchanged until exit. Host writes can invalidate a
previously checked record, and truncation can crash the runner. Use
stdin for streams or when you need a private copy. Always direct
output to a different file.

Place the option after the action and any disk options, before
`--map-iso`. Omit the ISO on disk-only systems. For a copied CD
with `--cdrom`, use stdin. Repeat the menu capture above with the
same build and compare both outputs after checking for status 1
and `budget exhausted`.

```bash
build/reset/osemu_reset --ram=4096 --load --frame=1 \
  --map-osfc=build/menu.osfc --map-iso "$ISO" \
  >build/menu-mapped.ppm 2>build/menu-mapped.log
cmp build/menu.ppm build/menu-mapped.ppm
cmp build/menu-frame.log build/menu-mapped.log
```

For a checkpoint saved with its disk in a separate OSAD, the
equivalent resume and save pattern is

```bash
build/reset/osemu_reset --ram=4096 --load --save-at=1000000 \
  --load-osad=build/start.osad --save-osad=build/next.osad \
  --map-osfc=build/start.osfc --map-iso "$ISO" \
  >build/next.osfc 2>build/next.log
```

## Other installers

For a local x64 Windows ISO, run the [EFI media check](../tools/boot-media/)
and the [UDF installer check](../tools/boot-media/#check-a-windows-installer-on-udf)
first. Measure new step counts with that image. If a prompt asks for a
key, save there and send Return from that checkpoint. For example,
`--frame=450000000,10000000:key:90:0:1,14000000:key:90:0:0` from the
Ubuntu menu cleared the screen and increased the optical read count
from `0x47ed2a` to `0x145f030` bytes with zero AHCI errors.

Use `--reboot` to follow a guest reset. With `--boot=cd-once` the disk
then takes priority and the ISO stays attached. Size the disk write
budget for the installer, accounting for host memory and the
[8 GiB checkpoint limit](../machines/cold_checkpoint/). The PC defaults
to one processor. Add [`--smp=2`](smp.md) after `--reboot` for two.
The machine has no TPM. Windows installation and boot remain unverified.
