# Standard PCI VGA

This standalone device exposes a VGA-compatible PCI function, legacy
registers and memory, and a Bochs DISPI linear framebuffer. The board
owns video RAM, address routing and the presentation of each frame.

## Integration

1. Create a `vga.Controller` with `reset(vram_bytes)`. Use a power of two
   from 256 KiB to 256 MiB. The default size constant is 16 MiB. An invalid
   size gives an absent PCI function. Supply the same backing on every
   access and save it alongside the controller for snapshots.
2. Route the selected PCI function through `config_read` and `config_write`
   with byte offsets and widths. The device advertises 1234:1111, revision
   1. BAR0 is prefetchable video RAM. BAR2 is 4 KiB of register MMIO.
   The guest must configure the BARs and enable I/O or memory decoding.
3. Use `read` and `write` for ports. Route memory through `claims`,
   `memory_read` and `memory_write` before accessing underlying RAM.
   Widths are byte counts. A claimed transaction can still fail, including
   when it straddles an aperture, targets an unavailable register, or has
   insufficient backing. Report that failure without retrying against RAM.
4. Advance nominal 60 Hz vertical retrace with `tick_pit`. Reads never
   advance time. `mode` reports the DISPI viewport dimensions, bit depth,
   byte stride and starting byte. `pixel` samples a visible pixel as
   00RRGGBB without altering guest-visible register state.

The legacy aperture uses interleaved planes, odd/even text addressing,
chain four, both read modes and all four write modes. Reading input
status 1 resets the attribute flip-flop. The DAC tracks RGB components,
the palette mask and six-bit or eight-bit precision.

DISPI accepts 8, 15, 16, 24 and 32 bits per pixel. Access it through
16-bit ports 1CEh and 1CFh (also 1D0h), or the flat registers at
`BAR2 + 500h`. `BAR2 + 400h` mirrors VGA ports 3C0h through 3DFh. The active
DISPI bank maps 64 KiB at A0000h into the same storage as BAR0. Enabling
a mode clears VRAM unless the guest requests preservation. Oversized
viewports and banks are rejected before any backing changes.

No VGA option ROM, EDID, revision 2 extended registers or host display
is supplied. The EDID range reads zero. Legacy raster timing, font
rendering and CRTC-driven scanout are outside this device. The VGA tests
exercise a reduced-resolution OVMF-style setup sequence and independent
guest port and memory operations.

Run `omega build --compare-tests devices/vga/build.omg` from OsEmu.
The register layout follows the [standard VGA interface](https://www.qemu.org/docs/master/specs/standard-vga.html),
[OVMF video driver](https://github.com/tianocore/edk2/blob/master/OvmfPkg/QemuVideoDxe/Driver.c)
and [IBM VGA reference](https://www.ardent-tool.com/docs/pdf/42G2193_PS2_Hardware_Interface_Technical_Reference_Video_Subsystems_Sep92.pdf#page=109).
