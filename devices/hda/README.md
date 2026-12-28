# Intel HD Audio playback

The controller exposes one Intel ICH6 PCI audio function (8086:2668,
class 040300), a 16 KiB memory BAR, one 32-bit playback DMA engine and
one generic codec. A stereo DAC at node 2 feeds a fixed speaker at node 3.
The codec supports 48 kHz, signed 16-bit little-endian PCM, per-channel
mute, output pin enable and D0/D3 power. The guest can issue immediate
commands or use the 256-entry command and response rings.

For the reset runner, put `--hda` after any SMP and USB options and
before step limits. The [desktop](../../apps/desktop/) accepts
`--boot --hda`. The cold machine wires 00:05.0 INTA to IRQ7 and
adds a matching [ACPI route](../fw_cfg/#cold-firmware-acpi).
Without this flag, the controller and route are absent. On resume
omit `--hda`. The stored topology selects the device and
`osfc --info` prints `audio=hda` when present.

## Embedding

Call `hda.cold(enabled)` once at machine reset. Route configuration cycles
through `config_read` and `config_write`, test the MMIO address with
`claims` and pass the BAR-relative byte offset and access width to `read`
or `write`. Memory decoding and bus mastering start disabled. Use the
same contiguous guest RAM slice from physical address zero on all DMA
calls. Clip it below the PCI hole. No mapped device or high RAM access
is supported by this 32-bit engine. Sample `interrupt` after configuration,
MMIO and clock changes.

`advance` consumes whole 1,193,182 Hz PIT ticks. The 24 MHz wall clock and
48 kHz sample clock retain fractional cycles. A zero `deadline` means
there is no playback deadline. Otherwise limit the next advance to this
many ticks. An oversized advance leaves the device unchanged. A valid
returned frame has the left sample in bits 0–15 and the right sample in
bits 16–31, including any mute or routing effects. The device never
opens host audio, reads a microphone or samples host time.

The controller counts frames and nonzero frames and updates a reproducible
64-bit diagnostic digest, initially zero, by XORing each output word then
multiplying by 1099511628211 modulo 2⁶⁴. The sink can discard the frame.
The digest is a regression check. No PCM history is retained.

## DMA and state

Each ring transfer checks the entire ring range before consuming a
command. The playback engine validates 2–256 descriptors on start,
including the sum of buffer lengths, and rechecks guest memory at each
fetch. A frame can straddle two buffers. A bad second channel commits
neither sample nor position. Out-of-range rings or descriptors set
controller or stream error status and increment separate counters.

The [Intel HD Audio specification](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf)
describes register programming, DMA and codec verbs in chapters 3 and 7.
The table and ring bases retain 128-byte alignment. Payload addresses
accept 16-bit alignment for interoperability. Linux 6.12 selects a
[one-frame adjustment for ICH](https://github.com/torvalds/linux/blob/v6.12/sound/pci/hda/hda_intel.c#L1635-L1637)
and [splits the first period](https://github.com/torvalds/linux/blob/v6.12/sound/hda/hdac_stream.c#L498-L527)
at that offset, placing the next stereo buffer four bytes into a page.

The 224-byte OSHD v1 checkpoint records controller, codec, ring cursors,
playback progress, clock phases and diagnostic counters. The enclosing
machine must snapshot DMA-visible memory at the same boundary. An absent
controller needs zero bytes. Restore rejects invalid masks, phases,
active stream geometry, boolean encodings, padding and profile mismatches
before committing. Descriptor memory is rechecked when DMA resumes.

The model is output-only and synchronous. It omits MSI, extra streams,
digital outputs, unsolicited events, real FIFO latency, power-management
timing and hardware-rate conversion. A [Linux ALSA probe](../../tools/hda-probe/)
exercises a single stereo impulse surrounded by silence.

```
omega build --compare-tests devices/hda/build.omg
```
