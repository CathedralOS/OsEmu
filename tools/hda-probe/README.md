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
