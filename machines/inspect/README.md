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
| PageFault | Linear address, with x86 fetch fault bits in `w.error_code` |
| TableOutsideRam | Physical address of a failed page-table read |
| OutsideRam | Physical address of an instruction byte outside the slice |

Flat mode follows Silicon's identity mapping. Paged mode uses Silicon's
four-level walker with the CPU's CR3, privilege, NX and address-width
settings. A private bus reads only the provided RAM and acknowledges
page-walk writes without storing them. This avoids changes to A/D bits,
CR2, the TLB, code cache and device state. Inspection reads current page
tables even when the CPU has a cached translation. The RAM backing must
represent the physical region being inspected. No device, firmware or
MMIO overlay is consulted.

Run `omega build --compare-tests machines/inspect/build.omg` from OsEmu.
Tests exercise unpaged windows, noncanonical and wrapped addresses,
high-half page crossings, 2 MiB and 1 GiB mappings, NX and absent pages,
40-bit reserved bits, inaccessible physical memory and unchanged CPU and
page-table state.
