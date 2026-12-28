# x86 firmware configuration

`fw_cfg.reset(memory_mib)` creates a read-only, single-CPU device for a
headless PC. The caller supplies the same RAM size used by the board.
The device refuses accesses for zero memory or a size above 4088 MiB,
where RAM would overlap the reserved firmware aperture.

Write a 16-bit selector to port 510h and read successive bytes from 511h.
Reselecting restarts the stream. Absent items and reads beyond the end
return zero. Data writes are ignored. Wrong widths, reads from the selector
and DMA ports remain unhandled. The feature bitmap advertises only
programmed I/O.

| Selector | Contents |
| --- | --- |
| 0000h | Four-byte `QEMU` protocol signature |
| 0001h | Revision 1 |
| 0003h | RAM size in bytes |
| 0004h | Headless flag |
| 0005h, 000Fh | Boot CPU count and APIC ID limit, both 1 |
| 0019h | Big-endian directory with one 64-byte file record |
| 0020h | `etc/e820`, two packed little-endian address ranges |

The first E820 range describes all installed RAM starting at address zero.
The second reserves the top 8 MiB below 4 GiB for flash. This is the
firmware input map. OVMF derives low memory from the contiguous run at
zero and makes its own reservations for the legacy window and loaded
images. See the [fw_cfg specification](https://www.qemu.org/docs/master/specs/fw_cfg.html)
and [OVMF low-memory detection](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/PlatformInitLib/MemDetect.c#L163-L186).

Run `omega build --compare-tests devices/fw_cfg/build.omg` from OsEmu.
