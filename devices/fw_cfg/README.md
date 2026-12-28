# x86 firmware configuration

`fw_cfg.reset(memory_mib)` creates a read-only, single-CPU device for a
headless PC. The caller supplies the same RAM size used by the board.
The device refuses accesses for zero memory or a size above 4075 MiB
to leave a PCI MMIO window below the I/O APIC. The cold machine caps
low RAM at 3072 MiB.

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
| 0019h | Big-endian count and four 64-byte file records |
| 0020h | `etc/e820`, two packed little-endian address ranges |
| 0021h | `etc/acpi/tables`, 693 bytes of relocatable ACPI data |
| 0022h | `etc/table-loader`, twelve 128-byte linker commands |
| 0023h | `etc/acpi/rsdp`, 20-byte revision 0 root pointer |

The first E820 range describes all installed RAM starting at address zero.
The second reserves the top 8 MiB below 4 GiB for flash. This is the
firmware input map. OVMF derives low memory from the contiguous run at
zero and makes its own reservations for the legacy window and loaded
images. See the [fw_cfg specification](https://www.qemu.org/docs/master/specs/fw_cfg.html)
and [OVMF low-memory detection](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/PlatformInitLib/MemDetect.c#L163-L186).

## Cold firmware ACPI

The profile matches the single-processor cold PC. The i440FX
tables use 32-bit physical pointers. Each pointer starts as an offset in
`etc/acpi/tables`. Firmware allocates that file on a 64-byte boundary below
4 GiB and the root pointer on a 16-byte boundary in the F segment. The
linker adds the table base to each pointer, then sets the checksums. A raw
file dump therefore needs relocation before its checksum can be verified.
See the [QEMU loader records](https://github.com/qemu/qemu/blob/master/hw/acpi/bios-linker-loader.c)
and [OVMF ACPI installation](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/AcpiPlatformLib/QemuFwCfgAcpi.c).
OVMF discovers tables from the pointer targets and builds its own root tables.

| Offset | Structure | Guest-visible contents |
| --- | --- | --- |
| 000h | FACS | 64-byte control structure without a checksum |
| 0C0h | FADT (`FACP`) | SCI 9, PM1 events at B000h, control at B004h, 24-bit timer at B008h |
| 140h | MADT (`APIC`) | Local APIC 0 at FEE00000h, I/O APIC 0 at FEC00000h, legacy PIC pair |
| 1A0h | RSDT | Pointers to FADT and MADT |
| 1D0h | DSDT | Processor 0, PCI bus 0, PCI root windows, PIIX4 PM at 00:01.3 |

PCI0.`_CRS` uses fixed [address descriptors](https://uefi.org/specs/ACPI/6.5/06_Device_Configuration.html#address-space-resource-descriptors)
for buses 00–FF, the I/O space outside CF8–CFF, the legacy VGA window
and a 32-bit PCI memory window. That last window starts at the larger
of 2 GiB and the end of low RAM. It stops immediately below FEC00000h.
Without these windows Linux refused the fixed IDE ports. With them the
Alpine serial disc, 2048 MiB of RAM and a 64 GiB sparse disk booted
without a `pci=nocrs` override. Linux discovered both IDE channels and
read back a marker from LBA 134217727.

The PIT uses GSI 2 for ISA IRQ0. IRQ9 uses GSI 9 with active-high level
triggering. The PM ports assume the
[OVMF PIIX4 base](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Include/OvmfPlatforms.h)
and [timer initialization](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/AcpiTimerLib/BaseAcpiTimerLib.c).
The board owns PCI decode and SCI enable. The table set has no SMI command
port, system sleep methods, hotplug, or PCI interrupt link devices.

Run `omega build --compare-tests devices/fw_cfg/build.omg` from OsEmu.
The ACPI tests read the port streams, apply the linker commands at several
allocation addresses and validate the resulting pointers, headers, checksums,
processor identity, PM registers and interrupt overrides. This is a device
test and does not itself run OVMF.
