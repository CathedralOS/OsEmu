# Linux playback probe

This small x86-64 Linux executable drives the [HD Audio model](../../devices/hda/)
through the kernel ALSA driver. Run it **inside the guest**. File
descriptor 3 must be the playback PCM and descriptor 4 the card control
node. The probe unmutes the master switch, requests stereo S16_LE at
48 kHz, writes four periods of 1,024 frames and drains. Frame 512 holds
the only impulse, with values +1 and −2. All other samples are zero.

The [Linux 6.12 ALSA UAPI](https://github.com/torvalds/linux/blob/v6.12/include/uapi/sound/asound.h)
defines the mixer structure, PCM masks, intervals and ioctl numbers.
The guest process uses that x86-64 ABI directly, without libc or libasound.
Exit 0 means success. Codes 10 to 14 identify the failed step in order
from mixer setup, hardware parameters, prepare, write to drain.

## Build the fixture

Run from the OsEmu checkout. Use a new output path for redirection and
check each exit status. The host packer checks the ELF identification
and x86-64 machine field, enforces the 64 KiB bound and pads the file with
zeroes. The raw disk begins with the ELF itself. There is no partition
table or bootloader.

```
omega build --target linux_x86_64 --build-dir build/hda-guest tools/hda-probe/build.omg
omega build --compare-tests --build-dir build/hda-host tools/hda-probe/pack/build.omg
build/hda-host/hda_disk <build/hda-guest/hda_probe >build/hda.raw
```

## Cold OVMF test

Build the [Alpine 3.22.2 serial disc](../../docs/reset-frame.md#boot-the-alpine-initramfs-on-the-serial-console)
as `build/apic.iso`, removing `noapic nosmp` from the GRUB command line.
Use the matching OVMF firmware pair for `CODE` and `VARS`.
Keep the disc unchanged across both commands. The first run boots
from optical media, mounts Alpine's module image, reads the small ELF
from the SATA disk and runs the test. All shell input goes to the
guest's initramfs. The second run opens a new stream from the saved
shell and powers down.

```
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=512 --ahci-cd-msi --hda --steps=8000000000 \
  '--save-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sr_mod; $b modprobe isofs; $b modprobe loop; $b modprobe squashfs; $b mkdir /cd /mod; $b mount -r -t iso9660 /dev/sr0 /cd; $b mount -t squashfs -o loop,ro /cd/boot/modloop-virt /mod; $b mount -o bind /mod/modules /lib/modules; $b modprobe sd_mod; $b dd if=/dev/sda of=/probe bs=512 count=128; $b chmod 755 /probe; $b modprobe snd_hda_intel; echo HDA-$?; $b modprobe snd_hda_codec_generic; $b sleep 1; $b cat /proc/asound/cards /proc/asound/pcm; /probe 3<>/dev/snd/pcmC0D0p 4<>/dev/snd/controlC0; echo AUDIO-$?; $b cat /proc/interrupts' \
  --map-iso build/apic.iso "$VARS" build/hda.raw <"$CODE" >build/hda.osfc 2>build/hda.log
build/reset/osemu_reset --ram=512 --load \
  '--shell=/probe 3<>/dev/snd/pcmC0D0p 4<>/dev/snd/controlC0; echo RESUME-$?; /bin/busybox poweroff -fn' \
  --map-iso build/apic.iso <build/hda.osfc >build/hda.serial 2>build/hda-resume.log
```

Linux 6.12.51-0-virt reported `HDA Intel at 0x81000000 irq 7`,
`Generic Analog : playback 1` and 38 IO-APIC deliveries to
`snd_hda_intel:card0`. The first log included `HDA-0` and `AUDIO-0`.
The resumed serial output included `RESUME-0` and a clean ACPI power
off. Both runs reported zero ring and DMA errors.

| Point | Frames fetched | Nonzero frames | Output digest |
| --- | ---: | ---: | --- |
| First probe, before OSFC save | 4,098 | 1 | `fd8ad815db5fdb29` |
| Second probe, after restore | 8,196 | 2 | `43b0e1abe9fdd968` |

The cyclic engine consumed two more silent frames before each guest
stop. The test's two cold runs saved byte-identical 158,076,200-byte
checkpoints at step 3,257,270,481. `osfc --info` reported
`audio=hda`. Different firmware or guest builds can change the frame
count at stop. The [controller tests](../../devices/hda/) additionally
resume a stream mid-period, with an outstanding completion interrupt.
