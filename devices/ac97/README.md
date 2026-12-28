# Intel 82801AA AC’97 playback

Use `osemu_reset --ac97` on a fresh cold boot, after optional SMP
and USB switches and before the step limit. The desktop accepts
`--boot --ac97`. The controller occupies 00:05.0 and shares the
optional audio slot with [HD Audio](../hda/). Choose one per boot.
The default leaves the slot empty. A saved PC restores its selection
automatically and `osfc --info FILE.osfc` reports `audio=ac97`.

The controller exposes PCI 8086:2415, INTA on IRQ7, a primary codec
and one stereo 48 kHz PCM output. It implements the two I/O BARs
described in chapter 12 of Intel’s [82801AA datasheet](https://www.alsa-project.org/files/pub/datasheets/intel/29065503_801_AC97.pdf).
The mixer occupies 256 ports starting at C100h and the bus master
occupies 64 ports starting at C200h. Firmware can move them.
The PCI registers retain 32 bits for sizing, matching the
[SeaBIOS resource allocator](https://github.com/coreboot/seabios/blob/rel-1.17.0/src/fw/pciinit.c#L627-L661).
An all-ones probe reads `0xffffff01` and `0xffffffc1` respectively.
Only addresses in the 16-bit x86 port space decode.
Addresses below 1000h stay reserved for motherboard devices. The
PCI command register gates I/O decode, bus mastering and interrupts.

## Embedding

Create the device with `ac97.cold(enabled)`. Route PCI accesses
through `config_read` and `config_write`. For each claimed port use
`read` or `write` with the absolute port and access width. Sample
`interrupt` after writes and clock advancement. Supply the same RAM
slice starting at guest physical zero and ending before the PCI hole
for every operation. Memory above 4 GiB is outside this DMA engine.

PCM Out uses a 32-entry circular descriptor list aligned to eight
bytes. Each descriptor holds a dword-aligned address, a nonzero even
count of 16-bit samples and optional IOC and BUP bits. The controller
validates the full list extent and each sample span before using it.
The span must stay in low RAM and outside the list. Invalid descriptors
halt the channel, increment the fault count and set FIFO error status.
A running channel that finishes its last valid buffer raises LVBCI,
sets CELV and DCH and waits for software to move LVI. Status bits for
completion, last buffer and FIFO errors clear on writes of one.

Pass whole 1,193,182 Hz PIT ticks to `advance`, at most the current
`deadline`. A zero deadline means no DMA is scheduled. Oversized
advances leave the device unchanged. A true result makes one signed
little-endian stereo frame available in `last`, left channel first.
The mixer starts muted. PCM gain and master attenuation use fixed
point scaling and saturate independently in each channel.

The codec also stores the record source and gain. Linux
[writes two gain patterns during codec detection](https://github.com/torvalds/linux/blob/v6.12/sound/pci/ac97/ac97_codec.c#L1792-L1821)
and [checks the gain again before exposing playback](https://github.com/torvalds/linux/blob/v6.12/sound/pci/ac97/ac97_codec.c#L2035-L2042).
These controls have no input source. OSAC bytes 140–143 store the
gain XOR its reset value `0x8808` and bytes 144–147 store the source.
Older zero-filled records restore both controls at reset.

The PC discards each frame after updating the same counters and
64-bit [diagnostic digest](../hda/#embedding) used by HD Audio.
It opens no speaker, microphone or host clock. The OSAC v1 record
preserves PCI and codec registers, DMA status, a cached descriptor,
the next sample address, the fractional sample clock and counters.
Save RAM at the same boundary. Restoring a paused buffer retains the
original descriptor even if the guest has since overwritten its entry.
Restore checks the DMA bounds, masks, channel state and reserved bytes.

The model has fixed sample rate and no capture or modem function.
It omits real FIFO latency, codec startup delay, rear channels,
resampling and sustained output after exhaustion. It stores BUP but
produces no repeated samples while halted.

## Guest checks

The [Cathedral audio lab](../../docs/bundle.md#cold-boot-the-audio-lab)
exercises the actual leased device, mixer service and five test phases.
Its nested playback, exclusivity, failure handling, DSP and teardown
checks all passed here and under QEMU 11.0.2. The
[Linux playback probe](../../tools/hda-probe/#ac97-with-alpine-standard)
ran on Alpine Standard 3.22.2 under OVMF. Its `snd_intel8x0` driver
selected 48 kHz and completed four periods before and after OSFC
restore. The separate Alpine `virt` image lacks this module.

```
omega build --compare-tests devices/ac97/build.omg
```
