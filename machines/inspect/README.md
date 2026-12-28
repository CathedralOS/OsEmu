# Read-only x86 instruction window

`osemu_inspect` reports at most 15 bytes starting at the stopped CPU's RIP.
It has no host services. A caller that owns diagnostics can print the result
to stderr, leaving guest serial output and binary captures intact.

```omega
use {osemu_inspect}/window.omg;

let w: |window|::Window = |window|::instruction(@board.processor, @$ram);
mutable text: [u8; 44];
let n: u64 = |window|::hex(@w, @mutable text[..]);
```

Here `ram` is a mutable reference to `osemu_core`'s contiguous physical
`Ram`. The call borrows it immutably. `hex` requires at least 44 bytes of
space and writes lowercase hex pairs separated by spaces. It returns the
number of bytes written, without a newline or NUL. Zero indicates no
readable bytes or insufficient buffer space.

The first `w.count` bytes are valid. If the count is positive, `w.physical`
is the physical address of the first byte. The window can span disjoint
physical pages. It may include bytes after a short instruction. A partial
window concerns the first unreadable byte, which can be beyond the actual
instruction. Use `window::message(w.status)` for text.

| Status | Fault address |
| --- | --- |
| Complete | Unused |
| NonCanonical | First noncanonical linear address |
| Wrapped | Zero after the top of the address space |
| SegmentLimit | First linear address beyond the saved CS limit |
| PageFault | Linear address, with x86 fetch fault bits in `w.error_code` |
| TableOutsideRam | Physical address of a failed page-table read |
| OutsideRam | Physical address of an instruction byte outside the slice |

Flat mode follows Silicon's identity mapping. Paged mode uses Silicon's
32-bit or four-level walker with the CPU's CR3, privilege, NX and address-width
settings. A private bus reads only the provided RAM and acknowledges
page-walk writes without storing them. This avoids changes to A/D bits,
CR2, the TLB, code cache and device state. Inspection reads current page
tables even when the CPU has a cached translation. The RAM backing must
represent the physical region being inspected. No device, firmware or
MMIO overlay is consulted.

For PC stops, the reset and desktop runners call `window::probe`
with a read-only adapter over the [physical map](../pc/physical.omg).
This consults the firmware aliases, PAM shadowing, A20 mask and both
RAM banks for page-table entries and instruction bytes. It never calls
MMIO handlers. The reported address is the guest physical address
before packing. Before handoff the probe checks CS limits and applies
32-bit wrap after adding the segment base.

### Check the first fetch from ROM

```
omega build --build-dir build/reset apps/reset/build.omg
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --bad-reset > build/bad-reset.rom
build/reset/osemu_reset --ram=64 --save-stop <build/bad-reset.rom >build/bad-reset.osfc
build/reset/osemu_reset --ram=64 --load --steps=1 <build/bad-reset.osfc
```

Both runs printed `instruction physical=0x00000000fffffff0 bytes=0f ff c0 90`
followed by eleven more bytes. The save succeeded at step 1. Retrying
the same instruction returned status 1 with zero instructions retired.

### Check high RAM diagnostics

```
omega build --build-dir build/reset apps/reset/build.omg
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --bad-rip > build/bad.rom
build/reset/osemu_reset --ram=3074 < build/bad.rom
```

The fixture copies a linkage stub to linear 2 MiB backed by physical
4 GiB. After ENDBR64 the deliberately unsupported instruction stops
with status 1 at RIP 0x200004. The diagnostic starts with
`instruction physical=0x0000000100000004 bytes=0f ff c0`.
The `--bnd` variant exercises BND CALL, an indirect RIP-relative BND
JMP and BND RET. It emitted `B` on OsEmu and QEMU with
`-machine pc,max-ram-below-4g=3G -m 3074M` and the
[debug exit device](../../devices/fw_cfg/#high-memory).

Run `omega build --compare-tests machines/inspect/build.omg` from OsEmu.
Tests exercise unpaged windows, noncanonical and wrapped addresses,
high-half page crossings, 2 MiB and 1 GiB mappings, NX and absent pages,
40-bit reserved bits, inaccessible physical memory and unchanged CPU and
page-table state.
