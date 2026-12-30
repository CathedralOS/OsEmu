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

With VGA memory enabled and DISPI off, accesses fully inside
A0000h–BFFFFh but outside the selected graphics map read as all ones
and discard writes. They leave the VGA latch and underlying RAM alone.
An access crossing a map boundary still fails. With the mode 12h
probe below, QEMU monitor commands `xp /8bx 0xb0000` and
`xp /8bx 0xb8000` each returned eight FF bytes.

DISPI accepts 8, 15, 16, 24 and 32 bits per pixel. Access it through
16-bit ports 1CEh and 1CFh (also 1D0h), or the flat registers at
`BAR2 + 500h`. `BAR2 + 400h` mirrors VGA ports 3C0h through 3DFh. The active
DISPI bank maps 64 KiB at A0000h into the same storage as BAR0. Enabling
a mode clears VRAM unless the guest requests preservation. Oversized
viewports and banks are rejected before any backing changes.

For legacy boot, [supply a VGA option ROM](../../docs/seabios.md#add-a-vga-bios)
through fw_cfg. With DISPI disabled, the text renderer uses the CRTC
dimensions, row pitch, start address and cursor, interleaved character
and attribute planes, and the two font selections in plane 2. It
supports 8, 9 and doubled 8-dot cells including the ninth column of
line-drawing glyphs. Four-bit colors select attribute entries before
the DAC lookup. Six-bit DAC values use [QEMU's expansion](https://github.com/qemu/qemu/blob/master/hw/display/vga_int.h).
The text cursor and blinking characters use their visible phase.
Text split-screen addressing, text fine scrolling and
cycle-accurate raster timing are outside this profile. The VGA tests
exercise a reduced-resolution OVMF-style setup sequence and independent
guest port and memory operations.

Run `omega build --compare-tests devices/vga/build.omg` from OsEmu.
The register layout follows the [standard VGA interface](https://www.qemu.org/docs/master/specs/standard-vga.html),
[OVMF video driver](https://github.com/tianocore/edk2/blob/master/OvmfPkg/QemuVideoDxe/Driver.c)
and [IBM VGA reference](https://www.ardent-tool.com/docs/pdf/42G2193_PS2_Hardware_Interface_Technical_Reference_Video_Subsystems_Sep92.pdf#page=109).

## Monitor identification

BAR2 offsets 000h through 3FFh expose a read-only [EDID](edid.omg).
The first 128 bytes describe an OsEmu digital panel. The remainder
reads zero. The preferred timing is 1280×800 at 60 Hz and the second
detailed timing is 1024×768. The monitor does not change with the host
window. Guests still need to check available VRAM before setting a mode.
See the [Linux DMT timings](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_edid.c)
and the [Bochs display driver](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/tiny/bochs.c).

From the OsEmu root, generate a ROM to exercise the discovery path.
It assigns BAR2 on PCI slot 2, enables memory decoding, reads the base
block one byte at a time and sends it over COM1. It checks the first
four bytes and the block checksum before issuing debug exit 10h.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --edid > build/panel.rom
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset < build/panel.rom > build/panel.bin
qemu-system-x86_64 -machine pc -cpu max -smp 1 -m 256M -accel tcg \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios build/panel.rom -device VGA,addr=2,edid=on,xres=1280,yres=800 \
  -device isa-debug-exit,iobase=0xf4,iosize=4 > build/reference.bin
```

Both guests emitted 128 bytes and signaled success. OsEmu returned 0
and QEMU returned 33. Each card supplies its own manufacturer ID and
timing descriptors. The previous all-zero aperture triggered exit 11h.
A separate cold boot through OVMF still reached Cathedral's Ring-3
fault check.

## Planar scanout

With DISPI disabled, [planar.omg](planar.omg) reads four interleaved
planes for 16-color graphics. It uses CRTC start and pitch, repeated
scan lines, line compare, horizontal panning, dot doubling and the
attribute plane mask. It supports standard unchained byte addressing.
CGA interleaving, chain four and 256-color shift modes remain unsupported
for scanout. CPU plane reads and writes are independent of display reads.

The [probe](probe/) emits a boot sector that selects BIOS mode 12h
and writes sixteen bands with distinct sequencer plane masks. Use the
[FreeBSD firmware setup](../../docs/freebsd.md#firmware) to define
`ROM`, `RUN` and `D` and create `$D/display.rom`. No ISO is needed.
Run from the repository root with a fresh output directory.

```sh
omega build --build-dir build/planar devices/vga/probe/build.omg
P=build/planar
"$P/planar_probe" >"$P/pattern.raw"
truncate -s 1M "$P/pattern.raw"
truncate -s 64K "$P/vars.fd"
"$RUN" --ram=128 --frame=50000000 "$P/vars.fd" "$P/pattern.raw" \
  <"$D/display.rom" >"$P/pattern.ppm" 2>"$P/pattern.log"
(sleep 4; echo "screendump $P/qemu.ppm"; sleep 1; echo quit) | \
  qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 128 -nic none \
  -vga std -display none -boot order=c -bios "$ROM" -monitor stdio \
  -drive file="$P/pattern.raw",if=ide,format=raw,snapshot=on
cmp "$P/pattern.ppm" "$P/qemu.ppm"
```

With SeaBIOS 1.16.3 and QEMU 10.0.13 TCG the 640 × 480 PPM files
matched byte for byte. Their SHA-256 was
`2b0e05f4715fcbf8b0caba5fb98fbee56cf2332c0803357415d531552ca601e6`.
OsEmu halted at linear IP `0x7c26` and returned 0.
